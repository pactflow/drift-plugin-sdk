# The runtime

What a plugin can do while it runs: the functions Drift provides, the events it fires, and the sandbox the plugin runs
in.

## Plugin state

Drift keeps a plugin instance between its calls, so the plugin keeps its memory: data loaded in `load-file` is there
in `prepare-operation`, and a connection opened in `begin-async-operation` is there in `complete-async-operation`. Key
what you keep by namespace, operation or handle, as the calls for different operations can interleave. In Rust, a
`thread_local!` or a `static` behind a `Mutex` works.

## Configuration

Import `config` to read configuration.

| Function | Returns |
| --- | --- |
| `get-plugin-config()` | The plugin's own configuration, or none |
| `get-plugin-config-file-value(key)` | The bytes of the file that the configuration value `key` names. None if there is no such key or file. An error if the file is there but cannot be read. |
| `get-config()` | Drift's whole configuration. Paths in it are paths on the host, not in the plugin. |

The plugin's configuration comes from three places:

- the plugin's section of Drift's configuration file, `drift.config.toml`:

  ```toml
  [plugin_config.my-plugin]
  timeout-ms = 5000
  ```

- `--plugin-value my-plugin:timeout-ms=2000` on the command line;
- the plugin's `config` in a test case:

  ```yaml
  plugins:
    - name: my-plugin
      config:
        timeout-ms: 2000
  ```

Drift merges the three. When more than one sets a key, `--plugin-value` wins, then the test case's `config`, then the
configuration file.

The configuration file, `--plugin-value` and test cases all find the plugin by the `name` in its manifest. Drift looks
for a file with that name and the `.plugin` extension only to load a plugin that is not loaded yet, so give the file the
same name. When they differ, a section or a `--plugin-value` under the file name has no effect.

## Logging

Import `logger`.

| Function | Does |
| --- | --- |
| `log(message, level)` | Writes to Drift's log at `FATAL`, `ERROR`, `WARN`, `INFO`, `DEBUG` or `TRACE`. With no level, Drift writes the message to standard output as it is. |
| `log-level()` | Returns the level Drift is logging at, so you can skip building messages nobody will see |
| `terminal-size()` | Returns the terminal's columns and rows, or none when the output is not a terminal, such as in CI |

## HTTP

Import `http` to make an HTTP request through Drift. Drift makes the request with the operating system's certificates
and the proxy settings in the environment, which a plugin cannot easily do itself.

`execute-request(request)` takes a map:

| Field | Contents |
| --- | --- |
| `base-uri` | Required. The base URI, which can include a path. |
| `method` | The method. The default is `GET`. |
| `path` | The path. The default is `/`. |
| `query` | The query, as a string or a map |
| `headers` | The headers, as a map |
| `body` | The body, as a string or bytes |

It returns a map with `status_code`, `headers` (when there are any) and `body`, as bytes, or an error message when
the request could not be made.

`http2` has the same function over HTTP/2. For an `http://` URL, its response also has `trailers` when the server
sends any. For an `https://` URL, trailers are not returned.

## Child processes

Import `process` to start a program and talk to it over its standard input and output, one line at a time. Drift's
MCP plugin uses it for MCP servers that run as a local program.

`spawn(command, args, env)` starts the program, without a shell, and returns a `child-process` with:

| Function | Does |
| --- | --- |
| `write-line(line)` | Writes a line to the program's standard input |
| `read-line(timeout-ms)` | Reads a line from its standard output. None at the end of the output, an error on a timeout. |
| `read-stderr()` | Returns what it wrote to standard error since the last call. It does not wait. |
| `shutdown()` | Closes its standard input, and stops it if it does not exit |

## Events

A plugin subscribes to events by listing their names in its manifest's `events`, and exports `event-callback`. Drift
calls `handler(event, data)` for each matching event.

`*` matches every event, and a wildcard can stand for one part of a name: `operation:*` matches every operation event,
and `*:failed` every failure.

Drift fires:

| Event | When | Data |
| --- | --- | --- |
| `plugin:loaded`, `plugin:unloaded` | A plugin is loaded or unloaded | A list: `<name>:<version>`, and the manifest as a map |
| `file:loaded` | A file a test case names is loaded | A map: `file_type`, `details` and `plugin` |
| `script:loaded` | A Lua script is loaded | The file name |
| `testcase:loaded` | A test case file is loaded | A map: `path` and `testcases` |
| `testcase:started` | A test case starts | A list: index, title, number of operations |
| `testcase:finished` | A test case finishes | A list: index, title, whether it passed, its totals, the totals so far |
| `operation:started` | An operation starts | A list: index, description, key, test case title, dataset |
| `operation:prepared` | An operation's request or plan is ready, before it runs | A list: operation key, and the request or plan |
| `operation:invoked` | An operation has run, before it is checked | A list: operation key, and the result |
| `operation:passed` | An operation passed | A list: index, description, key, test case title, seconds taken |
| `operation:failed` | An operation failed | A list: index, description, key, test case title, error, seconds taken |
| `operation:skipped` | An operation was skipped by a filter | A list: index, description, key, test case title |
| `operation:finished` | An operation is complete | A list: index, description, key, test case title, seconds taken |

`http:request`, before an HTTP request is sent, and `http:response`, when its response arrives, come from the plugin
that makes the request, such as Drift's OpenAPI plugin. The `http` import does not fire them. Drift also fires them
when it fetches a specification from a URL. The data is the request map or the response map described under
[HTTP](#http).

### Changing the data

A handler can change what Drift uses by returning a value from `operation:prepared`, `operation:invoked`,
`http:request` or, for most plugins, `http:response`. With `operation:prepared`, a plugin can add authentication to a
request before it is sent, and with `http:request` it can add headers.

Drift does not merge the returned value into the data it passed: it uses the returned value in place of that data. So
return all of it: change the map you were given, and return the whole map. A handler for `http:request` that returns
only `headers` loses the URL, and the request fails. The comment on `handler` in the WIT says that the value is merged
into the event data, which is not what Drift does.

`operation:prepared` and `operation:invoked` pass a list, but Drift uses the returned value in place of the list's
second item. Return only the changed request, plan or result, not the list.

Drift only merges when several handlers return a value for the same event. The first value replaces the data. Each
later handler gets the result so far, and the value it returns is merged into that: its keys are added or replace the
ones there, but a key it leaves out stays. So a handler for `operation:prepared` or `operation:invoked` can be given
the map itself, not the list, when another handler returned a value first. Handlers run in no set order.

For every other event, a returned value only reaches the handlers after it. To leave the data as it is, return none.

A plugin can fire events of its own by importing `events` and calling `fire-event(event, data)`. Name them with `:`
between the parts, such as `http:response:body:json`, so that listeners can use wildcards.

## The sandbox

Plugins are WebAssembly components and run on WASI. Drift gives a plugin:

| Resource | Access |
| --- | --- |
| The network | TCP connections and host name lookup. A transport can connect to a broker or server directly. |
| Environment variables | Drift's, inherited |
| Standard output and standard error | Drift's, inherited |
| Files | The run's output directory, mounted at `/out`, when the run has one. Nothing else. |

When the user has not set an output directory, `/out` is not there. Check before you write to it, and log a warning if
the plugin cannot do its job without it.

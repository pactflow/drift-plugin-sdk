# Plugin interface

This page lists what is in the `drift:plugins` WIT package, version `1.0.0`, and when Drift calls each function. The
WIT itself is vendored in each SDK (for Rust, [`sdks/rust/wit/plugin.wit`](../../sdks/rust/wit/plugin.wit)), and Drift
publishes every version at `https://download.pactflow.io/drift/wit/`.

## Capability types

A plugin's manifest lists its capabilities. A capability's type is sent as a number.

| Number | Name | Supported | Interfaces the plugin exports |
| --- | --- | --- | --- |
| 1 | `TESTCASE-FILE` | No | None |
| 2 | `OPERATION-FILE` | Yes | `file-loader`, `operations`, and optionally `operations-v2` and `operation-coverage` |
| 3 | `DATASET-FILE` | Yes | `file-loader`, `data-sets` |
| 4 | `DATA-VALUES` | Yes | `values` |
| 5 | `DATA-VALIDATOR` | No | None |
| 6 | `TEST-LIFECYCLE` | No | None |
| 7 | `NETWORK-TRANSPORT` | Yes | `network-transport`, and `async-operations` for the async execution modes |
| 8 | `DATA-FORMAT` | Yes | `data-format` |

Every plugin exports `plugin-manifest`. A plugin that returns `yield` from any function also exports `interop`. A
plugin that subscribes to events also exports `event-callback`.

`values` is defined in the package but is not in its `plugin` world. A plugin that provides data values adds
`export drift:plugins/values@1.0.0;` to its own world.

## The manifest

`get-manifest` returns a `manifest` record. Drift calls it once, when it loads the plugin.

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | The plugin's name. Test cases, `drift.config.toml` and `--plugin-value` find the plugin by it. To load a plugin that is not loaded yet, Drift looks for a file with this name and the `.plugin` extension, so give the file the same name. |
| `version` | string | The plugin's version, in semver |
| `description` | string | A short description, shown to users |
| `interface-version` | u16 | The major version of the WIT the plugin was built against. Drift refuses a plugin whose major version it does not implement. `0` is treated as `1`. The SDKs set it. |
| `capabilities` | list of `capability` | What the plugin provides |
| `events` | list of string | The events the plugin subscribes to. See [Events](runtime.md#events). |

Each `capability` has these fields:

| Field | Type | Description |
| --- | --- | --- |
| `key` | string | The key Drift stores the capability against. For a network transport, it is the protocol the transport handles, such as `kafka` or `ws`, and it is how Drift finds the transport. |
| `capability` | u16 | The capability type number |
| `metadata` | list of key-value pairs | Details of the capability |

The metadata keys Drift reads:

| Key | Capabilities | Meaning |
| --- | --- | --- |
| `content-type` | `DATA-FORMAT` | A content type the plugin handles. Repeat it for each one. It can be a pattern, such as `application/*+json`. |

Drift's own plugins set other entries, which describe the plugin but which Drift does not read:

- `content-type` and `file-ext`, for `OPERATION-FILE` and `DATASET-FILE`. Drift chooses a plugin for a file only by
  what its `can-load-file` and `can-load-contents` return.
- `protocol`, for `NETWORK-TRANSPORT`. The capability's `key` is what matters.

## Exported interfaces

These are the interfaces a plugin can export. Drift calls their functions.

### plugin-manifest

| Function | When Drift calls it |
| --- | --- |
| `get-manifest() -> manifest` | When it loads the plugin |

### file-loader

| Function | When Drift calls it |
| --- | --- |
| `can-load-file(file-name, file-ext, header) -> bool` | To find a plugin for a local file a test case names. `header` is the first 32 bytes. |
| `can-load-contents(content-type, header) -> bool` | To find a plugin for a file fetched from a URL |

WIT `1.2.0` adds `file-loader-v2`, which gives the plugin the file's top-level keys. See
[Operation files](operation-files.md#choosing-a-file).

### operations

| Function | When Drift calls it |
| --- | --- |
| `load-file(file, namespace) -> result<file-details, string>` | To load a specification and list its operations |
| `prepare-operation(namespace, operation-id, inputs) -> future-computation` | Before each operation runs, to build the request or the execution plan |
| `invoke-operation(namespace, operation-id, provider-url, request-data) -> future-computation` | To run an HTTP operation: one whose plan has no `execution-mode`, or `http` |
| `validate-operation(namespace, operation-id, expectation, result) -> future-computation` | To check the result, when the plugin does not export `operations-v2` |

The WIT marks `invoke-operation` and `validate-operation` as deprecated. Drift still calls `invoke-operation` for
every HTTP operation, so an operation file plugin needs it. A comment in the WIT says that Drift calls
`invoke-operation-v2` first. That is not what Drift does at present. See [Operation files](operation-files.md).

### operations-v2

| Function | When Drift calls it |
| --- | --- |
| `invoke-operation-v2(namespace, operation-id, inputs) -> future-computation` | Not called by Drift at present. A plugin exports an interface whole, so a plugin that exports `operations-v2` for `validate-operation-v2` implements this too. It can return an error. |
| `validate-operation-v2(namespace, operation-id, plan, expectation, result) -> future-computation` | To check the result. Drift calls it in place of `validate-operation` when the plugin exports `operations-v2`. |

### data-format

| Function | When Drift calls it |
| --- | --- |
| `supports-content-type(content-type) -> bool` | To find a plugin for a body's content type |
| `parse(data, content-type) -> future-computation` | To read a body, given as a string or bytes, into a value |
| `construct(data) -> future-computation` | To build a body from a value. Returns a string or bytes. |
| `validate(expected, actual, schema, content-type) -> future-computation` | To check a body. `actual` is usually the value `parse` returned, but a plugin can also supply a value directly. |

See [Data formats](data-formats.md).

### network-transport

| Function | When Drift calls it |
| --- | --- |
| `plan-transport(request) -> future-computation` | While an AsyncAPI operation is prepared, to turn connection details into a transport plan |

### async-operations

| Function | When Drift calls it |
| --- | --- |
| `begin-async-operation(namespace, operation-id, inputs) -> result<async-handle, string>` | Before the message is published or a trigger runs, to connect or subscribe. For `async-observe`, `async-inject-capture` and `async-request-reply`. |
| `publish-message(namespace, operation-id, inputs) -> future-computation` | To publish a message. For `async-inject` when there is no `publish` trigger, and for `async-inject-capture` and `async-request-reply`. |
| `complete-async-operation(namespace, operation-id, handle, outcome) -> future-computation` | To capture the message and release the handle. Drift always calls it after `begin-async-operation`, even when a step between them failed. |

See [Network transports](network-transports.md).

### data-sets

| Function | When Drift calls it |
| --- | --- |
| `load-file(file, namespace) -> result<list<string>, string>` | To load a dataset file. Returns the names of the datasets in it. |
| `resolve-value(dataset, expression) -> option<result<data-value, string>>` | To resolve an expression whose namespace is one of the plugin's datasets. Returns none when the plugin does not own it. |

### values

| Function | When Drift calls it |
| --- | --- |
| `resolve-value(dataset, expression, operation) -> option<result<data-value, string>>` | To resolve an expression in a test case, with the current operation. Returns none when the plugin does not own the namespace. |

See [Datasets and values](datasets-and-values.md).

### interop

| Function | When Drift calls it |
| --- | --- |
| `continue-work(value, reference) -> future-computation` | When work the plugin yielded is finished. `reference` is the `reference-data` the plugin passed with the yield. |

See [Values and results](values-and-results.md#results).

### event-callback

| Function | When Drift calls it |
| --- | --- |
| `handler(event, data) -> option<data-value>` | When an event the plugin subscribes to fires. For some events, a returned value replaces the event data. See [Changing the data](runtime.md#changing-the-data). |

## Host imports

Drift provides these interfaces for a plugin to call. See [The runtime](runtime.md).

| Interface | Functions |
| --- | --- |
| `logger` | `log(message, level)`, `log-level()`, `terminal-size()` |
| `config` | `get-config()`, `get-plugin-config()`, `get-plugin-config-file-value(key)` |
| `http` | `execute-request(request)` |
| `http2` | `execute-request(request)`, over HTTP/2, with response trailers |
| `events` | `fire-event(event, data)` |
| `process` | `spawn(command, args, env)`, which returns a `child-process` |
| `files` | The `file-handle` resource passed to `load-file`: `file-name`, `file-ext`, `content-type`, `read-all-bytes`, `read-all-string` |

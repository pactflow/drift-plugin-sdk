# Operation files

An operation file plugin reads a specification and runs its operations. Drift's OpenAPI, AsyncAPI, gRPC, MCP, RAML
and Pact support are operation file plugins. A new one adds a specification format to Drift.

An operation file plugin declares the `OPERATION-FILE` capability (2) and exports `file-loader` and `operations`, and
`operations-v2` if it wants the plan when it validates:

```wit
world my-spec {
  export drift:plugins/plugin-manifest@1.0.0;
  export drift:plugins/file-loader@1.0.0;
  export drift:plugins/operations@1.0.0;
  export drift:plugins/operations-v2@1.0.0;
}
```

There is no public example of an operation file plugin yet.

## The lifecycle

For each test case, Drift:

1. loads each specification the test case names, with `can-load-file` and then `load-file`;
2. for each operation in the test case, calls `prepare-operation`, then fires `operation:prepared`;
3. runs the operation: calls `invoke-operation` for an HTTP operation, or hands it to a transport;
4. fires `operation:invoked`;
5. calls `validate-operation-v2`, or `validate-operation` if the plugin does not export `operations-v2`.

## Choosing a file

A test case names its specifications in its `sources`. For each one, Drift asks the loaded plugins whether they can
load it:

- For a local file, `can-load-file(file-name, file-ext, header)`. `header` is the first 32 bytes of the file.
- For a file fetched from a URL, `can-load-contents(content-type, header)`.

Drift chooses by the answer alone. Check the extension or the content type, then check the header for something that
marks the format, such as a `#%RAML` line, and return `true` only for files the plugin can load. Several plugins may
accept YAML or JSON files, so do not answer `true` on the extension alone.

You can also list the content types and file extensions in the capability's metadata, as `content-type` and `file-ext`
entries. They describe the plugin, but Drift does not read them.

32 bytes is not enough when the marker is a key that need not come first, as `openapi` is in an OpenAPI document. WIT
`1.2.0`, first published with Drift bundle `2610.4.0`, adds the `file-loader-v2` interface for this. Drift calls its
`can-load-file-v2` and `can-load-contents-v2` in place of the `file-loader` functions, with a `file-probe`:

| Field | Contents |
| --- | --- |
| `header` | The first 1024 bytes of the file |
| `format` | `json`, `yaml` or `other`, from the file extension or the content type |
| `top-level-keys` | The keys at the top level of the document, in order, each with its value if it is a short scalar. At most 1024 keys. |
| `complete` | `true` if Drift read to the end of the document and left no key out |

A plugin built against WIT `1.0.0` cannot export `file-loader-v2`. Drift asks it through `file-loader`.

## load-file

```wit
load-file: func(file: file-handle, namespace: option<string>) -> result<file-details, string>;
```

Read the file through the `file-handle` (`read-all-string` or `read-all-bytes`), and return the operations it defines:

| Field | Contents |
| --- | --- |
| `type-description` | The kind of file, shown to the user, such as `OpenAPI 3.1` |
| `operations` | One `operation` for each operation in the file: an `id`, a `description`, and `metadata`. Put other IDs the operation can be referred to by under an `idAlias` metadata entry. |

The namespace is the source's `name` in the test case. An operation's `target` is the namespace and the operation ID,
joined by a colon:

```yaml
sources:
  - name: quotes                 # the namespace
    path: quotes.asyncapi.yaml
operations:
  getQuote_ABC:
    target: quotes:getQuote:quoteRequest   # namespace "quotes", operation ID "getQuote:quoteRequest"
```

Keep what you loaded in the plugin's memory, keyed by `namespace`. Later calls pass only the namespace and the
operation ID. A test case can load several files of the same kind, and the namespace is how you tell them apart.

## prepare-operation

```wit
prepare-operation: func(namespace: string, operation-id: string, inputs: data-value) -> future-computation;
```

Build what is needed to run the operation, and return it as a map: the request, or for a message, the execution plan.
`inputs` holds the operation's parameters from the test case, with expressions already resolved. It can also have these
fields, which are not parameters:

| Field | Contents |
| --- | --- |
| `options` | The operation's `options` from the test case |
| `execution-mode` | The operation's `execution-mode` from the test case |
| `omit` | The operation's `omit`: a list of the inputs to leave out of the request |

Drift then adds the test case's `options` to the map, and fires `operation:prepared` with it. Event listeners can
change the map, such as to add authentication, before the operation runs.

The map's `execution-mode` field decides how Drift runs the operation:

| `execution-mode` | What Drift does |
| --- | --- |
| Absent, or `http` | Calls `invoke-operation` |
| `async-observe`, `async-inject`, `async-inject-capture` or `async-request-reply` | Hands the operation to the network transport named by the map's `transport-protocol`. See [Network transports](network-transports.md#the-execution-plan) for the fields a transport reads. |

For an HTTP operation, include `servers`, a list of the server URLs the specification gives for the operation. When
the user does not give a server URL, Drift uses this one, if there is exactly one and it is an absolute URL.

## invoke-operation

```wit
invoke-operation: func(namespace: string, operation-id: string, provider-url: string, request-data: data-value) -> future-computation;
```

Drift calls `invoke-operation` for each HTTP operation, with the map `prepare-operation` returned, after any changes
event listeners made, and the server URL. Make the request and return the response.

To make an HTTP request, use the host's `http` import: it uses the operating system's certificates and the proxy
settings in the environment. See [The runtime](runtime.md#http). Fire `http:request` before the request, so that
other plugins can change it.

The WIT marks `invoke-operation` as deprecated, and says that Drift calls `invoke-operation-v2` first. Drift does not
call `invoke-operation-v2` at present, whether or not the plugin exports it. Implement `invoke-operation`. If the
plugin exports `operations-v2`, its `invoke-operation-v2` can return an error.

## validate-operation-v2

```wit
validate-operation-v2: func(namespace: string, operation-id: string, plan: data-value, expectation: data-value, %result: data-value) -> future-computation;
```

Check the result of the operation against the specification and the test case:

| Argument | Contents |
| --- | --- |
| `plan` | The map `prepare-operation` returned, after any changes |
| `expectation` | The expected result from the test case |
| `result` | What `invoke-operation` returned, or for a message, what the transport captured. For `async-inject`, it is the result of the test case's probe hook, or null when there is no probe. An `error` value if that step failed. |

Check for an `error` value in `result` first, and return it as `completed(err(...))`. Drift still calls this function
when the request could not be made or no message arrived, and an `ok` would pass the operation.

Return `completed(ok(...))` for a pass. For a failure, return `completed(err(...))` with a map of errors keyed by kind.
Drift treats any `ok` as a pass, whatever it holds. See [Validation errors](values-and-results.md#validation-errors).

Hand body checks to the data format for the body's content type, by `forward` or `yield`. See
[Results](values-and-results.md#results).

The result map can also have a `decision_references` field: a list of maps, each naming a part of the specification
the check used, with a `type` such as `response`, `schema` or `message`. Drift takes it out before it reads the errors.

`validate-operation`, in `operations`, has the same contract without `plan`. Drift calls it only when the plugin does
not export `operations-v2`.

## Coverage

The `operation-coverage` interface lets an operation file plugin report which parts of a specification its tests
covered. This guide does not describe it yet.

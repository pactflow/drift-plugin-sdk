# Network transports

A network transport plugin moves messages over a protocol. Drift's Kafka and AWS messaging (SNS and SQS) support are
transport plugins. At present, only AsyncAPI operations use transports: the AsyncAPI plugin works out what an operation
needs, and hands the network side to a transport. Other operation file plugins, such as gRPC and MCP, make their own
network calls.

A transport plugin declares the `NETWORK-TRANSPORT` capability (7) and exports `network-transport`, and
`async-operations` for the execution modes below:

```wit
world my-transport {
  export drift:plugins/plugin-manifest@1.0.0;
  export drift:plugins/network-transport@1.0.0;
  export drift:plugins/async-operations@1.0.0;
}
```

The [Drift plugin example](https://github.com/pactflow/drift-plugin-example)'s WebSocket plugin is a complete
transport, for request/reply.

## Choosing the plugin

The capability's `key` is the protocol the transport handles:

```yaml
key: ws
capability: 7
```

The AsyncAPI plugin chooses a server for the operation, then hands the work to the transport whose key matches the
protocol. When the channel has bindings for exactly one protocol, it uses that protocol, even if the server's is
different. Otherwise it uses the server's `protocol`. For example, a channel with only a `ws` binding uses the plugin
with the key `ws`, on a server with `protocol: wss` too.

Any string works as a protocol, so a server with `protocol: ws` uses a plugin with the key `ws`. With no matching
transport, the operation fails with `Unsupported capability network-transport:<protocol>`.

```yaml
# AsyncAPI document
servers:
  local:
    host: localhost:8080
    protocol: ws
```

Which server is chosen, and how a test case overrides it, is described in
[Testing AsyncAPI](https://support.smartbear.com/swagger/docs/contract-testing/drift/how-to-guides/async-api/) on the
Drift documentation site.

## Execution modes

The AsyncAPI plugin gives each operation an execution mode, and Drift makes a different sequence of calls for each:

| Mode | When | Calls, in order |
| --- | --- | --- |
| `async-observe` | The provider sends a message and the test captures it | `begin-async-operation`, then any trigger in the test case, then `complete-async-operation` |
| `async-inject` | The test sends a message to the provider | `publish-message`, unless the test case has a `publish` trigger, which runs the hook instead without a transport call |
| `async-inject-capture` | The test sends a message and captures the provider's response | `begin-async-operation`, `publish-message`, `complete-async-operation` |
| `async-request-reply` | The operation has a `reply` | `begin-async-operation`, `publish-message`, `complete-async-operation` |

Every operation first gets a `plan-transport` call, while it is prepared.

In `async-inject`, `publish-message` is the only call, so it must connect, send and disconnect by itself. When the test
case has a `publish` trigger, Drift runs that hook instead and does not call the transport at all.

## plan-transport

```wit
plan-transport: func(request: data-value) -> future-computation;
```

Drift calls `plan-transport` while it prepares an operation. The plugin turns the connection details in the request
into a plan: everything it needs later to connect, send and receive. Do not connect here.

### The transport plan request

`request` is a map:

| Field | Contents |
| --- | --- |
| `execution-mode` | `async-observe`, `async-inject`, `async-inject-capture` or `async-request-reply` |
| `channel-address` | The address of the operation's channel |
| `message-id` | The message being sent or captured, when it is known |
| `server` | The chosen server, a map: `host` and `protocol`, and `protocol-version`, `pathname` and `bindings` when the document has them |
| `channel-bindings`, `operation-bindings`, `message-bindings` | The bindings for the [chosen protocol](#choosing-the-plugin), when the document has them |
| `testcase-overrides` | The operation's parameters from the test case. Use these to let a test override a connection detail or a timeout. |
| `correlation` | The message's correlation ID, when the document has one: `location`, and `description` when set. The ID itself comes later, in the execution plan. |
| `reply` | The reply, when the operation has one: `channel-address`, `content-type`, `address-location` and `message`, when set |

### The plan

Return the plan as a map in `completed(ok(...))`. Its fields are the plugin's own. Drift's own transports include
`transport-protocol`, set to the capability's key, and Drift shows it in its output, so include it too.

```yaml
transport-protocol: ws
url: ws://localhost:8080/quotes
```

The AsyncAPI plugin puts the plan in the operation's execution plan, under `transport`, and Drift passes the execution
plan to the `async-operations` calls.

## The execution plan

`begin-async-operation` and `publish-message` receive the execution plan as `inputs`. The fields a transport uses:

| Field | Contents |
| --- | --- |
| `transport` | The plan `plan-transport` returned |
| `payload` | The message to send, already encoded by the message's data format: a string or bytes |
| `headers` | The message headers to send, as a map, when the message has any |
| `timeout` | A map with `timeout-ms`, the longest to wait for a message, and `capture-window-ms`, how long to keep capturing after a message is sent. Either can be absent: use a default of your own. |
| `correlation` | As in the [transport plan request](#the-transport-plan-request), with an `id`. `id-generated` is `true` when the test case gave no ID and the AsyncAPI plugin made one up. |
| `reply` | As in the [transport plan request](#the-transport-plan-request) |
| `execution-mode` | The execution mode |
| `transport-protocol` | The protocol the AsyncAPI plugin chose. Drift uses it to send the calls to this plugin. |

The other fields belong to the AsyncAPI plugin and the data format plugins.

When `id-generated` is `true`, do not wait only for a message with that ID: the service may not send it back.

`complete-async-operation` does not receive the execution plan. Keep what it needs, such as the timeout, with the
connection in `begin-async-operation`.

## begin-async-operation

```wit
begin-async-operation: func(namespace: string, operation-id: string, inputs: data-value) -> result<async-handle, string>;
```

Connect, subscribe to the channel, and return a handle. `inputs` is the [execution plan](#the-execution-plan). The
handle is an `async-handle` record with an `id` of the plugin's choosing.
Drift passes it back to `complete-async-operation` unchanged.

Subscribe here, before the message is sent, so that a reply or a provider's message is not missed.

## publish-message

```wit
publish-message: func(namespace: string, operation-id: string, inputs: data-value) -> future-computation;
```

Send the message. `inputs` is the [execution plan](#the-execution-plan): send `payload` as it is, with `headers` if
the protocol has headers.

Return `completed(ok(...))` with an empty map, or `completed(err(...))` with a message when the send failed.

## complete-async-operation

```wit
complete-async-operation: func(namespace: string, operation-id: string, handle: async-handle, outcome: async-outcome) -> future-computation;
```

Wait for the message, release the connection, and return the message. `outcome` says how the step between
`begin-async-operation` and this call went:

- `proceed`: it succeeded. Wait for the message.
- `error(message)`: it failed, such as a publish or a trigger. Release the connection and return
  `completed(err(message))`.

Drift always calls `complete-async-operation` after a successful `begin-async-operation`, even when a step between them
failed. Release everything the handle holds here, or a failed test leaks a connection.

Return the captured message as a map:

| Field | Contents |
| --- | --- |
| `payload` | The message body as it arrived, as a string or bytes, or null for an empty message. Drift does not parse it: the captured map goes to the operation plugin as the result, and that plugin passes the payload to the message's data format when it validates the message. |
| `headers` | The message's headers, as a map. Empty if the protocol has none. |
| `metadata` | Anything else about the message, as a map, such as the topic, partition or URL |

When no message arrives in time, return `completed(err(...))` with a message that says what was waited for, and for
how long.

## Keeping connections between calls

A plugin instance keeps its memory between Drift's calls, so a connection opened in `begin-async-operation` is still
there in `complete-async-operation`. Keep connections in a table keyed by the handle's `id`, and remove them when the
operation completes. In Rust, a `thread_local!` table works.

## Networking under WASI

Plugins run on WASI. A transport can open TCP connections and resolve host names directly: in Rust, a plain
`std::net::TcpStream` works. See [The runtime](runtime.md#the-sandbox).

The WebSocket example does not rely on socket read timeouts under WASI. It makes the socket non-blocking and polls,
every 10 ms, until a frame arrives or its own deadline passes.

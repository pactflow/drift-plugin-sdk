# Data formats

A data format plugin reads, builds and checks bodies of a content type. Drift's JSON, XML, Protobuf and Avro support
are data format plugins. Drift uses a data format for every body of its content type, whatever specification the
operation came from: OpenAPI, AsyncAPI, gRPC or MCP.

A data format plugin declares the `DATA-FORMAT` capability (8) and exports `data-format`:

```wit
world my-format {
  export drift:plugins/plugin-manifest@1.0.0;
  export drift:plugins/data-format@1.0.0;
}
```

The Rust SDK's [`text-plugin`](../../sdks/rust/examples/text-plugin) is a complete data format. The
[Drift plugin example](https://github.com/pactflow/drift-plugin-example)'s CSV plugin is a fuller one that forwards to
JSON Schema.

## Choosing the plugin

List each content type the plugin handles as a `content-type` entry in the capability's metadata. An entry can be a
pattern: the JSON plugin lists `application/json` and `application/*+json`, so it also handles
`application/hal+json`.

```yaml
key: json
capability: 8
metadata:
  - [content-type, application/json]
  - [content-type, application/*+json]
```

Also answer `supports-content-type` with `true` for the same content types. Drift bundles up to `2610.4.0` match a
data format only through `supports-content-type`, and ignore the metadata. In later bundles, Drift matches the
metadata first, and `supports-content-type` is the fallback for a content type the metadata does not match, such as
one a user adds in configuration. The JSON plugin reads a `content_types` list from its configuration for this.

Ignore parameters in `supports-content-type`, so that `text/csv; charset=UTF-8` gets the same answer as `text/csv`.
Drift's OpenAPI and AsyncAPI plugins usually remove them before they look for a data format, but do not rely on it.

## parse

```wit
parse: func(data: data-value, content-type: option<string>) -> future-computation;
```

Drift calls `parse` to read a body into a value, such as when it receives an HTTP response or a message. `data` is a
string or bytes. Return the value in `completed(ok(...))`, or `completed(err(...))` with a message when the body is
not valid. `content-type`, when there is one, is as it was received, with its parameters:
`application/hal+json; charset=UTF-8`.

A binary format that cannot be read without its schema, such as Protobuf, does nothing in `parse`. It returns the
bytes, converting a string or null to bytes, and reads them in `validate`, which gets the schema.

## construct

```wit
construct: func(data: data-value) -> future-computation;
```

Drift calls `construct` to build an outgoing body, such as a message an AsyncAPI operation publishes. Return a string
or bytes.

For a text format, `data` is the value to write. For a message whose AsyncAPI payload has a `schemaFormat` that is not
[JSON Schema](#the-schema), `data` is a map:

```yaml
payload: <the value to encode>
schema: <the schema map, as described under validate>
```

A text format can ignore `schema` and write `payload`.

## validate

```wit
validate: func(expected: option<data-value>, actual: data-value, schema: option<data-value>, content-type: option<string>) -> future-computation;
```

Drift calls `validate` to check a body. Its arguments are:

| Argument | Contents |
| --- | --- |
| `expected` | The expected body from the test case, if it has one |
| `actual` | The body received. It is usually the value your `parse` returned, not the raw string or bytes. A plugin can also yield a value to `validate` without a parse step: the MCP plugin passes structured content it already has. |
| `schema` | The schema the specification gives for the body, if any. See below. |
| `content-type` | The body's content type. It is usually the one in the specification, not the one received. |

Because `actual` is normally already parsed, `validate` must not parse it again. A plugin that accepts the raw string or bytes
as well is easier to test, and costs little.

Return the problems as a map keyed by kind, in `completed(ok(...))`. An empty map is a pass. See
[Validation errors](values-and-results.md#validation-errors).

### The schema

For most formats, `schema` is the schema document as it appears in the specification, such as a JSON Schema object.
It can have a `schema-version` field that Drift added, such as `draft-7`, which names the JSON Schema draft.

An AsyncAPI message payload can have a `schemaFormat`. When it is a JSON Schema format, `application/schema+json` or
`application/vnd.aai.asyncapi+json` or their YAML forms, `schema` is still the schema document. For any other format,
`schema` is a map:

```yaml
schema-format: application/vnd.google.protobuf;version=3   # the schemaFormat
schema: <the schema document, such as .proto source>
message-type: orderCreated                                 # the root message, by default the AsyncAPI message ID
```

### Using JSON Schema

A format with no schema language of its own, such as CSV or YAML, can still be checked against the JSON Schema in an
OpenAPI or AsyncAPI document. Turn the body into plain data, then forward it to the JSON plugin:

```yaml
# forward-params
capability: data-format
key: application/json
operation: validate
data:
  actual: <the body as plain data>
  schema: <schema>
  expected: <expected, if present>
  content-type: application/json
```

The JSON plugin compares the body with `expected` and checks it against `schema`, and its answer goes straight back to
Drift. See [Results](values-and-results.md#results).

## Things to know

- Drift may call `parse`, `construct` and `validate` many times in a run, for different operations. Keep no state
  between calls that one operation could leak into another.
- A data format is chosen by content type alone. Two plugins that match the same content type are not ordered: give
  each a distinct one.

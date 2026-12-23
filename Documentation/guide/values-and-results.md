# Values and results

## Values

Drift and plugins pass data to each other as a `data-value`. It can hold null, a boolean, a signed or unsigned
integer, a double, a string, bytes, an error, a list or a map. Maps are keyed by string.

WIT does not allow a type to refer to itself, so a `data-value` cannot hold another `data-value` directly. It stores
nested values in a flat list, `nodes`, and a list or map holds indexes into it:

```wit
variant data-value-inner {
  null,
  str(string-value),
  int(s64),
  uint(u64),
  double(f64),
  boolean(bool),
  bytes(list<u8>),
  error(string-value),
  %list(list<u16>),
  map(list<tuple<string-value, u16>>)
}

record data-value {
  value: data-value-inner,
  nodes: option<list<data-value-inner>>
}
```

A plain value needs only `value`. `[100, 200, true]` is:

```
value: list([0, 1, 2])
nodes: [int(100), int(200), boolean(true)]
```

An SDK converts this to and from an ordinary tree, so you rarely see the flat form. In Rust, it is
`DataValue::pack` and `DataValue::unpack`. The encoding every SDK must follow, with test vectors, is in
[`conformance/data-values`](../../conformance/data-values).

A `string-value` carries its encoding, for plugins written in a language whose strings are not UTF-8. With no
encoding, it is UTF-8.

The rest of this guide writes `data-value` maps as YAML, and calls the keys of a map its fields.

## Results

Many functions return a `future-computation` rather than a plain value. It has three variants:

| Variant | Meaning |
| --- | --- |
| `completed(result)` | The plugin has the answer. `ok` holds the value, as a one-element tuple. `err` means the call failed, and holds the error. |
| `forward(forward-params)` | Another plugin finishes the work. Its result goes straight to whoever called this plugin. |
| `yield(yield-params)` | Another plugin does part of the work. Its result comes back to this plugin through `interop.continue-work`. |

`forward-params` and `yield-params` have the same fields. `yield-params` adds `reference-data`, which Drift passes back
to `continue-work` unchanged, so the plugin can pick up where it left off.

| Field | Meaning |
| --- | --- |
| `capability` | The capability to hand the work to, in kebab case: `data-format` or `network-transport` |
| `key` | The key to look the capability up by: a content type for `data-format`, a protocol for `network-transport` |
| `operation` | The function to call: `parse`, `construct` or `validate` for `data-format`, `plan-transport` for `network-transport` |
| `data` | A map of the function's arguments. See below. |

Only `data-format` and `network-transport` can be handed work this way.

### The arguments in `data`

When Drift hands work to a `data-format` plugin, it reads these fields from `data`:

| Operation | Fields |
| --- | --- |
| `parse` | `data` (required): the string or bytes. `content-type`: the content type. |
| `construct` | The whole of `data` is the value to build from. |
| `validate` | `actual` (required), `expected`, `schema` and `content-type`. `schema-version`, if present, is added to the `schema` map. |

For `plan-transport`, `data` is the [transport plan request](network-transports.md#the-transport-plan-request).

### Example: check a value against a JSON Schema

A data format whose content type has no schema language of its own can parse a body, then forward the parsed value to
the JSON plugin to check against the JSON Schema in the specification:

```yaml
# forward-params
capability: data-format
key: application/json
operation: validate
data:
  actual: <the parsed value>
  schema: <the schema Drift passed to validate>
  expected: <the expectation, if there is one>
  content-type: application/json
```

The JSON plugin's answer goes straight back to Drift.

## Validation errors

`validate` in `data-format`, and `validate-operation` and `validate-operation-v2` in `operations`, describe problems in
the same shape: a map keyed by the kind of problem.

```yaml
mismatches:
  - "Expected 3 rows but got 2"
schema:
  - location: "$.items[0].price"
    error: "-1 is less than the minimum of 0"
status_code: "Expected 200 OK but got 400"
```

- A value can be a list of errors or a single error.
- An error is a string, or a map with `location` and `error`. Drift may ignore other fields.
- Group errors by kind. A user can then choose to ignore a kind of error.

Where the map goes depends on the function:

| Function | A pass | A failure |
| --- | --- | --- |
| `data-format.validate` | `completed(ok(map))` with an empty map | `completed(ok(map))` with the errors. The plugin that asked for the check decides what they mean. |
| `validate-operation`, `validate-operation-v2` | `completed(ok(...))`. Drift treats any `ok` as a pass. | `completed(err(map))` with the errors, or `completed(err(string))` |

For `data-format.validate`, use `completed(err(...))` only when the check could not run, such as for an input the
plugin cannot read.

# drift-plugin-sdk

SDK for writing [Drift](https://support.smartbear.com/swagger/docs/contract-testing/drift/) plugins in Rust.

This crate is at an early stage and its API will change. It targets the WIT package
`drift:plugins@1.0.0`. It has:

- `DataValue`, a value type, with `pack` and `unpack` to convert it to and from the WIT `data-value`
  record that every call between Drift and a plugin passes.
- `Manifest`, with a builder, for the manifest a plugin returns from `get-manifest`. It sets
  `interface-version` for you.
- `bindings`, the generated Rust types for the WIT `data-values` interface.

It does not yet have bindings for the rest of the WIT, helpers for events or plugin config, or a command
to build a `.plugin` file. A plugin still runs `wit-bindgen` for its own world. See the repository's
`Documentation/proposals/repository-and-releases.md`, §6, for where it is going, and
`Documentation/decisions/` for why it is as it is.

## Where to start

- [The plugin guide](https://github.com/pactflow/drift-plugin-sdk/tree/main/Documentation/guide) describes each
  interface, the data Drift passes to it and what Drift expects back. This README covers only the Rust side.
- [`examples/text-plugin`](https://github.com/pactflow/drift-plugin-sdk/tree/main/sdks/rust/examples/text-plugin) is
  a complete plugin: a data format for `text/plain`. It is the place to start, and to copy from.
- The [Drift plugin example](https://github.com/pactflow/drift-plugin-example) builds a CSV data format and a
  WebSocket transport with this crate, and runs them in Drift.

## Using it

Add the crate, and `wit-bindgen` at the same minor version this crate uses:

```toml
[dependencies]
drift-plugin-sdk = "0.1"
wit-bindgen = "0.62"

[lib]
crate-type = ["cdylib"]
```

A plugin is a WebAssembly component built from a world that you write, naming the interfaces the
plugin implements:

```wit
package component:my-plugin;

world my-plugin {
  export drift:plugins/plugin-manifest@1.0.0;
  export drift:plugins/data-format@1.0.0;
}
```

The conversions are implemented on the types in `drift_plugin_sdk::bindings`, so your plugin's
`wit_bindgen::generate!` must use them for `data-values`. Also give the SDK's `manifest_into_wit!` the
module where the bindings put the manifest, so that you can return the SDK's `Manifest`:

```rust
wit_bindgen::generate!({
    world: "component:my-plugin/my-plugin",
    path: ["wit/plugin.wit", "wit/world.wit"],
    generate_all,
    with: {
        "drift:plugins/data-values@1.0.0": drift_plugin_sdk::bindings::drift::plugins::data_values,
    }
});

drift_plugin_sdk::manifest_into_wit!(exports::drift::plugins::plugin_manifest);
```

### The WIT file

`wit/plugin.wit` is the `drift:plugins` WIT, and your plugin needs its own copy. `wit_bindgen::generate!` reads WIT
from a path in your project, so it cannot use the copy inside this crate. Use the version the crate targets,
`drift_plugin_sdk::WIT_VERSION` (`1.0.0` for this release), from either place:

- Drift's publication, `https://download.pactflow.io/drift/wit/drift-plugins/1.0.0/plugin.wit`, with its
  `SHA256SUMS` beside it;
- this repository at the crate's release tag, `rust/v0.1.0`, as `sdks/rust/wit/plugin.wit`.

When you move to a release of this crate that targets another WIT version, replace the file.

### Where the generated types are

`wit-bindgen` puts the types of an interface your plugin exports under `exports::drift::plugins::<interface>`, and the
types of an interface it only uses under `drift::plugins::<interface>`. A type defined in `interop`, such as
`ForwardParams`, is under `drift::plugins::interop` unless your world also exports `interop`, as a plugin that yields
must:

```rust
use drift::plugins::interop::ForwardParams;                               // world does not export interop
use exports::drift::plugins::data_format::{FutureComputation, Guest};     // world exports data-format
```

### Testing on your machine

Keep the plugin's logic in plain modules, and put the `generate!` call and the `Guest` implementations in a module
that is only built for WebAssembly:

```rust
// lib.rs
pub mod format;              // the plugin's logic: tested with `cargo test`

#[cfg(target_arch = "wasm32")]
mod plugin;                  // generate!, the Guest impls and export!
```

With `crate-type = ["cdylib", "rlib"]`, so that `cargo test` can link the crate, the export glue does not link on the
host: the build fails with undefined `cabi_post_drift:plugins/...` symbols. Behind the `cfg`, it is not built there.
The CSV plugin in the [Drift plugin example](https://github.com/pactflow/drift-plugin-example) is laid out this way.

Build it for `wasm32-wasip2`, and the result is the plugin:

```sh
rustup target add wasm32-wasip2
cargo build --release --target wasm32-wasip2
cp target/wasm32-wasip2/release/my_plugin.wasm my-plugin.plugin
```

### Values

```rust
use drift_plugin_sdk::DataValue;

let value = DataValue::unpack(&wit_value)?;          // from what Drift sent
let reply = DataValue::from("done").pack()?;          // to send back
```

`pack` fails if the value has more than 65,536 nodes below its root, which is the most a `data-value`
can address, or if lists and maps nest more than 128 deep. `unpack` fails on an index that points
outside the node list or not forwards, and on the same nesting. Both return errors you can show.

### The manifest

```rust
use drift_plugin_sdk::{Capability, CapabilityType, Manifest};

let manifest = Manifest::builder("json", "1.2.0")
    .description("Parses and validates JSON")
    .capability(
        Capability::new("json", CapabilityType::DataFormat)
            .metadata("content-type", "application/json")
            .metadata("content-type", "application/*+json"),
    )
    .build()?;
```

`build` fails on a missing name, version or capability key, on a capability type that does not follow
the WIT's numbering, and on metadata that cannot be packed.

A plugin that provides a data format should also answer `supports-content-type` for the same content types.
Drift bundles up to `2610.4.0` match a data format only through `supports-content-type`. See
[Data formats](https://github.com/pactflow/drift-plugin-sdk/blob/main/Documentation/guide/data-formats.md#choosing-the-plugin)
in the plugin guide.

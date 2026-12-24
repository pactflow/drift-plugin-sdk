# Building, installing and debugging

## Building

A plugin is a WebAssembly component, built for `wasm32-wasip2`. Copy the built component to a file with the extension
`.plugin`: that file is the plugin. How you build it depends on the language. For Rust, see the
[crate's README](../../sdks/rust/drift-plugin-sdk/README.md).

To check what a built component imports and exports, use
[`wasm-tools`](https://github.com/bytecodealliance/wasm-tools):

```sh
wasm-tools component wit my-plugin.plugin
```

Every export should carry the WIT version, such as `drift:plugins/data-format@1.0.0`. An export you expected but do
not see means the plugin's world does not name it.

## Installing

Install the plugin into Drift's plugin directory, with its SHA-256 checksum:

```sh
drift component install --file ./my-plugin.plugin --sha256 "$(shasum -a 256 my-plugin.plugin | cut -d' ' -f1)" --yes
```

- `--yes` skips the confirmation. Without it, a script or a CI job with no terminal installs nothing.
- The plugin directory is `~/.drift/plugins` for a standard installation. To use another, set `DRIFT_PLUGIN_DIR` or
  the `plugin_dir` setting. `drift component info <name> --paths` prints the directories Drift uses.

See [Managing Components](https://support.smartbear.com/swagger/docs/contract-testing/drift/how-to-guides/managing-components/)
on the Drift documentation site.

## Using it in a test case

List the plugin in the test case's `plugins` by the `name` in its manifest. Drift first looks for a loaded plugin with
that name. If there is none, it looks for a file with that name and the `.plugin` extension, so give the file the same
name. Its [configuration](runtime.md#configuration) is looked up by the same name:

```yaml
plugins:
  - name: asyncapi
  - name: json
  - name: my-plugin        # my-plugin.plugin
    config:
      timeout-ms: 2000
```

A test case lists every plugin it needs, including Drift's own, such as `asyncapi` and `json`.

## Testing

Test the plugin's logic as ordinary code, on your own machine, and keep the WebAssembly glue as thin as you can.
`wit-bindgen` export glue does not link in a host test build in some languages. The Rust SDK's README shows how to keep
it out.

Then run the plugin in Drift against a real service. The [Drift plugin example](https://github.com/pactflow/drift-plugin-example)
does both, and its CI runs the plugins in a Drift release.

## Debugging

- Run Drift with `--log-level debug`, or `trace`, to see each call Drift makes to a plugin and what came back.
- Log from the plugin with the `logger` import. See [Logging](runtime.md#logging).
- `Unsupported capability <capability>:<key>` means Drift found no plugin for that key. For a transport, check that the
  capability's `key` matches the server's `protocol`, and that the test case lists the plugin.
- A data format that is never called usually means it does not answer `supports-content-type` for the body's content
  type. See [Data formats](data-formats.md#choosing-the-plugin).
- Drift refuses to load a plugin built against a WIT major version it does not implement, and names both versions.
  `drift --version` prints the WIT version Drift implements.

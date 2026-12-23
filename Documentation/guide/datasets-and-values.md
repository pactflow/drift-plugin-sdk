# Datasets and values

Test cases refer to values with expressions of the form `${namespace:expression}`. Two capabilities let a plugin
supply them:

- `DATASET-FILE` (3): the plugin reads a file of test data, and resolves expressions against it. Drift's data plugin
  does this for its YAML dataset files.
- `DATA-VALUES` (4): the plugin resolves expressions in namespaces of its own, without a file. The OpenAPI plugin does
  this, so a test case can use `${product-oas:operation.parameters.id}` to get a value from the current operation.

## Dataset files

A dataset plugin declares `DATASET-FILE` and exports `file-loader` and `data-sets`:

```wit
world my-datasets {
  export drift:plugins/plugin-manifest@1.0.0;
  export drift:plugins/file-loader@1.0.0;
  export drift:plugins/data-sets@1.0.0;
}
```

You can list the content types and file extensions it loads in the capability's metadata, though Drift does not read
them. The data plugin lists:

```yaml
key: dataset-file
capability: 3
metadata:
  - [content-type, application/drift-dataset-file+yaml]
  - [file-ext, yaml]
```

Drift chooses the plugin for a file the same way as for an operation file: it calls `can-load-file` with the file name,
the extension and the first 32 bytes, or `can-load-contents` for a file fetched from a URL. Check for something that
marks your format: the data plugin checks that a YAML file starts with `drift-dataset-file:`. See
[Choosing a file](operation-files.md#choosing-a-file).

Then Drift calls:

```wit
load-file: func(file: file-handle, namespace: option<string>) -> result<list<string-value>, string-value>;
```

Read the file, keep its data in the plugin's memory, and return the names of the datasets in it. Each name is a
namespace that test cases can use in expressions.

```wit
resolve-value: func(dataset: string-value, expression: string-value) -> option<result<data-value, string-value>>;
```

Drift calls `resolve-value` for an expression whose namespace is one of the datasets the test case uses. `dataset` is
the namespace, and `expression` is what follows the colon. Return:

- `some(ok(value))` with the value;
- `some(err(message))` when the dataset is yours but the expression is not valid;
- `none` when the dataset is not one you loaded.

## Data values

A data values plugin declares `DATA-VALUES` and exports `values`. `values` is not in the WIT's `plugin` world, so add
it to your own world by name:

```wit
world my-values {
  export drift:plugins/plugin-manifest@1.0.0;
  export drift:plugins/values@1.0.0;
}
```

```wit
resolve-value: func(dataset: string-value, expression: string-value, operation: data-value) -> option<result<data-value, string-value>>;
```

Drift calls `resolve-value` on each data values plugin in turn, and uses the first answer that is not `none`. So
return `none` for a namespace that is not yours, quickly: every other plugin's expressions reach you too. `operation`
describes the operation the expression is being resolved for.

A plugin can provide both capabilities. Drift then calls `data-sets.resolve-value` before `values.resolve-value`. Make
them give the same answer for the same input.

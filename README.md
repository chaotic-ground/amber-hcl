# amber-hcl

Reads and writes [HCL](https://github.com/hashicorp/hcl) in [Amber](https://amber-lang.com) scripts.
It re-exports [amber-hcl-read](https://github.com/chaotic-ground/amber-hcl-read) and
[amber-hcl-write](https://github.com/chaotic-ground/amber-hcl-write) from one file, so a script that
needs both declares one dependency. Their READMEs explain paths and formatting.

## Usage

Add it to your `Jura.toml` and run `jura install`, which also installs the two libraries:

```toml
[dependencies]
"github.com/chaotic-ground/amber-hcl" = "main"
```

```ab
import { hcl_parse_file, hcl_get, hcl_attribute, hcl_string } from "github.com/chaotic-ground/amber-hcl/hcl.ab"

main {
    const index = hcl_parse_file("versions.tf")?
    const version = hcl_get(index, ".terraform.required_providers.github.version")?
    echo(hcl_attribute("version", hcl_string(version)))
}
```

## Functions

This list is generated from the doc comments by `scripts/docs.sh`, which runs `amber docs`.

<!-- docs start -->

### `hcl_parse`

```ab
pub fun hcl_parse(doc: Text): Text?
```

Parses HCL `doc` into an index for the other functions. Fails with status 2 on a syntax
error, after printing the line and the problem to stderr.

### `hcl_parse_file`

```ab
pub fun hcl_parse_file(path: Text): Text?
```

Reads and parses the HCL file at `path`.

### `hcl_blocks`

```ab
pub fun hcl_blocks(index: Text, path: Text, kind: Text): [Text]?
```

Returns the paths of the blocks of type `kind` in the body at `path` ("" for the document),
in document order. An empty `kind` matches every type.

### `hcl_get`

```ab
pub fun hcl_get(index: Text, path: Text): Text?
```

Returns the value at `path`: strings decoded, numbers and booleans as written, `null`,
and other expressions as their source text. Fails for blocks, lists and objects.

### `hcl_get_bool`

```ab
pub fun hcl_get_bool(index: Text, path: Text): Bool?
```

Returns the boolean at `path`. Fails if it is not one.

### `hcl_get_int`

```ab
pub fun hcl_get_int(index: Text, path: Text): Int?
```

Returns the whole number at `path`. Fails if it is not one.

### `hcl_get_num`

```ab
pub fun hcl_get_num(index: Text, path: Text): Num?
```

Returns the number at `path`. Fails if it is not one.

### `hcl_has`

```ab
pub fun hcl_has(index: Text, path: Text): Bool
```

Tells whether `index` has a value or block at `path`.

### `hcl_items`

```ab
pub fun hcl_items(index: Text, path: Text): [Text]?
```

Returns the paths of the items of the list at `path`.

### `hcl_keys`

```ab
pub fun hcl_keys(index: Text, path: Text): [Text]?
```

Returns the attribute names of the block at `path`, or the keys of the object at `path`.

### `hcl_labels`

```ab
pub fun hcl_labels(index: Text, path: Text): [Text]?
```

Returns the labels of the block at `path`.

### `hcl_len`

```ab
pub fun hcl_len(index: Text, path: Text): Int?
```

Returns the number of items of the list, keys of the object, or attributes of the block
at `path`.

### `hcl_source`

```ab
pub fun hcl_source(doc: Text, index: Text, path: Text): Text?
```

Returns the source text of the block, attribute or value at `path` in `doc`, as written.
An attribute's text runs from its name to the end of its value.

### `hcl_type`

```ab
pub fun hcl_type(index: Text, path: Text): Text?
```

Returns the kind of the value at `path`: block, string, number, bool, null, list, object
or expr (any other expression). The empty path is the whole document, of kind body.

### `hcl_values`

```ab
pub fun hcl_values(index: Text, path: Text): [Text]?
```

Returns the values of the items of the list at `path`, as `hcl_get` does.
Fails if an item is a list or an object.

### `hcl_attribute`

```ab
pub fun hcl_attribute(name: Text, value: Text): Text
```

Returns the attribute `name = value`, with `value` already HCL.

### `hcl_key`

```ab
pub fun hcl_key(name: Text): Text
```

Returns `name` as an object key: as it is if it is an identifier, else quoted.

### `hcl_list`

```ab
pub fun hcl_list(items: [Text]): Text
```

Returns a one-line list of `items`, each already HCL, such as `["a", "b"]`.

### `hcl_list_lines`

```ab
pub fun hcl_list_lines(items: [Text]): Text
```

Returns a list of `items` with one item per line and a trailing comma, as tofu writes
`hashes` in a lock file. An empty list is `[]`.

### `hcl_object`

```ab
pub fun hcl_object(keys: [Text], values: [Text]): Text?
```

Returns a one-line object of `keys` paired with `values` (already HCL), such as
`\{ a = 1, "b c" = 2 }`. Fails if the lengths differ.

### `hcl_string`

```ab
pub fun hcl_string(text: Text): Text
```

Returns `text` as an HCL string literal, quotes included, with `\`, `"`, newlines, tabs,
carriage returns and the template openers `${` and `%{` escaped.

### `hcl_block`

```ab
pub fun hcl_block(kind: Text, labels: [Text], body: Text): Text
```

Returns a block of `kind` with `labels` (quoted for you) around `body`, indented by two
spaces per level. An empty body gives `kind "label" \{}` on one line.

### `hcl_body`

```ab
pub fun hcl_body(items: [Text]): Text
```

Joins attributes and blocks into a body, one per line, lining up the `=` of consecutive
one-line attributes as `tofu fmt` does. A multi-line item ends the run.

<!-- docs end -->

## License

[MPL-2.0](LICENSE)

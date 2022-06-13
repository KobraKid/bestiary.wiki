# Create a Package

## Package Structure

Packages are `package.json` files. Package files all have the same basic structure:

```
{
    "metadata": {
        ...
    },
    "collections": [
        ...
    ]
}
```
Packages may also contain any number of assets (such as sprites/icons). There is no defined structure for assets, but it is recommended to create an `assets` subfolder within the package folder. References to assets from within the `package.json` file should be relative, e.g. `"assets/img1.png"`.

### Metadata

The `metadata` element contains basic information about a package.

```
"metadata": {
    "name": "<Package name>",
    "icon": "<Relative path to icon>",
    "color": "<Color used for theming package list>"
}
```

### Collections

The `collections` element is an array of collections. All collections have the same structure:

```
"collections": [
    {
        "name": "<Collection name>",
        "layout": {
            ...
        },
        "layoutPreview": {
            ...
        },
        "data": [
            ...
        ]
    }
]
```

### Layout / Layout Preview

The `layout`/`layoutPreview` elements describe how an entry in a collection will be displayed. All layout elements have a `type` element, and depending on the type, extra elements which modify the appearance of the layout element.

See [Layout documentation](./Layout.md).

### Data

The `data` element contains the attributes for each entry in a collection. The structure of the `data` element is as follows:

```
"data": [
    {
        "id": "<Entry id>",
        "attributes": {
            ...
        }
    }
]
```

The `id` element must be unique among the other entries in the collection, but does not need to be unique across collections.

The `attributes` element has no defined structure, but it should be flat - nested data is not supported. All elements within the `attributes` element should either be `string`s, `number`s, or `list`s:

```
"attributes": {
    "name": "<Entry name>",
    "number": <Entry number>,
    "sprite": "<Relative path to entry sprite>",
    "linkedItem": ["<Linked collection>", "<Linked entry id>"]
}
```

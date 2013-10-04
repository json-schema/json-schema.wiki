### Proposed keywords

* `unordered`

### Purpose

There are many situations (e.g. lists of tags) where the order of the entries does not matter - and in fact, should not be relied upon.  This keyword would supply meta-data to tools (similar to `title` or `description`), informing them that the array should be considered `unordered`.

This would be a non-validatable keyword.

To create something like a "set", `unordered` could be combined with `uniqueItems`.

### Values

The value of `unordered` would be a boolean, defaulting to `false` if not specified.

### Example

```json
{
    "type": "object",
    "properties": {
        "tags": {
            "type": "array",
            "unordered": true,
            "items": {"$ref": "#/definitions/tag"}
        }
    },
    "definitions": {
        "tag": {
            "type": "string",
            "links": [{
                "rel": "full",
                "href": {
                    "template": "/tags/{tagName}",
                    "vars": {"tagName": "0"}
                }
            }]
        }
    }
}
```

### Concerns

This is presumably in the hyper-schema part of the spec.

This would have no effect on value comparison (for things like "enum").
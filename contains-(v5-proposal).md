### Proposed keywords

* `contains`

We also might want an equivalent for objects (like `containsProperty`).

### Purpose

Specifying that an array must contain *at least one* matching item is awkward.  It can currently be done, but only using some inside-out syntax:

```json
{
    "type": "array",
    "not": {
        "items": {
            "not": {... whatever ...}
        }
    }
}
```

This would replace it with the much neater:

```json
{
    "type": "array",
    "contains": {... whatever ...}
}
```

It would also enable us to specify multiple schemas that must be matched by *distinct* items (which is currently not supported).

### Values

The value of `contains` would be either a schema, or an array of schemas.

### Validation

If the value of `contains` is a schema, then validation would only succeed if at least one of the items in the array matches the provided sub-schema.

If the value of `contains` is an array, then validation would only succeed if it is possible to map each sub-schema in `contains` to a *distinct* array item matching that sub-schema.  Two sub-schemas in `contains` cannot be mapped to the same array index.

### Example

#### Plain schema

```json
{
    "type": "array",
    "contains": {
        "type": "string"
    }
}
```

Valid: `["foo"]`, `[5, null, "foo"]`
Invalid: `[]`, `[5, null]`

#### Array of schemas

```json
{
    "type": "array",
    "items": {"type": "object"},
    "contains": [
        {"required": ["propA"]},
        {"required": ["propB"]}
    ]
}
```

Valid:
* `[{"propA": true}, {"propB": true}]`
* `[{"propA": true}, {"propA": true, "propB": true}]`

Invalid:
* `[]`
* `[{"propA": true}]` - no match for second entry
* `[{"propA": true, "propB": true}]` - entries in `contains` must describe different items

### Concerns

##### Complexity

Validation of the array form is actually slightly complicated to implement.  For example:

```json
{
    "type": "array",
    "contains": [
        {"enum": ["A", "B"]},
        {"enum": ["A", "B", "C"]},
        {"enum": ["A", "D"]},
    ]
}
```

In this case, `["A", "B", "C"]` is valid - but figuring this out programmatically could be complicated.  

Here, the first `contains` entry could match either of the first two array items, and the second entry could match any of the three.  It's only when we get to the third entry that we figure out that there is only one option (`"A"`) - and therefore, the first entry must match `"B"`, and therefore the second entry must match `"C"`.
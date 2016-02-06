### Proposed keywords

This proposal would introduce the new keyword:

* `patternGroups`

which would **replace** the existing keyword:

* `patternProperties`

### Purpose

Currently, schemas can specify a minimum/maximum number of object properties, but they cannot place such constraints on particular groups of properties.

This proposal basically allows us to specify the number of properties that must match a particular pattern.

### Values

The value of `patternGroups` would be an object.  The keys of the object would be regular expressions (exactly like the existing `patternProperties` which it would replace).

The values inside `patternGroups` would be objects, containing zero or more of the following properties:

* `minimum` - the minimum number of properties in the data that MUST match the corresponding pattern
* `maximum` - the maximum number of properties in the data that MUST match the corresponding pattern
* `schema` - the schema that matching properties must follow.

`minimum`/`maximum` would be non-negative integers, and `schema` would be a schema.

### Behaviour

If the instance is an object, then for every entry in `patternGroups`:

1. the set of properties matching that pattern is collected
2. if `minimum` or `maximum` are specified in the `patternGroups` entry, then the size of this property set must be between these values (inclusive)
3. if `schema` is specified in the `patternGroups` entry, then for every property in the property set, the corresponding object member in the instance must follow that schema.

### Example

```json
{
    "type": "object",
    "propertyGroups": {
        "^[a-z]+$": {
            "minimum": 1,
            "schema": {"type": "string"}
        },
        "^[0-9]+$": {
            "minimum": 1,
            "schema": {"type": "integer"}
        }
    }
}
```

This schema expresses the constraint that instance objects must have at least one alphabetic key, and at least one numeric-key.  (This constraint is currently not possible to express).

Additionally, the alphabetic keys must hold strings, and the numeric keys must hold integers.

Valid: `{"abc": "foo", "123": 456}` 
Invalid: `{"abc": "foo", "def": "bar"}`

### Concerns

##### Backwards-compatability

It would replace an existing property, which complicates the move from v4 to v5.

##### Different design approach from `properties`/`required`.

Maybe instead of `patternGroups` it is better not to touch `patternProperties` and to introduce `patternRequired` instead? Its value could be:

- array of patterns (simple form simply requiring at least one property matching the pattern)
- map of patterns where each pattern would map to an object with minimum/maximum property

The advantages of `patternRequired` over `patternGroups` are:

- backward compatible
- keeps simple syntax of `patternProperties`
- provides simple syntax to require that pattern property exists (`patternRequired` is array of strings)
- more advanced and verbose syntax for those who needs to limit the number of properties matching pattern (`patternRequired` is an object)
### Proposed keywords

This proposal would introduce one of new keywords:

* `patternGroups` or `patternRequired`

`patternGroups` would **replace**, `patternRequired` would **complement** the existing keyword:

* `patternProperties`

### Purpose

Currently, schemas can specify a minimum/maximum number of object properties, but they cannot place such constraints on particular groups of properties.

This proposal basically allows us to specify the number of properties that must match a particular pattern.

### Values

#### `patternGroups`

The value of `patternGroups` would be an object.  The keys of the object would be regular expressions (exactly like the existing `patternProperties` which it would replace).

The values inside `patternGroups` would be objects, containing zero or more of the following properties:

* `minimum` - the minimum number of properties in the data that MUST match the corresponding pattern
* `maximum` - the maximum number of properties in the data that MUST match the corresponding pattern
* `schema` - the schema that matching properties must follow.

`minimum`/`maximum` would be non-negative integers, and `schema` would be a schema.

#### `patternRequired`

The value can be:

* array of patterns (simple form requiring at least one property matching the pattern)
* map of patterns where each pattern would map to an object with `minimum`/`maximum` properties


### Behaviour

#### `patternGroups`

If the instance is an object, then for every entry in `patternGroups`:

1. the set of properties matching that pattern is collected
2. if `minimum` or `maximum` are specified in the `patternGroups` entry, then the size of this property set must be between these values (inclusive)
3. if `schema` is specified in the `patternGroups` entry, then for every property in the property set, the corresponding object member in the instance must follow that schema.

#### `patternRequired`

If the instance is an object and `patternRequired` is an array of patterns, the data to be valid should have at least one property matching each pattern (the same property can match multiple patterns).

If the instance is an object and `patternRequired` is an object then the number of properties matching patterns should be within the limits set by corresponding (optional) `minimum`/`maximum` properties.


### Example `patternGroups`

```json
{
    "type": "object",
    "patternGroups": {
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

### Example with `patternRequired`

```json
{
    "type": "object",
    "patternProperties": {
        "^[a-z]+$": {"type": "string"},
        "^[0-9]+$": {"type": "integer"}
    },
    "patternRequired": ["^[a-z]+$", "^[0-9]+$"]
}
```

or

```json
{
    "type": "object",
    "patternProperties": {
        "^[a-z]+$": {"type": "string"},
        "^[0-9]+$": {"type": "integer"}
    },
    "patternRequired": {
        "^[a-z]+$": { "minimum": 1 },
        "^[0-9]+$": { "minimum": 1 }
    }
}
```

Both these schemas expresses the constraint that instance objects must have at least one alphabetic key, and at least one numeric-key.  (This constraint is currently not possible to express).

Additionally, the alphabetic keys must hold strings, and the numeric keys must hold integers.

Valid: `{"abc": "foo", "123": 456}` 
Invalid: `{"abc": "foo", "def": "bar"}`

The first syntax of `patternRequired` is the simplest and consistent with `properties`/`required`. The second option allows to require more than one property and also to limit the maximum number of properties.


### Concerns for `patternGroups`

##### Backwards-compatability

It would replace an existing property, which complicates the move from v4 to v5.

##### Different design approach from `properties`/`required`.

The advantages of `patternRequired` over `patternGroups` are:

- backward compatible
- keeps simple syntax of `patternProperties`
- provides simple syntax to require that pattern property exists (`patternRequired` is array of strings)
- more advanced and verbose syntax for those who needs to limit the number of properties matching pattern (`patternRequired` is an object)
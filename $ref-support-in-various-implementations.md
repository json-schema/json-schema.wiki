_under construction_

## Purpose

JSON Schema has two keywords allowing for one schema to refer to another schema, or part of another schema (even itself):

* `$ref`,
* `id`.

Support for these two keywords vary quite a lot between implementations. This page will list:

* common usage scenarios for both of these keywords;
* whether a particular implementation supports this usage scenario.

## Usage scenarios

### Inline schema reference using JSON Pointer

#### Schema

```json
{
    "$ref": "#/definitions/sub",
    "definitions": {
        "sub": { "type": "string" }
    }
}
```

#### Expected results

This:

```json
"foo"
```

validates sucessfully.

This:

```json
3
```

fails to validate.

## Implementation support

_TODO_

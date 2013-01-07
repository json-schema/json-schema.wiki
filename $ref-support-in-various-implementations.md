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

Data:

```json
"foo"
```

Schema:

```json
{
    "$ref": "#/definitions/sub",
    "definitions": {
        "sub": { "type": "string" }
    }
}
```

Expected result: validates successfully.

## Implementation support

_TODO_

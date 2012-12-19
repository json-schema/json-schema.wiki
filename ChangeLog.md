## Note

This page lists differences with draft v3.

Links:

* core: https://github.com/json-schema/json-schema/blob/next/proposals/json-schema-core.txt
* validation: https://github.com/json-schema/json-schema/blob/next/proposals/json-schema-validation.txt
* hyperschema: https://github.com/json-schema/json-schema/blob/next/proposals/json-schema-hypermedia.txt

## General

* Specification is split: core, validation, hyperschema, others?

## Core specification

* Mandate JSON Reference (and, therefore, JSON Pointer) support.
* Define canonical/inline addressing; add example for inline addressing.
* Define JSON equality, root schema, subschema, instance, keyword.
* Define schema/instance correlation using existing protocol headers.

## Validation specification

* Highlight interoperability concerns: numeric instances, regular expressions.
* Reword keyword section completely; separate instance validation from children validation.

### New keywords

The following new keywords have been introduced:

* `anyOf` (match at least one schema in the schema array),
* `allOf` (match all schemas in the schema array),
* `oneOf` (match exactly one schema in the schema array),
* `not` (do not match the schema),
* `multipleOf` (replaces `divisibleBy`),
* `minProperties` and `maxProperties` (the minimum and maximum number of members in an object instance).

### Keyword differences

#### type

When the value is an array, schemas are no longer allowed as elements. Also, the array must have at least one element.

Before:

```json
{
    "type": [ "string", { "other": "schema" } ]
}
```

Now:
```json
{
   "anyOf": [
       { "type": "string" },
       { "other": "schema" }
    ]
}
```

#### dependencies

A single string in a property dependency is no longer allowed, only arrays are allowed.

Before:

```json
{
    "dependencies": { "a": "b" }
}
```

Now:

```json
{
    "dependencies": { "a": [ "b" ] }
}
```

#### required

Before, it was an attribute of subschemas in `properties`. It is now a first level keyword playing the same role, and has a string array as an argument.

Before:

```json
{
    "properties": {
        "p": {
            "type": "string",
            "required": true
        },
        "q": {
            "type": "string",
            "required": true
        }
    }
}
```

Now:

```json
{
    "properties": {
        "p": { "type": "string" },
        "q": { "type": "string" }
    },
    "required": [ "p", "q" ]
}
```

### Removed keywords

#### disallow

Use a combination of `not` and `anyOf` according to the situation.

Before:

```json
{
    "disallow": [ "string", "boolean" ]
}
```

Now:

```json
{
    "not": { "type": [ "string", "boolean" ] }
}
```

Before:

```json
{
    "disallow": [ "string", { "other": "schema" } ]
}
```

Now:
```json
{
    "not": {
        "anyOf": [
            { "type": "string" },
            { "other": "schema" }
        ]
    }
}
```

#### extends

Use `allOf`.

Before:

```json
{
    "a": "b",
    "extends": { "c": "d" }
}
```

Now:

```json
{
    "allOf": [
        { "a": "b" },
        { "c": "d" }
    ]
}
```

#### divisibleBy

Replaced with `multipleOf`.

Before:

```json
{
    "divisibleBy": 3.2981
}
```

Now:

```json
{
    "mutipleOf": 3.2981
}
```

## Hyperschema

TODO
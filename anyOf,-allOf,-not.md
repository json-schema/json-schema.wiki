## What are these

Those are proposed keywords which will allow to get rid of the following complexities:

* schemas in <tt>type</tt> and <tt>disallow</tt>;
* schema dependencies in <tt>dependencies</tt>;
* the whole <tt>extends</tt> keyword -- and <tt>disallow</tt> as well, ultimately.

## <tt>anyOf</tt>

### Description

An instance is valid against this keyword if and only if it is valid against at least one schema in this keyword's value.

### Valid values

The value of this keyword MUST be an array. This array MUST have at least one element.

Each element of this array MUST be an object, and each object MUST be a valid JSON Schema.

## <tt>allOf</tt>

### Description

An instance is valid against this keyword if and only if it is valid against all the schemas in this keyword's value.

### Valid values

The value of this keyword MUST be an array. This array MUST have at least one element.

Each element of this array MUST be an object, and each object MUST be a valid JSON Schema.

## <tt>not</tt>

### Description

An instance is valid against this keyword if and only if it fails to validate against this keyword's value.

### Valid values

The value of this keyword MUST be an object. This object MUST be a valid JSON Schema.

## Examples

### Replacing schemas in <tt>type</tt>

Before:

```json
{
    "type": [ "string", "boolean", { "schema1": "here" }, { "schema2": "here" } ]
}
```

After:

```json
{
    "anyOf": [
        { "type": [ "string", "boolean" ] },
        { "schema1": "here" },
        { "schema2": "here" }
    ]
}
```

### Replacing schemas in <tt>disallow</tt>

Before:

```json
{
    "disallow": [ "string", "boolean", { "schema1": "here" }, { "schema2": "here" } ]
}
```

After:

```json
{
    "not": {
        "anyOf": [
            { "type" [ "string", "boolean" ] },
            { "schema1": "here" },
            { "schema2": "here" }
        ]
    }
}
```

### Replacing <tt>extends</tt>

Before:

```json
{
    "keyword": "here",
    "extends": [ { "schema1": "here" }, { "schema2": "here" } ]
}
```

After:

```json
{
    "allOf": [
        { "keyword": "here" },
        { "schema1": "here" },
        { "schema2": "here" }
    ]
}
```

### Replacing schema dependencies in <tt>dependencies</tt>

Before:

```json
{
    "dependencies" : {
        "p": { "schema": "here" }
    }
}
```

After (**note**: <tt>required</tt> is here written as it will be in draft v4)

```json
{
    "anyOf": [
        { "not": { "required": [ "p" ] } },
        { "schema": "here" }
    ]
}
```

<b>BROKEN!</b> As was pointed out, this fails to require that an LDO be tied to the presence of a given property, as in:

```json
{
    "dependencies" : {
        "p": {
            "links": [
                {
                    "href": "http://example.com/",
                    "rel": "home"
                }
            ]
        }
    }
}
```

It therefore looks as if schema dependencies are here to stay... Unless an alternative is proposed, but I just fail to find one at the moment.
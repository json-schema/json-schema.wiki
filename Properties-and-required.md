## Description

An object instance is valid against these two keywords if and only if one of these conditions are true:
* the instance is not an object, or:
* the instance is an object, and both the following are true:
    * for every property specified using the <tt>required</tt> property (as described below), there is a value defined in the instance
    * for every property of the instance that has a corresponding entry in the schema's <tt>properties</tt>, the value of that instance in the property is valid according to the schema listed under <tt>properties</tt>

## Valid values

The value of the <tt>properties</tt> keyword MUST be an object.

A member value for this object MUST be an object. What is more, this object MUST be a valid JSON Schema.

This JSON Schema MAY contain a <tt>required</tt> keyword. In this case, this keyword's value MUST be a boolean. If the schema does not contain this keyword, implementations MAY consider this keyword as being present with boolean value <tt>false</tt>.

### Note

Strictly speaking, <tt>required</tt> is a strange beast because it has no meaning in and of itself. It only has a meaning with regards to the enclosing keyword's value, and only if this keyword is indeed <tt>properties</tt>. For instance, this is a perfectly legal schema:

```json
{
    "items": { "required": true }
}
```

but <tt>required</tt> here serves no purpose.

## Example: <tt>properties</tt>

Considering this schema:

```json
{
    "properties": {
        "a": { "type": "string" }
    }
}
```

then the following instances are valid:

```json
{
    "a": "foo"
}
```

```json
{
    "b": []
}
```

but the following is not:

```json
{
    "a": 1.5
}
```

## Example: <tt>required</tt>

Considering this schema:

```json
{
    "properties": {
        "a": { "required": true },
        "b": { "required": false }
    }
}
```

then the following instance is valid:

```json
{
    "a": "foo"
}
```

but the following is not:

```json
{
    "b": "meh"
}
```

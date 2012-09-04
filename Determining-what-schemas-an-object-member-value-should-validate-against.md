## Implied keywords

For a given object member, keywords (or their absence thereof) implied into determining schemas (because there can be _more than one_) the value associated with this member must validate against are:

* <tt>properties</tt>,
* <tt>patternProperties</tt>,
* <tt>additionalProperties</tt>.

**NOTE:** at this point in the validation process, the object instance itself has **already been validated** by all the relevant keywords.

## Default values for the three implied keywords

When absent, all three keywords have an empty object as a value. The difference comes form the fact that with regards to <tt>additionalItems</tt>, this empty object MUST be considered as an empty JSON Schema.

Note also that if <tt>additionalItems</tt> has boolean value <tt>true</tt>, it is equivalent to an empty schema.

This page starts with the algorithm to determine the set of schemas which an instance must obey, and will then give examples.

## Algorithm to determine the schemas which an object member value must validate against

We start with an empty set of schemas, which we will call <tt>s</tt>.

### Schemas from <tt>properties</tt>

If one member of the <tt>properties</tt> keyword value has the same value than the target member of the object instance, then the corresponding value of <tt>properties</tt> (which is a schema) is added to <tt>s</tt>.

But this does not end here...

### Schemas from <tt>patternProperties</tt>

For the recall: members (keys) of <tt>patternProperties</tt> are ECMA 262 regular expressions (see [pattern](pattern)). We will call <tt>pp</tt> the set of members of <tt>patternProperties</tt> and will refer to the members of this set as regexes in this section.

For each regex in <tt>pp</tt>, if it matches the target member successfully, then the value associated to that regex (again, a schema) is _also_ added to <tt>s</tt>.

**This means that several schemas may be added to the set at this step!**

### <tt>additionalProperties</tt>

At this stage, the value of <tt>additionalProperties</tt> is added to the set **if and only <tt>s</tt> was previously empty**.

## Example

(note: the set <tt>s</tt> above will be materialized as a JSON array in this section)

Consider this schema:

```json
{
    "type": "object",
    "properties": {
        "p1": { "type": "string" }
    },
    "patternProperties": {
        "p": { "minLength": 10 },
        "1": { "format": "host-name" }
    },
    "additionalProperties": {
        "disallow": "boolean"
    }
}
```

And this object instance:

```json
{
    "p1": "json-schema.org",
    "p2": "slippery slope",
    "x": null
}
```

### For object member <tt>p1</tt>

* <tt>properties</tt> in the schema has a member by the same name. The associated schema is therefore added to the set which is now:

```json
[ { "type": "string" } ]
```

* both regexes in <tt>patternProperties</tt> successfully match <tt>p1</tt>, so schemas associated with _both_ of these regexes (members) are added to the set, which is now:

```json
[ { "type": "string" }, { "minLength": 10 }, { "format": "host-name" } ]
```

* the set is not empty at this point, therefore we don't need to add the schema associated with <tt>additionalProperties</tt>. The final set of schemas which the value of member <tt>p1</tt> must obey is therefore:

```json
[ { "type": "string" }, { "minLength": 10 }, { "format": "host-name" } ]
```

### For object member <tt>p2</tt>

* there is no member by the same name in <tt>properties</tt>. At this step, the set is therefore empty:

```json
[]
```

* regex <tt>p</tt> matches <tt>p2</tt> successfully, not regex <tt>1</tt>. The schema associated with regex <tt>p</tt> is therefore added to the set:

```json
[ { "minLength": 10 } ]
```

* as in the previous example, as the set is not empty at this point, <tt>additionalProperties</tt> needs not be considered; the final set of schemas which the value of member <tt>p2</tt> must obey is therefore:

```json
[ { "minLength": 10 } ]
```

### For object member <tt>x</tt>

* there is no member by the same name in <tt>properties</tt>. At this step, the set is therefore empty:

```json
[]
```

* none of the regexes in <tt>patternProperties</tt> match <tt>x</tt> successfully. The set is _still_ empty:

```json
[]
```

* the set being empty at this point, this time, the schema associated with <tt>additionalProperties</tt> must be added; the final set of schemas which the value of member <tt>p2</tt> must obey is therefore:

```json
[ { "disallow": "boolean" } ]
```

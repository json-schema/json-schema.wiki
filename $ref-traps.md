## Foreword

If you implement JSON Reference support in your JSON Schema implementation, all points below should be considered carefully.

Some of these points are already mentioned by the JSON Reference draft, so if you have read the draft already, this may not be news to you.

## Unable to dereference a URI

This can of course happen. For the most obvious protocol out there, <tt>http</tt>, you may encounter a 404, for instance.

Or you may not support the URI scheme at all.

## JSON References can be multiple

It can happen that you have this reference to resolve:

```json
{
    "$ref": "http://one.site/oneschema.json#"
}
```

and when you resolve that reference, you have _yet another_ JSON reference:

```json
{
    "$ref": "otherschema.json#"
}
```

In this case, you MUST also resolve that reference, and so on, until you fetch content which is not a JSON Reference.

## JSON References can loop

The most simple JSON Schema with a <tt>$ref</tt> loop:

```json
{
    "$ref": "#"
}
```

(<tt>#</tt> refers to the schema itself -- FIXME: make page)

Of course, this is a "single" ref loop, so here is a more involved example (and this is still only a "local only" example):

```json
{
    "$ref": "#/a",
    "a": { "$ref": "#/b" },
    "b": { "$ref": "#/a" }
}
```

This situation should of course be detected and acted upon appropriately!

## A JSON Reference can resolve to anything:

### a JSON document which is not a JSON Schema...

This is a perfectly legal content which a JSON Reference can lead to:

```json
3
```

### or something else entirely, which is not JSON at all...

```
{
    "$ref": "https://github.com/json-schema/json-schema"
}
```

### which means...

You must also handle these!

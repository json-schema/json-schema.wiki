## Foreword

If you implement JSON Reference support in your JSON Schema implementation, all points below should be considered carefully.

Some of these points are already mentioned by the JSON Reference draft, so if you have read the draft already, this may not be news to you.

## Unable to dereference a URI

This can of course happen. For the most obvious protocol out there, <tt>http</tt>, you may encounter a 404, for instance. Or the URI scheme may not be supported.

It should be noted that the draft _does not_ dictate a specific implementation behavior in this kind of situation. Some implementations may choose to fail, others may not.

## JSON References can be chained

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

## A JSON Reference can resolve to anything

A JSON reference is only a URI, and if you happen to be able to dereference that URI, the content type is undefined.

Which means, you may get a valid JSON document which is not a schema. For instance:

```json
3
```

Or you may get something which is not even JSON:

```
Hello!
```

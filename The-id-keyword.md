## Foreword

The current draft has this to say with regards to <tt>id</tt>:

```
5.27.  id

   This attribute defines the current URI of this schema (this attribute
   is effectively a "self" link).  This URI MAY be relative or absolute.
   If the URI is relative it is resolved against the current URI of the
   parent schema it is contained in.  If this schema is not contained in
   any parent schema, the current URI of the parent schema is held to be
   the URI under which this schema was addressed.  If id is missing, the
   current URI of a schema is defined to be that of the parent schema.
   The current URI of the schema is also used to construct relative
   references such as for $ref.
```

Unfortunately, this leaves a lot of ground undefined. This page shows examples of confusing usages of <tt>id</tt>, and why such usages should effectively be discouraged.

## Examples of ill-defined ids

### A parent schema with a relative path id

This, according to the draft, is valid:

```json
{
    "id": "a/b.json"
}
```

Now, let us imagine that you have originally downloaded this schema from, say, <tt>http://some.site/schemas/main.json</tt>. And let us imagine that within this schema, there is another contained schema which attempts to refer to this very schema like this:

```json
{
    "id": "a/b.json",
    "subschema": { "$ref": "a/b.json" }
}
```

There are two serious problems with that:

* How do you interpret that sentence from the draft: "[...]If the URI is relative it is resolved against the current URI of the parent schema it is contained in."? Here, you have downloaded the schema from <tt>http://some.site/schemas/main.json</tt>, does that mean this schema's URI is <tt>http://some/site/schemas/a/b.json</tt>? That the schema should be accessible using _both_ of these URIs? If yes, this means you forbid yourself any access to an hypothetical schema by the second URI.
* Should you choose the second solution, <tt>$ref</tt> would not resolve, since resolving <tt>a/b.json</tt> against <tt>http://some/site/schemas/a/b.json</tt> leads to... <tt>http://some/site/schemas/a/a/b.json</tt>!

Basically, such an id is nothing short of useless. Don't do that!

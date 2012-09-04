## Basic definitions

### JSON Schema

A JSON Schema is a JSON Object, as defined by the [JSON RFC](http://tools.ietf.org/html/rfc4627). The simplest JSON Schema is:

```json
{}
```

which validates everything.

### Parent Schema

Schemas _can_ be nested. For instance, this is a legal JSON Schema:

```json
{
    "name": "parent"
    "properties": {
        "p": { "type": "string" }
    }
}
```

A _parent schema_ is a schema which enclosing schema is itself. In the example above, the schema with name <tt>parent</tt> is a parent schema. <tt>{ "foo": "bar" }</tt>, however, is not: its enclosing schema is the schema with name <tt>parent</tt>.

### Keywords, instance

In the scope of JSON Schema, what is called _members_ (ie, keys of an object) in the JSON RFC will be called **keywords** (or schema keywords). A JSON document to be analyzed by a JSON Schema is called an **instance**.

Schema keywords can be further divided according to their purpose (_OK, I made this up and this is not in the draft yet, but I think it is a decent way of sorting them out_). Each purpose has its own, dedicated wiki page:

* **[identifying keywords](identifying keywords)**: these keywords help identify the schema in a unique way. Those are <tt>$ref</tt> and <tt>id</tt>.
* **[validation keywords](validation keywords)**: these keywords are used by implementations to actually validate instances.
* **[informational keywords](informational keywords)**: these keywords add documentation to a JSON Schema. This documentation can be displayed to the user interactively so that she understand the purpose of the data which is being produced.

### Handling of unknown keywords

Implementations are free to add support for keywords not defined here. However, it can be the case that one implementation "A" this particular keyword one meaning and implmentation "B" another.

Therefore, it is recommended that unknown keywords be purely and simply ignored. "Recommended" only because the draft does not actually specify a policy to handle them. In essence, this means that:

```json
{ "foo": "bar" }
```

is equivalent to an empty schema. Ignoring unknown keywords (instead of raising an error, for instance) is also what allows such schemas to be written:

```json
{
    "schema1": { "type": "string" },
    "schema2": { "type": "boolean" }
}
```

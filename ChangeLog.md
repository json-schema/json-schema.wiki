## Note

This page lists differences with draft v3.

## General

* Specification is split: core (in progress), validation (in progress), others (todo)

## Core specification

* Mandate JSON Reference support
* Define canonical/inner schema addressing, explain "id"
* Define JSON equality, root schema, subschema, instance
* Define schema/instance correlation using existing protocol headers

## Validation specification

* Highlight interoperability concerns: numeric instances, regular expressions
* Reword keyword section completely; separate instance validation from children validation
* New keywords: `minProperties`, `maxProperties`, `anyOf`, `allOf`, `oneOf`, `not`
* Removed keywords: `extends`, `disallow`
* `type` now only accepts primitive types as values
* What was called "schema" is now called "schema-core.json", you can see it <a href="https://github.com/json-schema/json-schema/blob/next/proposals/schema-core.json">here</a>.

## TODO

Many things, including:

* `format`. Split semantic validation to another draft?
* `$schema`, and associated files
* `links`
* `default`, `title`, `description`: in validation proper; word interactive validation processing appropriately (easier said than done, that...)

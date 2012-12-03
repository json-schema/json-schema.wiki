## Note

This page lists differences with draft v3.

Links:

* core: https://github.com/json-schema/json-schema/blob/next/proposals/json-schema-core.txt
* validation: https://github.com/json-schema/json-schema/blob/next/proposals/json-schema-validation.txt
* hyperschema: https://github.com/json-schema/json-schema/blob/next/proposals/json-schema-hypermedia.txt

## General

* Specification is split: core, validation, hyperschema, others?

## Core specification

* Mandate JSON Reference support.
* Define canonical/inline addressing; add example for inline addressing.
* Define JSON equality, root schema, subschema, instance, keyword.
* Define schema/instance correlation using existing protocol headers.

## Validation specification

* Highlight interoperability concerns: numeric instances, regular expressions.
* Reword keyword section completely; separate instance validation from children validation.

### Keyword differences

* New keywords: `anyof`, `allOf`, `oneOf`, `not`
* Removed keywords: `disallow`, `extends`
* Changes to existing keywords:
    * `required` is now an array in the parent object schema (instead of a boolean in the child schemas)
    * `type` now only accepts a single string as an argument (<b>under [discussion](https://github.com/json-schema/json-schema/issues/39)</b>), which is one of the seven JSON Schema primitive types (`any` is no longer possible -- `number` still includes `integer`);
    * `dependencies` now only accepts schema dependencies (<b>under [discussion](https://github.com/json-schema/json-schema/issues/37)</b>).

## Hyperschema

TODO
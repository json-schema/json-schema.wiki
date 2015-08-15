### Proposed keywords

This proposal modifies the existing properties:

* `title`
* `description`

This proposal would also apply to the proposed [`enumNames`](enumNames-\(v5-proposal\)) keyword, if that makes it in.

### Purpose

This modification would allow inclusions of multiple translated values for the specified properties.

Currently, schemas can only specify meta-data in one language at a time.  Different localisations *may* be requested by the client using the HTTP `Accept-Language` header, but that requires multiple (largely redundant) requests to get multiple localisations, and is only available over HTTP (not when pre-loading schemas, for instance).

### Values

In addition to the current string values (which are presumed to be in the language of the document), the values of these keywords may be an object.

The keys of such an object should be IETF Language Tags, and the values must be strings.

### Behaviour

When the value of the keyword is an object, the most appropriate language tag should be selected by the client, and the string value used as the value of the keyword.

### Example

```json
{
    "title": {
        "en": "Example schema",
        "de": ...
    }
}
```

### Concerns

Schemas with many languages could end up quite bulky.

In fact, the `Accept-Language` option is in many ways more elegant, as the majority of the time only one language will be used by the client (and the other localisations will simply be noise).  However, this option is not available in all situations. One might also avoid the extra bulk by using JSON references (and thereby also enable localisation files to contain all translatable text).
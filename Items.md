## Description

An array instance is _always_ structurally valid with regards to this keyword; this keyword is meant to validate the _elements_ of an array instance.

## Valid values

This keyword's value MUST be either an object or an array.

If it is an object, this object MUST be a valid JSON Schema.

If it is an array, elements of this array MUST be objects, and each of these objects MUST be a valid JSON Schema.

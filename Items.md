## Description

Validation of an array instance always succeeds with regards to this keyword. The purpose of <tt>items</tt> is to validate an array instance's children (ie, elements).

## Valid values

This keyword's value MUST be either an object or an array.

If it is an object, this object MUST be a valid JSON Schema.

If it is an array, elements of this array MUST be objects, and each of these objects MUST be a valid JSON Schema.

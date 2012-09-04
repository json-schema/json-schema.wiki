## Description

An array instance is <tt>always</tt> valid with regards to this keyword. This keyword's purpose is to validate the elements of an array instance.

## Valid values

This keyword's value MUST be either an object or an array.

If it is an object, this object MUST be a valid JSON Schema.

If it is an array, elements of this array MUST be objects, and each of these objects MUST be a valid JSON Schema.

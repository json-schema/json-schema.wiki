## Description

An instance is valid against this keyword if and only if one of the following is true:
* the instance is not an array
* the instance is an array, the value of <tt>items</tt> is an object, and every item in the instance is valid according to the schema specified by <tt>items</tt>
* the instance is an array, the value of <tt>items</tt> is an array, and for each item at index <tt>i</tt>, one of the following is true:
    * <tt>i</tt> is less than the length of <tt>items</tt>, and the item is valid according to the schema specified by the <tt>i</tt>th entry in <tt>items</tt>, or:
    * <tt>i</tt> is greater than or equal to the length of <tt>itemts</tt> (meaning there is no corresponding schema to validate against).

When the value of <tt>items</tt> is an array, this is referred to as "tuple typing", as this form is useful in describing the "tuple" concept from computer science and mathematics.

## Valid values

This keyword's value MUST be either an object or an array.

If it is an object, this object MUST be a valid JSON Schema.

If it is an array, elements of this array MUST be objects, and each of these objects MUST be a valid JSON Schema.

## Example 1

With this schema:
```json
{
  "items": {"type": "integer"}
}
```

the following values are valid:
* <tt>[]</tt>
* <tt>[0, 5, -19]</tt>
* <tt>[3, 3, 3, 3]</tt>

and the following values are invalid:
* <tt>["1"]</tt>
* <tt>[1, 2, "3"]</tt>

## Example 2: tuple typing

With this schema:
```json
{
  "items": [
    {"type": "integer"},
    {"type": "string"},
    {"type": "boolean"}
  ]
}
```

the following values are valid:
* <tt>[]</tt>
* <tt>[1]</tt>
* <tt>[1, "two", false]</tt>
* <tt>[1, "two", false, "extra value"]</tt>

and the following values are invalid:
* <tt>["one"]</tt>
* <tt>["extra value", 1, "two", false]</tt>
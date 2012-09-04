## Description

The validity of an array instance with regards to this keyword depends on both the type of this keyword's value and the type of the <tt>items</tt> keyword's value.

### If <tt>additionalItems</tt> is boolean value <tt>true</tt>

If <tt>additionalItems</tt> is boolean value <tt>true</tt>, validation of the instance always succeeds.

### If <tt>additionalItems</tt> is an object

If <tt>additionalItems</tt> is an object, validation of the instance always succeeds.

### If <tt>items</tt> is an object

If <tt>items</tt> is an object, validation of the instance always succeeds, regardless of the value of <tt>additionalItems</tt>.

### If <tt>items</tt> is an array

If <tt>items</tt> is an array and <tt>additionalItems</tt> has boolean value <tt>false</tt>, then the array instance is valid if and only if its number of elements is less than, or equal to, the numer of elements in <tt>items</tt>.

## Valid values

The value of <tt>additionalItems</tt> MUST be either a JSON boolean or a JSON object. If it is a JSON object, this object MUST be a valid JSON Schema.

Boolean value <tt>true</tt> can be considered equivalent to an empty schema.

## Examples

Given this schema:

```json
{
    "items": [ {}, {}, {} ],
    "additionalItems": false
}
```

the following instances are valid:

* <tt>[ 1, 2, 3 ]</tt>;
* <tt>[ { "gloubi": "boulga" }, null ]</tt>;
* <tt>[]</tt>;

the following instances are invalid:

* <tt>[ "this", "array", "has", "too", "many", "elements" ]</tt>;
* <tt>[ 1, 2, 3, 4 ]</tt>;
* <tt>[ true, false, null, [ "a", "b", 32 ] ]</tt>.

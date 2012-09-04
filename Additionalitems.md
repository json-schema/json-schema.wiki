## Description

The validity of an array instance with regards to this keyword depends on both this keyword's value and the value of the <tt>items</tt> keyword:

* if **the value of <tt>items</tt>** is an object, validation of the instance always succeeds, regardless of the value of <tt>additionalItems</tt>;
* if the value of <tt>additioanlItems</tt> is boolean value <tt>true</tt> or is an object, validation of the instance always succeeds;
* if the value of <tt>additionalItems</tt> is boolean value <tt>false</tt> and the value of <tt>items</tt> is an array (which is must be at this point, since it is not an object, see [items](items)), the instance is valid if and only if its number of elements is less than, or equal to, the number of elements in the array value of <tt>items</tt>.
* if the value of <tt>additionalItems</tt> is an object, and the value of <tt>items</tt> is an array, then the instance is valid if and only if all elements with index <tt>i > n</tt> (where <tt>n</tt> is the number of elements in <tt>items</tt>) are valid with regards to the schema described in <tt>additionalItems</tt>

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

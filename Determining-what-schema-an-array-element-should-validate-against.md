## Implied keywords

For an array instance, keywords (or their absence, thereof) implied into determining what schema an element of this array should validate against are:

* <tt>items</tt>,
* <tt>additionalItems</tt>.

**NOTE**: at this point, the array instance itself **is already validated**, which means it has passed the validation process for all items related keywords.

## If <tt>items</tt> is absent

If <tt>items</tt> is absent, its default value is the empty schema. Which means all items are valid. The end ;)

## If <tt>items</tt> is an object</tt>

In this case, all elements of the array instance MUST be valid against the <tt>items</tt> keyword value, which is a JSON Schema (see [items](items)).

## Otherwise: <tt>items</tt> is an array

Again, see [items](items).

If this is an array, then the schema which a particular array element must validate against depends on its index. There are two possibilities:

### The element index is less than, or equal to, the highest index in the <tt>items</tt> array

In this case, the element MUST be valid against the schema found at the given index in the <tt>items</tt> array.

### The element index is greater than the highest index in the <tt>items</tt> array

In this case, it depends on the value of <tt>additionalItems</tt>:

#### If <tt>additionalItems</tt> is boolean <tt>true</tt>, or absent

This is equivalent to <tt>additionalItems</tt> being an empty schema, which means the element always validates successfully.

#### If <tt>additionalItems</tt> is an object

If it is an object, then by the rules, it is a valid JSON Schema (see [additionalItems](additionalItems)). In this case, the element MUST validate successfully against that schema.

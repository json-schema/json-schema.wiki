## Foreword

In this page, you will find links to all currently existing defined validation keywords, and notes on the validation process itself.

### Primitive types defined by JSON Schema

JSON Schema defines the following primitive types (in alphabetical order):

* **array**: any JSON array;
* **boolean**: JSON values <tt>true</tt> and <tt>false</tt>;
* **integer**: this is not defined in the JSON RFC per se; an integer is a numeric instance with _no_ decimal part;
* **number**: this is any JSON numeric instance (therefore, with or without a decimal part, which means every "integer" is also a "number");
* **null**: the single JSON value <tt>null</tt>;
* **object**: any JSON object;
* **string**: any JSON string.

Some keywords only apply to a defined set of primitive types, while other keywords apply to all instances. Sections below sort keywords according to this criterion.

### The validation process

It is important to understand that the reasoning behind the validation process as described here is fundamentally different than the one described by draft v3.

In the keywords as described below, **instance validation of container instances (arrays, objects) DO NOT account for children (array elements, object values)**. The validation of children instance is the purpose of a separate section entirely. This means that, for instance, an array instance is _always_ valid with regards to the <tt>items</tt> keyword since this keyword does not influence validation of the array instance _structure_, but validation of this array's _elements_.

This is done for a reason: I strongly believe it is more simple to understand the validation process this way.

## Validating keywords sorted by instance type

### Preliminary notes

If the type (as defined by JSON Schema) of the instance to validate is **not** one of the primitive types to which a particular keyword applies, then validation with regards to that keyword **succeeds**.

Some keywords also have no meaning in the absence of other keywords: in this case, both will be covered in the same section.

Each page describes:

* the valid values for a particular keyword, or set of keywords;
* how to determine if an instance is valid against that keyword, or set of keywords.

### Numeric instances (<tt>number</tt> and <tt>integer</tt>)

The following keywords apply to numeric instances:

* [<tt>divisibleBy</tt>](divisibleBy);
* [<tt>maximum</tt> and <tt>exclusiveMaximum</tt>](maximum and exclusiveMaximum);
* [<tt>minimum</tt> and <tt>exclusiveMinimum</tt>](minimum and exclusiveMinimum).

### String instances

The following keywords apply to string instances:

* [<tt>maxLength</tt>](maxLength);
* [<tt>minLength</tt>](minLength);
* [<tt>pattern</tt>](pattern).

### Array instances

The following keywords apply to array instances:

* [<tt>additionalItems</tt> and <tt>items</tt>](additionalItems and items);
* [<tt>maxItems</tt>](maxItems);
* [<tt>minItems</tt>](minItems);
* [<tt>uniqueItems</tt>](uniqueItems).

### Object instances

The following keywords apply to object instances:

* [<tt>additionalProperties</tt>](additionalProperties);
* [<tt>dependencies</tt>](dependencies);
* [<tt>patternProperties</tt>](patternProperties);
* [<tt>properties</tt> and <tt>required</tt>](properties and required).

### Any instance type

The following keywords do not apply to any instance type in particular:

* [<tt>disallow</tt>](disallow);
* [<tt>enum</tt>](enum);
* [<tt>extends</tt>](extends);
* [<tt>format</tt>](format);
* [<tt>type</tt>](type).

## Validation of array elements/object member values

This is an entire topic by itself, since the algorithm to determine these is not obvious.

It is easier for arrays, since an element will only have one schema to validate against. Not so with objects!

Read on below:

* <a href="https://github.com/json-schema/json-schema/wiki/Determining-what-schema-an-array-element-should-validate-against">how to determine which schema an array element should validate against</a>;
* <a href="https://github.com/json-schema/json-schema/wiki/Determining-what-schemas-an-object-member-value-should-validate-against">how to determine which schemas an object member value should validate against</a>.
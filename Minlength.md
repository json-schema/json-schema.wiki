## Description

A string instance is valid against <tt>minLength</tt> if and only if its length is greater than, or equal to, this keyword's value.

**NOTE:** see also [issue #9](https://github.com/json-schema/json-schema/issues/9)

## Valid values

The value of <tt>minLength</tt> MUST be an integer. This integer MUST be greater than, or equal, to <tt>0</tt>.

## Example

Given this schema:

```json
{
    "minLength": 16
}
```

the following instances are valid:

* <tt>"abcdefghijklmnop"</tt>;
* <tt>"that is long enough"</tt>;
* <tt>"Mémé a été poussée dans les orties"</tt>;

the following instances are invalid:

* <tt>"hello world"</tt>;
* <tt>"too short, mate"</tt>.

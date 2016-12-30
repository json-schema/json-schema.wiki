## This wiki is out of date.  Please see the new [json-schema-org/json-schema-spec](http://github.com/json-schema-org/json-schema-spec) repository.

----

**NOTE:** Since this list was proposed, `v5` has become a minimal cleanup of `v4`, so these features are primarily now targeted at `v6`.  These proposals may or may not all be accepted, and others may be added.

----

#### General features

* [`$data`](https://github.com/json-schema-org/json-schema-spec/issues/51) - allow schemas to use values from the data, specified using Relative JSON Pointers
* [Multilingual meta-data](https://github.com/json-schema-org/json-schema-spec/issues/53) - allow keywords such as `title` to provide a map from language codes to values (e.g. `{"title":{"en":"Example schema", "zh-tw": ...}}`)
* [Named enumerations](https://github.com/json-schema-org/json-schema-spec/issues/57) - allow annotations for enum values
* Document ["ban unknown properties"](ban-unknown-properties-mode-\(v5-proposal\)) mode - an optional (and *non-default*) extra check for undocumented properties
* Custom error messages with [`errors`](https://github.com/json-schema/json-schema/wiki/Custom-error-messages-(v5-proposal)) keyword.

#### Validation/structural features

* Allow alternative string values for `type` (reverting to v3 behaviour)
* [`switch`](switch-\(v5-proposal\)) - allow conditional schemas ("when X, then Y") in a sequence of fallbacks
* [`patternGroups` and `patternRequired`](patternGroups-and-patternRequired-\(v5-proposal\)) - like `patternProperties` but with min/max constraints and `required` with patterns.
* [`contains`](contains-\(v5-proposal\)) - array must contain at least one item matching this schema
* [`constant`](constant-\(v5-proposal\)) - constant values, tidier than single-value enum
* [`bounding`](bounding-\(v5-purposal\)) - prevent anyOf/oneOf from failing to the "No valid schemas" error. See [Concerns](https://github.com/json-schema/json-schema/wiki/bounding-(v5-purposal)#concerns)

#### Hyper-schema features

* [Extended templating syntax](https://github.com/json-schema-org/json-schema-spec/issues/52) - allow templating using data outside the immediate properties, and more
* [Templating for `rel` and maybe others](https://github.com/json-schema-org/json-schema-spec/issues/56) - allow extraction of more than just target URIs for links
* [`propertyLinks`](propertyLinks-\(v5-proposal\)) - allow description of parent-child *relationship*, not just child format (possibly including link relation?)
* [`baseUri`](https://github.com/json-schema-org/json-schema-spec/issues/46) - provide a base URI for resolving links in data, without implying anything else.
* [`linkSource`](linkSource-\(v5-proposal\)) - allow a link definition to specify a subject instance other than the data being described

#### Semantic: `format`-related (optional)

Any new keywords would be totally non-compulsory, in exactly the same way as `format`.

* [`formatMinimum`/`formatMaximum`](formatMinimum-\(v5-proposal\)) - allow format-specific min/max.
* Re-introduction of some [v3 `format` values]("format"-suggestions): `"date"`, `"time"`, `"utc-millisec"` and `"regex"`
* Additional values: `"json-pointer"`, `"relative-json-pointer"`, `"uri-template"`
* [`unordered`](unordered-\(v5-proposal\)) - declare that ordering of array items is irrelevant

#### Meta keywords related
* [`translations`](\translations-\(v5-proposal\)) - allow i18n for title and description
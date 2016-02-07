## Problem

the `enum` attribute for strings is really useful but has a severe limitation: **it does not support providing a human readable label for raw values**.

I tried workaround solutions but I prefer to stick to `enum` for its **simplicity** and for the fact that UI implementations (like [JSON Editor](https://github.com/jdorn/json-editor)) can very easily generate an HTML *select* with the allowed values.

## Solution proposed

Many popular frameworks like [Django](https://docs.djangoproject.com/en/1.8/ref/models/fields/#choices) (python), [Ruby on Rails](http://guides.rubyonrails.org/form_helpers.html#the-select-and-option-tags) (ruby) and [Symfony](http://symfony.com/doc/current/reference/forms/types/choice.html#choices) (php) support specifying a list of `choices`, which are usually either a list of tuples or a dictionary (associative array), in which one element is the raw value while the other is the corresponding human readable label.

An example of a subset of choices for timezones:

```javascript
[
    ["UTC", "Coordinated Universal Time"],
    ["GMT0", "Africa/Abidjan"],
    ["GMT0", "Africa/Accra"],
    ["EAT-3", "Africa/Addis Ababa"],
    ["WAT-1", "Africa/Bangui"]
]
```

## Backward compatibility

Adding a "choices" (or an equivalent) attribute can be **backward compatible** with the current draft (v4):
if both `enum` and `choices` would be present, `choices` would be used.
if only `enum` is present implementations can still support it for **backward compatibility**.

Full backward compatible example:


```javascript
{
  enum: ["UTC", "GMT0", "EAT-3"],
  choices: [
    ["UTC", "Coordinated Universal Time"],
    ["GMT0", "Africa/Abidjan"],
    ["EAT-3", "Africa/Addis Ababa"],
  ]
}
```
## Advantages

Using a list of tuples (opposed as a list of objects) has the advantage of being a very simple, portable, and concise.

It's easier to maintain, faster to type and easier to read. Additional attributes can be allowed from the third element onwards if needed.

Another advantage is that this pattern is very well known in many MVC frameworks and it will result familiar to a lot of developers.

## Downsides

The main downside is duplication of efforts when backward compatibility is needed: In an eventual transition from v4 to v5 both  `enum` and `choices` should be supported in implementations. Popular schemas that aim to maximum compatibility also should use both.

-------------------------------------

## Discussion

See [#211: [v5 proposal] choices (improvement to enum)](https://github.com/json-schema/json-schema/issues/211).
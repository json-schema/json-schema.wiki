### Description

This keyword would be meant to supersede both `contentEncoding` and `mediaType`.

Those two keywords are right now part of the hyper schema definition. The proposed keyword would _still_ be part of the hyper schema. The difference, however, would be that it MAY be used by implementations for validation purposes.

### Possible values

The value for this keyword MUST be an object. 

This object MUST have at least one member named `contentEncoding`. The value of `contentEncoding` MUST be a JSON string value, and this string value MUST be the description of a binary encoding format, as specified in `RFC 2045, Sec 6.1`.

This object MAY have a member named `mediaType`. If this member is present, its value MUST be a JSON string value, and this string value MUST be a valid MIME type as defined by **FIXME**.

This object MUST NOT have any other properties than the two properties defined above.

### Example

```json
{
    "media": {
        "contentEncoding": "base64",
        "mediaType": "image/png"
    }
}
```
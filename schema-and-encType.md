# The <tt>schema</tt> property

The <tt>schema</tt> property of the Link Description Object describes the format of any data that should be submitted as part of the request when following the link.

## Example

Say we have a Link Description Object:

    {
        "href": "http://example.com/search",
        "rel": "search",
        "method": "GET",
        "encType": "application/x-www-form-urlencoded",
        "schema": {
            "type": "object",
            "properties": {
                "searchText": {
                    "type": "string",
                    "required": true
                },
                "resultsPerPage": {
                    "enum": [10, 20, 30, 50, 100]
                }
            },
            "additionalProperties": false
        }
    }

This link represents a URI we can query to search for instances.  However, just making a GET request to <tt>http://example.com/search</tt> will not get us what we want, because the server will not know what we are looking for.

So, to use the link properly, we assemble some data that follows the schema described in the <tt>schema</tt> property: *(note that the <tt>resultsPerPage</tt> property is optional)*

    {
        "searchText": "bears"
    }

Now we are ready to use our link, but how do we communicate this data to the server?  The answer lies in the <tt>encType</tt> property of the link description object.
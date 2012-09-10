Hyper-links can be completely static - all information is pre-defined, and an agent just needs to fetch the resource using whatever method is appropriate for that URI scheme (for instance, in HTTP the default method is GET).

But some hyper-links can include data, submitted as part of the request.

* <tt>method</tt> - the method used to follow the hyperlink.  For HTTP (or HTTPS), this could be "GET" or "POST"
* <tt>encType</tt> - how to encode any data you are providing when you request the link, described as a MIME type
* <tt>schema</tt> - describes the format of any data that should be submitted as part of the request when following the link.

# Walkthrough 1: simple search

## Assembling data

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
                    "enum": [10, 20, 30, 50, 100],
                    "default": 20
                }
            },
            "additionalProperties": false
        }
    }

This link represents a URI for some kind of search service.  However, just making a GET request to <tt>http://example.com/search</tt> will not get us what we want, because the server will not know what we are looking for.

So, to use the link properly, we assemble some data that follows the schema described in the <tt>schema</tt> property: *(note that the <tt>resultsPerPage</tt> property is optional)*

    {
        "searchText": "foo bar",
        "resultsPerPage": 30
    }

Now we are ready to use our link, but how do we communicate this data to the server?  The answer lies in the <tt>encType</tt> property of the link description object.

## Encoding the data

The <tt>encType</tt> property determines the encoding scheme for our data.  In this case, it is <tt>application/x-www-form-urlencoded</tt> - this is the format used in query strings, such as <tt>?foo=bar&baz=qux</tt>.

So the encoding of our submission data using this scheme is <tt>searchText=foo%20bar&resultsPerPage=30</tt>.

## Making the request

Since our <tt>method</tt> is <tt>"GET"</tt>, the appropriate place for us to put this data is in the query string.  So to follow this link, using our custom-made data, we end up making a GET request to the URI: <tt>"http://example.com/search?searchText=foo%20bar&resultsPerPage=30"</tt>.

# Walkthrough 2: Creating an item with POST

## Assembling data

Say we have a Link Description Object:

    {
        "href": "http://example.com/items",
        "rel": "create",
        "method": "POST",
        "encType": "application/json",
        "schema": {
            "type": "object",
            "properties": {
                "title": {
                    "title": "Item title",
                    "type": "string"
                },
                "message": {
                    "title": "Message",
                    "description": "A plain-text message",
                    "type": "string"
                }
            },
            "additionalProperties": false
        }
    }

This link represents a URI allowing us to create a new item (which would then presumably be included in any subsequent GET request to `http://example.com/items`).

So, to use the link properly, we assemble some data that follows the schema described in the <tt>schema</tt> property:

    {
        "title": "Hello, world!",
        "message": "Test message"
    }

Now we are ready to use our link, but how do we communicate this data to the server?  The answer lies in the <tt>encType</tt> property of the link description object.

## Encoding the data

The <tt>encType</tt> property determines the encoding scheme for our data.  In this case, it is <tt>application/json</tt>, which is the media type for JSON documents.

So the encoding of our submission data using this scheme is exactly what we had above:

    {
        "title": "Hello, world!",
        "message": "Test message"
    }

## Making the request

Since our <tt>method</tt> is <tt>"POST"</tt>, the appropriate place for us to put this data is in the POST body of the request.  So to follow this link, we make an HTTP POST request to <tt>"http://example.com/items"</tt>.  The POST data submitted will be the raw JSON representation listed above, and the `Content-Type` header of our HTTP *request* will have the value of `application/json`, to reflect the format we have used to encode the data.

## A word of caution

The POST body is simply a string, and the data it represents can use any encoding.

However, a common encoding for POST request data is `application/x-www-form-urlencoded` (the same format used in HTTP query strings).  If the Link Description Object specifies an `encType` of `application/json`, **it is a mistake** to simply include the JSON string as a value in an HTML form.  If I submitted the JSON string representing my data as part of an HTML form, then `Content-Type` header of the request would have a value of `application/x-www-form-urlencoded`, and the body of the request would look something like this:

    data=%7B%0A%20%20%20%20%22title%22%3A%20%22Hello%2C%20world!%22%2C%0A%20%20%20%20%22message%22%3A%20%22Test%20message%22%0A%7D

This is not correct.
The <tt>href</tt> property of a Link Description Object is the only property that is templated.  It defines the URI that is the target of the link, and is filled out using values from the instance itself.

## Walk-through

Let's work through a simple example, to see how it works.

Say we have an object:

    {
        "postId": 101
    }

The schema describing the object looks like this:

    {
        "links": [
            {
                "href": "http://example.com/posts/{postId}/comments",
                "rel": "comments"
            }
        ]
    }

So inside the <tt>links</tt> property is a single Link Description Object.  The <tt>href</tt> property of that Link Description Object is <tt>"http://example.com/posts/{postId}/children"</tt>.  The <tt>rel</tt> property tells us that the link being described contains commentary on the post.

However, if we want to get the comments for the above instance, we should **not** fetch <tt>http://example.com/posts/{postId}/comments</tt>.  To find out the URI that we should fetch, we need to fill out this template with values from our instance.

### Filling out the template

Essentially, we just want to look for pairs of <tt>{</tt> and <tt>}</tt>.  The values in between these curly brackets are keys.  In this case, there only have one pair of brackets, and the text inside them is <tt>"postId"</tt>.  This means that to find the URI of the instance's commentary, we replace <tt>"{postId}"</tt> with the value of our instance's <tt>postId</tt> property.

## Defining links on scalar values

If the instance for which the links are being described is not an object, then this can be specified using the special sequence: <tt>{@}</tt>

For example, if our instance data was a simple string:

    "foo"

and our Link Description Object was as follows:

    {
        "href": "http://example.com/strings/{@}",
        "rel",
    }

then the value of our instance should be inserted into <tt>href</tt>, resulting in a URI of: <tt>"http://example.com/strings/foo"</tt>.

## Complications

In order to correctly find the pairs of curly brackets, the remainder of the URI must not contain <tt>{</tt> or <tt>}</tt>, and the value inside must not contain <tt>{</tt> or <tt>}</tt> either, or it will be ambiguous which brackets should be used.  The value inside the brackets must not be <tt>{@}</tt> either, or that will be interpreted as using the link value itself.

In order to correctly insert values into the template to create a URI, the values cannot be objects or arrays.  See "user input" for what agents might do about this.

## User input

If an instance does not have suitable values to insert into the template, then it *might*:
* prompt the user for input when they wish to follow the link
* simply ignore the link
* do something else entirely
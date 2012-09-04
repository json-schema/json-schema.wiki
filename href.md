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
JSON Schema is not just for validation.  It can also be used to enrich instances with extra information, including hyper-links.

## Links

The <tt>links</tt> keyword in a schema defines a set of links *for instances*.  The value of the <tt>links</tt> keyword MUST be an array, and each item in the array MUST be a [Link Description Object](link description object).

If an instance is described by a schema, then the Link Description Objects from that schema are used to define hyper-links for an item.  The hyper-links are not the same for all instances, because they depend on information from the instances themselves to calculate all their parameters.

More information about how the hyperlinks are calculated is on the [Link Description Object](link description object) page.

## Link templating

Link Description Objects don't explicitly describe links.  They actually describe link *templates*, so that the actual link for each instance is different.

Almost all the properties of the link are defined directly in the Link Description Object (for example the `method` or `schema` properties).  However, the target URI for the link is assembled individually for each instance.  For information on how this is done, see: [href](href).
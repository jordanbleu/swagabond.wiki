# Swagabond Wiki

## FAQs

> ## What can I do with this thing?

The sky is the limit!  You can write a template for pretty much anything.  Code, documentation, HTML, json, etc.  

> ## Why choose Swagabond over OpenAPIGenerator or similar tools? 

Flexibility and simplicity.  The barrier to entry here is much lower than any tool I've found (so far).

> ## What if my swagger file is in yaml format?

That should work just fine!

> ## Which swagger versions are supported? 

I am still working on testing a variety of versions to get a list going, stay tuned.

> ## Can I contribute to this repository?

Sure!  I don't have any 'contributing' guidelines yet, so just submit a PR.

> ## What CAN'T I do with Swagabond?

* Not every single property from OpenAPI is available yet, and some likely won't be available in the interest of simplicity 
* If your API uses some odd features like 'additionalProperties', or 'webhooks' that won't be available (for now)
* If you are using an OpenAPI version > ## 3.1, Swagabond won't work for you (Microsoft.OpenApi currently only supports 3.1 and older).
* If your API requires grouping by tags, this is not currently supported (we group by `path -### operation` only
* It's possible many other things will require hacks to get working, since I haven't tested all use cases 

> ## How does this tool differ from things like NSwag, Kiota, or OpenAPI Generator? 

A lot of those tools were written with the sole intention of generating client code.  Swagabond was written to generate whatever you want (client code, documentation, or otherwise).  It's fundamentally a lot simpler, and it puts a lot of responsibility in your hands as the template writer. 




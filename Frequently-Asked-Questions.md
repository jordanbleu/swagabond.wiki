# Swagabond Wiki

## FAQs

> ## What can I do with this thing?

The sky is the limit!  You can write a template for pretty much anything.  Code, documentation, HTML, json, etc.  

> ## Why choose Swagabond over OpenAPIGenerator or similar tools? 

Flexibility and simplicity.  The barrier to entry here is much lower than any tool I've found (so far).

> ## What if my swagger file is in yaml format?

That should work just fine!

> ## Which swagger versions are supported? 

Swagger 2.0 and 3.0+ all work great, with only minor differences between 2.0 and 3.0

I haven't tested 2.0 as thoroughly so use it with caution. 

> ## Can I contribute to this repository?

Sure!  I don't have any 'contributing' guidelines yet, so just submit a PR.

> ## What CAN'T I do with Swagabond?

* XML contracts ARE supported, but a lot of Swagabond properties expect json so things might be a little bit clunkier
* Not every single property from OpenAPI is available yet, and some likely won't be available in the interest of simplicity 
* If your API uses some odd features like 'additionalProperties', or 'webhooks' that won't be available (for now)
* If you are using an OpenAPI version > ## 3.1, Swagabond won't work for you (Microsoft.OpenApi currently only supports 3.1 and older).
* If your API requires grouping by tags, this is not currently supported (we group by `path -### operation` only
* It's possible many other things will require hacks to get working, since I haven't tested all use cases 
* [oneOf, anyOf / etc](https://swagger.io/docs/specification/v3_0/data-models/oneof-anyof-allof-not/) will probably never be implemented.  Swagabond assumes your REST Api was written using a strongly typed programming language, so accepting totally different schemas doesn't make sense for most use cases
* [Inheritance / Polymorphism](https://swagger.io/docs/specification/v3_0/data-models/inheritance-and-polymorphism/) likely won't be implemented since it complicates things quite a bit
* File inputs / outputs aren't currently supported (natively) and would need custom template logic to make work


> ## How does this tool differ from things like NSwag, Kiota, or OpenAPI Generator? 

A lot of those tools were written with the sole intention of generating client code.  Swagabond was written to generate whatever you want (client code, documentation, or otherwise).  It's fundamentally a lot simpler, and it puts a lot of responsibility in your hands as the template writer. 




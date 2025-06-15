# Swagabond Wiki

## Included Templates

There are a few starter templates included in the Swagabond Repository.  Note, these are very rudimentary, and were written to be starter templates or used for prototypes only.  They are fully functional but not tested very much.

### [CSharp Flurl Client](https://github.com/jordanbleu/swagabond/tree/main/templates/csharp-flurl)

This is a very basic Flurl based .net client, with dedicated model classes.  Error handling is extremely rudimentary (throws exceptions for any non 200 response), header parameter support is clunky, no IConfiguration support, etc.  

[Here's what the output looks like.](https://github.com/jordanbleu/swagabond/blob/main/utilities/Swagutils/SampleWebAppClient/SampleWebApiApi/SampleWebApiFlurlClient.cs)

### [Markdown](https://github.com/jordanbleu/swagabond/tree/main/templates/markdown)

This will generate markdown documentation for your entire API.  In reality though I mostly meant it as a testing ground for testing mostly every single property in the templates so actually navigating this might be a bit clunky. 

[See this one in action as well!](https://github.com/jordanbleu/swagabond/blob/main/utilities/Swagutils/SampleWebAppClient/docs/SampleWebApi.Readme.md) 

### [Postman](https://github.com/jordanbleu/swagabond/tree/main/templates/postman)

This will generate a Postman project for your API, which can be imported directly.  It will generate one request for each of your operations, with placeholder request bodies (in json format), as well as some basic documentation.
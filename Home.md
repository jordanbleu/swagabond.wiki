# Swagabond Wiki

## What is Swagabond?

Swagabond is a tool for generating code, documentation, or any sorta text from API Specs (currently, OpenAPI specifically).

Rather than opinionated http client generators out there like NSwag or Kiota, Swagabond is completely driven by templates, meaning
it can easily be used to generate code for any language.

To make this possible, rather than parsing the openapi spec directly as is, Swagabond re-organizes the structure into its own 
hierarchical object model (api -> paths -> operations -> etc).  This de-couples us from OpenAPI itself and makes template writing 
much simpler. 

What does the object model look like? [Take a look here!](https://github.com/jordanbleu/swagabond/blob/main/docs/ApiV1.md)

## What can I do with this?

You can pretty much generate anything you want.  Code for clients, documentation, post man projects, ascii text art...whatever your heart desires. 

> [!NOTE]  
> A lot of this wiki will sound very biased towards .NET / C#, however that's mostly because I am mostly a .NET programmer.  Swagabond is completely agnostic to langauage and could be used for Java, Node.js, Swift, Kotlin, anything.

## Writing Templates - The Basics

1. Write your template(s)
1. Write an instruction set (yaml file)
1. Pass the instruction set file into the CLI or [Build tool](https://www.nuget.org/packages/Swagabond.Cli)
1. Automate this in your CI/CD process (or don't, up to you!)

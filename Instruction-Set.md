# Swagabond Wiki

## Instruction Set

An instruction set is a .yaml file that tells Swagabond what templates to use, and what to do with the output.



## Full Example / Explanation

Here's a basic example:

```yaml
template_base_directory: .
output_base_directory: ../../template-output/markdown

for_api:
- use_template_file: api.scriban
  write_output_to: '{{Info.Title}}.Readme.md'

for_paths:
- use_template_file: path.scriban
  write_output_to: 'paths/{{Name}}.md'

for_operations:
- use_template_file: operation.scriban
  write_output_to: 'operations/{{Path.Name}}__{{Method}}.md'

metadata:
  Company: Jordan Bleu
  Dummy: Hello World
```

Here's an explanation of each line in the instruction set:

` template_base_directory: .`

This says "look in the same directory as the instruction set for my templates".

` output_base_directory: ../../template-output/markdown`

"Set the base directory for my output files to this directory" (up two levels from the instruction set base director then template-output/markdown).

` for_api:`

This is a list of templates that should be processed ONCE for the entire API.  Templates will be passed the whole API object as its root object, including all paths, operations, schemas, etc.

` - use_template_file: api.scriban`

Pass the entire api object through a template called `api.scriban` that exists in the same directory as the instruction set yaml file.
The default template processor will be scriban since we are not overriding it anywhere in this yaml file.  

` write_output_to: '{{Info.Title}}.Readme.md'`

This is a special property. The value here will be used to determine the output filename, and is passed through the template engine in the exact same way as your template file itself.  For this example, since we are still under the `for_api` instruction, the entire API object will be passed through this text as if it was its own template.  Therefore, the above would render out the API's title with `.Readme.md` at the end.

` for_paths:`

Now we are moving onto templates that should be processed once per api path.  The root object passed into these templates will be the ApiPath, rather than the whole API.  This allows you to output a separate file per API path.

` - use_template_file: path.scriban`

Same deal as before, this says to process the file called 'path.scriban' once per API path.

`   write_output_to: 'paths/{{Name}}.md'`

This is important. Because we can expect multiple files to be output by Swagabond (as most APIs have multiple paths / routes), we need to ensure that the filename will be unique.  

Similar to the value under for_api, this text will be processed as its own template as well, however it will be passed the ApiPath as the root object, same as the templates themselves. 

Swagabond will throw an error if multiple output files have the same filename (since it would overwrite each one) so it's up to you to come up with a filename template that makes each ApiPath have a unique filename.

The above will output the path's name (which is built from the path itself) so it should be unique per path.

` for_operations:`

Same deal as the above, but scoped to each Operation on your API.

` metadata:`

The metadata can contain any arbitrary information you'd like available to your templates.  This can provide a single source of truth for some sort of information such as company name, etc.

## Instructions / Properties In-Depth

### Root Properties 

#### template_base_directory

This will be the base directory (relative to the instruction set's directory) to find your template files.

**defaults to '.', aka the same directory as the instruction set.**

#### output_base_directory

Defines the base directory for all output files.  This text is not run through any template processor and should just contain static text.

**defaults to './output'.**

#### for_api

Contains a list of instructions for processing templates scoped to the entire API.

#### for_schema_definitions

Contains a list of instructions for processing templates scoped to each schema object.

#### for_operations

Contains a list of instructions for processing templates scoped to each operation.

#### for_paths

Contains a list of instructions for processing templates scoped to each path..

#### metadata

Contains any arbitrary metadata you'd like.  This can be bound within the templates.

### Instructions

Each instruction is listed under the `for_xxx` properties listed above.  

#### use_template_file

Which template file should be used.

#### write_output_to

This is also a template in itself that determines the output filename based on the template's scope (api, path, operation, schema, etc).

#### use_template_processor

Defaults to scriban, can be used to utilize alternate template engines.

#### include_before

This can be used to include the contents of another file (or multiple files) with your template contents.  Essentially, each of these files will be copied before your template content before being passed into the template engine. 

This can be useful for things like common headers, scriban functions, comments, etc without needing to copy / paste.

#### include_after

Same as the above, but the contents of these files will be included AFTER your template content.

Useful for things like common footers, etc.

## Running multiple templates for root scope

Here's an example of processing the same root object through multiple template files:

```yaml
for_api:
- use_template_file: csproj.scriban
  write_output_to: ./{{f_PascalCase Info.Title}}Api/{{f_PascalCase Info.Title}}Api.csproj

- use_template_file: client-interface.scriban
  write_output_to: ./{{f_PascalCase Info.Title}}Api/I{{f_PascalCase Info.Title}}FlurlClient.cs
  use_template_processor: Scriban
  include_before:
  - functions.scriban

- use_template_file: client-impl.scriban
  write_output_to: ./{{f_PascalCase Info.Title}}Api/{{f_PascalCase Info.Title}}FlurlClient.cs
  use_template_processor: Scriban
  include_before:
  - functions.scriban
```

This will take your API root object and send it through three different templates, creating three separate output files.
# Swagabond Wiki

## Swagabond CLI 

In case this doesn't get updated, check out the [code](https://github.com/jordanbleu/swagabond/blob/main/src/Swagabond.Cli/Args/Arguments.cs) to see the full arg list.

Command Line Arguments:

* `-s ./path/to/swagger.json`: Swagger file - A file path or URL to your swagger.json or swagger.yaml

* `-o ../../output/directory`: Output Directory - The base output directory for dumping your files.

* `-i ./path/to/instructionset.yaml`: Instructions file - Path to your instructions.yaml file

* `-e true`: Fail on API Spec errors - If true, if anything is wrong with your api spec, the process will halt. If false, Swagabond will do it's 
best to make it work (things will probably be weird in your output).

* `-w false`: Fail on API Spec Warnings - Same as above but for warnings only

* `-p 5`: Max DOP - How many files / templates can be processed simultaneously.  Set to a lower value on older hardware. Set to a higher value if you have a beefy monster PC

## v1.0.4+

* `-v true`: Verbose - if true, tons of detail will be output to the console 

* `-j true`: Dump Json - if true, an entire json output will be included in your output directory.  This will allow you to see exactly what data is available for your templates, (mostly) in the proper hierarchy.  

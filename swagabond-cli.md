# Swagabond Wiki

## Swagabond CLI 

In case this doesn't get updated, check out the [code](https://github.com/jordanbleu/swagabond/blob/main/src/Swagabond.Cli/Args/Arguments.cs) to see the full arg list.

Command Line Arguments:

* `-s`: Swagger file - A file path or URL to your swagger.json or swagger.yaml

* `-o`: Output Directory - The base output directory for dumping your files.

* `-i`: Instructions file - Path to your instructions.yaml file

* `-e`: Fail on API Spec errors - If true, if anything is wrong with your api spec, the process will halt. If false, Swagabond will do it's 
best to make it work (things will probably be weird in your output).

* `-w`: Fail on API Spec Warnings - Same as above but for warnings only

* `-p`: Max DOP - How many files / templates can be processed simultaneously.  Set to a lower value on older hardware. Set to a higher value if you have a beefy monster PC

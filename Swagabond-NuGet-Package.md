# Swagabond Wiki

## Swagabond NuGet Package

In addition to a command line utility, Swagabond is also built and published as a [NuGet Package](https://www.nuget.org/packages/Swagabond.Cli/). This can be used as a global tool or even integrated with your build process.

The package is built from the same codebase as the CommandLine tool, so the args are the same as the ones listed [here](https://github.com/jordanbleu/swagabond/wiki/swagabond-cli).

### Using as a global tool  

To install Swagabond as a global tool, simply run this in a terminal or command window:
```
dotnet tool install --global Swagabond.Cli
```

After that, you can run it on the fly from anywhere by typing:
```
swagabond -s "(path to swagger file" -o "(output dir)" -i "(path to instruction set)"
```

The swagabond global tool can be updated by entering the following command:
```
dotnet tool update Swagabond.Cli --global
```

### Integrating the dotnet tool with MSBuild

If you want to get fancy, you can add a build step in MSBuild to generate code (and more) with Swagabond.  These steps will create a new project that will contain auto-generated code built from your latest swagger spec.  The code will be regenerated each time that project is built.

1. Create a new class library project

2. Drop your C# Swagabond templates and instruction set somewhere within your codebase (or copy / paste the files from the example [here](https://github.com/jordanbleu/swagabond/tree/main/templates/csharp-flurl).  

3. If you don't have a dotnet tool manifest in your project yet, create one:
```
dotnet new tool-manifest
```

This will add a new config file that allows other developers to use the tool without having to manually install it. 

4. Add the Swagabond dotnet tool

> [!CAUTION]
> Make sure to leave off the `--global` from the previous example 

```
dotnet tool install Swagabond.Cli
```

5. Now that the tool is installed and included with our project, we can add the build step to invoke it.  Edit the csproj file for your client project you created, and add something like this under the <project> node:
```Xml
    <!-- Runs the openapi spec through a .net client template for Swagabond -->
   <Target Name="RunSwagabondBeforeBuild" BeforeTargets="Build">
        <Exec Command="dotnet tool run swagabond -s https://petstore3.swagger.io/api/v3/openapi.json -i $(ProjectDir)_Template/instructions-no-csproj.yaml -o $(ProjectDir)" />
    </Target>
```

The example above would grab swagger.json from the petstore app, but you'll want to replace that with a link to your swagger.json

The example's input parameter assumes you put the templates and instruction set in a folder called _Templates in the project itself (next to the .csproj).

The output parameter is set to just `$(ProjectDir)` which means it will drop your client code files directly into the root of the project (next to the .csproj). 

The way this example is configured, when you build your project, Swagabond will run and THEN the code will be compiled.  This is the recommended way to go about it.

6. If you are using the provided example template, you will need to add flurl as a dependency as well.  Simply add this in the csproj under the <project> node:
```
    <ItemGroup>
      <PackageReference Include="Flurl" Version="4.0.0" />
      <PackageReference Include="Flurl.Http" Version="4.0.2" />
    </ItemGroup>
```

7. Now, just run a normal build of your project.  You should see some new C# classes magically appear.  You will no longer need to hand write any client code, as this will always generate clients off the provided swagger file.


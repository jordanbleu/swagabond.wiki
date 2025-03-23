# Swagabond Wiki

## API Scoped Templates

When writing API Scoped templates you can expect only one single output each time, since you will naturally only have one API.

* `SpecVersion` - This will output a string indicating the version of OpenAPI that your spec is in. (OpenAPI_3_0 for example) 
* `Type` - Indicates the source api spec type.  Currently will always be "OpenAPI"
* `Info` - Contains basic information about your API.
   * `Info.Title` - The title of the API
   * `Info.Description` - a description / summary of your API
   * `Info.Version` - the API's version
   * `Info.ContactName` - the name of the person/company to contact for support
   * `Info.ContactUrl` - The URL of the person/company to contact for support
   * `Info.ContactEmail` - The Email of the person/company to contact for support
   * `Info.TermsOfServiceUrl` - Link to your API's ToS
   * `Info.LicenseUrl` - URL to your API's licence 
   * `Info.LicenseName` - Name of your API's license (MIT License, etc)
   * `Info.HasContactInfo` - true if any of the contact fields are non-empty 
   * `Info.HasLicenseInfo` - true if any of the license fields are non-empty
* `ExternalDocs` - contains external documentation for your api
   * `ExternalDocs.Description` - Description of the external documentation
   * `ExternalDocs.Url` - The URL of the external documentation
* `Paths` - List of API Paths (see section on Path Scoped Templates)
* `Schemas` - List of all API schemas on the API (see section on Schema Scoped Templates)
* `Metadata` - Any arbitrary metadata, comes directly from the InstructionSet (not the api spec).
* `Operations` - List of all operations under all paths on the API (see section on operation scoped templates)


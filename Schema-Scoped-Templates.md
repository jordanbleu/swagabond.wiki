# Swagabond Wiki

## Schema Scoped Templates

Schema scoped templates are processed once per schema object defined on your api spec.

A schema object can either define a simple type (string, int, float) or it can contain a reference to another schema object (think of it like a class reference). 

* `Name` - Think of this as either a property name, or the name of the schema itself (depending on context).
* `Example` - An example value, defined by OpenAPI
* `Type` - defines the basic data type of the schema, defined by open api
* `Format` - also comes from OpenAPI, provides more information on the intended structure of the data.
* `IsArray` - If true, this is an array of the type / format.  (in OpenAPI, for arrays, type and format would come from the 'items' property, but Swagabond simplifies this concept and makes Type / Format always represent the datatype).
* `IsEnum` - If true, this schema object is backed by an enum, a list of allowed values.
* `IsPrimitive` - true if the value is not an object reference 
* `EnumValues` - A list of possible values for the object
* `EnumNames` - A list of enum names for the object.  Swagabond attempts to pull the names from a variety of common swagger extensions used for enum names, such as "x-enumNames" or "x-enum-varnames" etc
* `EnumOptions` (list) - a grouping of each enum name and it's option
   * `Name` - The enum name
   * `Value` - the enum value
* `Properties` (list) - For an object type schema, this will contain the properties of the object.  Each property is also a Schema (I know that's kinda confusing) since a property can be of any type.
* `IsDeprecated` - used if a value should be treated as obsolete
* `ReferenceSchemaId` - If this is an object reference this will be the same name as the original schema.  This is useful to reference an existing 'class' name when generating code, for example.  
* `Description` - A description of the schema object
* `Api` - The api that this schema object exists within (see API scoped templates section).
* `Operation` - This is the relevant operation that this schema object is a part of.  NOTE - if you are writing a schema scoped template, this will not be populated, since schemas can be used across multiple operations

###Schema

The occasion may arise when you wish to validate that a JSON object is in the correct form (has the appropriate keys and the right types of values).  Enter JSON Schema.  Much like XML Schema with XML, JSON Schema defines a pattern for JSON data.  A JSON Schema validator can verify that a given JSON object meets the requirements as defined by the JSON Schema.  This validation can come in handy as a precursor step before deserializing.

More information about JSON Schema can be found at [json-schema.org](http://json-schema.org).

####Building JSON Schema

In Manatee.Json, JSON Schema are defined using the various classes which can be found in the `Manatee.Json.Schema` namespace.  The primary object you'll use is `ObjectSchema`.  This object contains the properties you'll need to define the JSON properties your schema will need to validate.  Let's take a look at this object in a bit more detail to understand all of the parts of a JSON Schema.

- `Id` - This is a string value which defines an id for this schema.  (It is planned to cache this ID upon creation so that this value can be used with a `JsonSchemaReference`.)  Valid strings are URIs, according to the JSON Schema Draft-04 document.
- `Schema` - This will usually be the same value as the `Id` property, but may be different.  It is used to identify a schema which governs the valid shape of this schema.  If left null, the default to be used is the JSON Schema Draft-04 document.
- `Title` - Provides a title for this schema.  This is informational only and does not affect validation.
- `Description` - Provides a description for this schema.  This is informational only and does not affect validation.
- `Definitions` - Defines a collection of type definitions that may be referenced throughout this schema.
- `Properties` - Defines a collection of keys which may appear in the object being validated as well as the schema to validate the value under that key.
- `AdditionalProperties` - Defines whether any keys not listed in the `Properties` property may appear as well as the schema to validate any such properties.  See *`AdditionalProperties` and `PatternProperties`* below for more information.
- `PatternProperties` - Defines criteria which any additional keys must adhere as well as the schema to  validate those properties.  See *`AdditionalProperties` and `PatternProperties`* below for more information.
- `Dependencies` - Defines any keys on which other keys depend.  For instance, the JSON Schema Draft-04 document defines that the `exclusiveMaximum` property requires that the `maximum` property be present in the object being validated.

> **Note:** You may have noticed there is no `RequiredProperties` property.  This is because this implementation has moved that concept into the `JsonSchemaPropertyDefinition` object.  Serialization of the schema accounts for this and translates accordingly.

#####Type Definitions

Type definitions are typically used to extend the basic definitions: array, boolean, integer, null, number, object, and string.  Each of these schema types have their own distinct properties.  For instance, the string schema type can have a minimum length requirement.  Type definitions provide a method for naming a string type with a minimum length so that it can be referenced anywhere within the JSON Schema document.

To reference a type definition from within the JSON Schema document, the relative path to the definition must be given using a slash-delimited property string with a pound sign specifying the root of the document.  Typically a reference will appear in the following form:

    #/definitions/[type name]

Ideally all type definitions will be contained in the root schema object's `Definitions` collection.  References to type definitions can even be made from other type definitions.

#####Properties

The most important part of any JSON Schema is the collection of properties it defines.  This is what allows the schema to validate that a JSON object contains the right kind of data.

Let's start with an example.  Suppose we have a schema which defines a single property:

    {"properties":{"myProperty":{}}}

which is declared in Manatee.Json by

    var schema = new ObjectSchema
        {
            Properties = new JsonSchemaPropertyDefinitionCollection
                {
                    new JsonSchemaPropertyDefinition("myProperty")
                }
        }

This schema is not very interesting (or useful) as it only defines that the property should exist (although it's not required), and it doesn't define a type for it.  Suppose we pass the following JSON objects through the validator:

    {}
    {"myProperty":false}
    {"myProperty":"some string"}
    {"otherProperty":35.4}

The schema will validate all of them as compliant because it has no type restrictions for the property.  Let's specify it as string.

    {"properties":{"myProperty":{"type":"string"}}}

which is declared in Manatee.Json by

    var schema = new ObjectSchema
        {
            Properties = new JsonSchemaPropertyDefinitionCollection
                {
                    new JsonSchemaPropertyDefinition("myProperty")
						{
                            Type = new StringSchema(),
                        }
                }
        }

Now, only the JSON object with a value of `"some string"` will pass validation; the others will fail.

There are other built-in schema types which correspond with the other basic types as well as a few JSON Schema keywords.  Here is the list:

- Basic types
    - `ArraySchema` - Indicates that the property value must be a JSON Array.  The schema may also define:
        - Limits on the number of items contained in the array,
        - The type(s) of values contained in the array,
        - Whether the items should be unique within the context of the array.
    - `BooleanSchema` - Indicates that the property value must be a JSON Boolean.
    - `IntegerSchema` - Indicates that the property value must be a JSON Number *and* must be an integer.  The schema may also define:
        - Upper and lower bounds of acceptable values,
        - Whether those bounds are inclusive or exclusive.
    - `NullSchema` - Indicates that the property value must be the JSON Null.
    - `NumberSchema` - Indicates that the property value must be a JSON Number.  The schema may also define:
        - Upper and lower bounds of acceptable values,
        - Whether those bounds are inclusive or exclusive.
    - `ObjectSchema` - Indicates that the property value must be a JSON Object.  The schema may also define the properties listed at the top of this section.
    - `StringSchema` - Indicates that the property value must be a JSON String.  The schema may also define:
        - Limits on the length of the string,
        - The format of the string, such as `regex` or `uri`,
        - A custom Regular Expression which the value must match.
- Other types
    - `AllOfSchema` - Indicates that the property value must conform to all of the schema types defined within.
    - `AnyOfSchema` - Indicates that the property value must conform to at least one of the schema types defined within.
    - `OneOfSchema` - Indicates that the property value must conform to exactly one of the schema types defined within.
    - `NotSchema` - Indicates that the property value must not conform to any of the schema types defined within.
    - `EnumSchema` - Indicates that the property value must be one of the explicit values contained within.  Valid values are strings.  `JsonSchemaTypeDefinition` has the static method `CreateEnumValue()` which can aid in creating values for `EnumSchema`

Again, these types can also be refined and saved under a new name in the type definitions collection and referenced elsewhere, though this is not required.  Let's take a look at how this is done.

#####`AdditionalProperties` and `PatternProperties`

According to the JSON Schema documentation, these two properties have a somewhat unique interaction.  In short, the rules governing the validation of these properties are as follows:

- `AdditionalProperties` may be true, false, or a valid schema.  This is implemented via two static fields on the `AdditionalProperties` type (`True` and `False`) and a general constructor which allows the injection of an `IJsonSchema` implementation.
- If `AdditionalProperties` is true, all additional key/value pairs in the object being validated are accepted.
- If `AdditionalProperties` is a valid schema, that schema is used to validate all key/value pairs not identified by the `Properties` property.
- If `AdditionalProperties` is false, `PatternProperties` is used.
- `PatternProperties` defines a set of regular expressions and corresponding schema for any property which matches it.  For instance, if `PatternProperties` contains an entry of `"[a-f]":"string"` then any key which is not defined in `Properties` and matches the regular expression `[a-f]` (contains any letter inclusively between 'a' and 'f'), then the value must be a string.

Given the above rules, it must be understood that `PatternProperties` will **not** be evaluated if `AdditionalProperties` is not false.  This will need to be set explicitly.

#####References

Suppose we want to impose a minimum string length of 10 on the `myProperty` value from the above schema.  We can define the schema in two ways:

By explicitly defining the type in the property definition

    {
        "properties":{
            "myProperty":{
                "type":"string",
                "minLength":10
            }
        }
    }

or by defining the type and creating a reference to it:

    {
        "definitions":{
            "stringWithMinLength10":{
                "type":"string",
                "minLength":10
            }
        },
        "properties":{
            "myProperty":{"$ref":"#/definitions/stringWithMinLength10"}
        }
    }

As you can see, the reference is defined by an object which has a single key/value pair.  The key is `"$ref"` and the value is the path to the definition relative to the root of the schema.  The value may also be a URI where the schema can be downloaded, such as [`http://json-schema.org/geo`](http://json-schema.org/geo).  Now that you understand how type definitions and references work, let's take a look at the above schema declared with Manatee.Json.

    var schema = new ObjectSchema
        {
            Definitions = new JsonSchemaTypeDefinitionCollection
                {
                    new JsonSchemaTypeDefinition("stringWithMinLenth10")
                        {
                            Definition = new StringSchema {MinLength = 10}
                        }
                },
            Properties = new JsonSchemaPropertyDefinitionCollection
                {
                    new JsonSchemaPropertyDefinition("myProperty")
                        {
                            Type = new JsonSchemaReference("#/definitions/stringWithMinLength10")
                        }
                }
        }

The declaration is very similar to the schema itself.  Defining a new type is typically done when that type is used for several properties.  In the above example, it is somewhat unnecessary.

As a final note on properties, let's take a look at how the latest version of JSON Schema (Draft-04) defines properties which are required by making the `myProperty` property required.  The schema itself would look like this:

    {
        "properties":{
            "myProperty":{
                "type":"string",
                "minLength":10
            }
        },
        "required":["myProperty"]
    }

The schema object has a property which declares which properties are required.  However, in Manatee.Json, it is the property itself which declares whether it is required:

    var schema = new ObjectSchema
        {
            Properties = new JsonSchemaPropertyDefinitionCollection
                {
                    new JsonSchemaPropertyDefinition("myProperty")
                        {
                            Type = new StringSchema {MinLength = 10},
                            IsRequired = true
                        }
                }
        }

That covers all of the basics for defining and building schema directly.  As expected, schema can also be downloaded and deserialized.  This will be covered in the *Schema Serialization* section below.

>**Note:** On occasion, an object may have a property which is of the same type.  In order to declare this kind of property, you should use the static property `Root` found on the `JsonSchemaReference` class.  This will instruct the reference to validate the property against the root schema.

####Validation

The purpose of JSON Schema is to validate that a JSON value meets certain criteria.  Let's take a look at how Manatee.Json schema objects provide this service.

Every schema object is required to implement the `IJsonSchema` interface.  This interface defines a single method:

    SchemaValidationResults Validate(JsonValue json, JsonValue root = null)

It is this method which we will use to validate incoming JSON values.  Let's begin with our aforementioned schema and JSON objects:
 
    {
        "properties":{
            "myProperty":{
                "type":"string",
                "minLength":10
            }
        },
        "required":["myProperty"]
    }

    {}
    {"myProperty":false}
    {"myProperty":"some string"}
    {"otherProperty":35.4}

To validate these, all we have to do is pass these into our schema's `Validate()` method.

    var schema = GetSchema(); // defines the schema we have listed above.
    var emptyJson = new JsonObject();
    var booleanJson = new JsonObject {{"myProperty", false}};
    var stringJson = new JsonObject {{"myProperty", "some string"}};
    var numberJson = new JsonObject {{"otherProperty", 35.4}};

    var emptyResults = schema.Validate(emptyJson);
    var booleanResults = schema.Validate(booleanJson);
    var stringResults = schema.Validate(stringJson);
    var numberResults = schema.Validate(numberJson);

> **Note:** You may have noticed that the second parameter is not used.  This parameter is used internally for validating subschema and resolving references and should not be used explicitly.

The various results objects are of type `SchemaValidationResults`, which has two properties:

- IsValid - Indicates if the tested JSON value is valid,
- Errors - A collection of errors found while validating.  Each error lists the property name (for ObjectSchema) that had an issue and a message which describes what the issue was.

>**Note:** All of the schema types report what was *incorrect*.  This means that the if the `NotSchema` fails validation, it will report those subschema which failed validation.  This may be counterintuitive at first since this particular schema object only passes validation when *all* of its subschema fail.

In the above example, the following would be reported:

- `emptyJson` and `numberJson` failed because `"myProperty"` was not found.
- `booleanJson` failed because `"myProperty"` is of the wrong type.
- `stringJson` passed validation.

####Schema Serialization

Of what use would JSON Schema objects be to a developer if they were not serializable to and from JSON?  Not a whole lot.  Therefore, Manatee.Json's schema objects are designed to be completely serializable to and from `JsonObject`s (and subsequently to and from strings).

Between serialization and deserialization, the former is arguably the simplest, although neither is a very strenuous task.  Serialization is as simple as calling the schema's `ToJson()` method.  This will yield a `JsonObject` (wrapped in a `JsonValue`), which represents the schema.

    var schema = GetSchema();
    var json = schema.ToJson(null);

This can also be done through a `JsonSerializer` instance.  The serializer will yield the same results.

> **Note:** The `null` passed into the `ToJson()` method indicates that a serializer instance is not required to serialize the schema classes.

For deserialization, you will need a `JsonSerializer` instance.  Simply pass the JSON data into the serializer's `Deserialize<T>()` method and use `IJsonSchema` as the type.

    var json = GetSchemaJson();
    var serializer = new JsonSerializer();
    var schema = serializer.Deserialize<IJsonSchema>(json);

Because deserialization is so simple, you may prefer to use this method to generate your schema.  Let's look at how to build our example from before using deserialization.

    var json = new JsonObject
		{
			{"properties", new JsonObject
				{
					{"myProperty", new JsonObject
						{
							{"type", "string"},
							{"minLength", 10}
						}
					}
				}
			}
			{"required", new JsonArray {"myProperty"}}
		};
    var serializer = new JsonSerializer();
    var schema = serializer.Deserialize<IJsonSchema>(json);

This is also useful when your schema is defined at a URI.  Simply download the content, parse it, and run it through the deserializer.

    var json = JsonValue.Parse(new WebClient().DownloadString("http://json-schema.org/geo"));
    var serializer = new JsonSerializer();
    var schema = serializer.Deserialize<IJsonSchema>(json);

####Schema Generation

The static class JsonSchemaFactory contains several methods which can aid in the generation of schema objects.

- `FromJson(JsonValue json)` - This method will take in any valid `JsonValue` representation of a schema and output an appropriate `IJsonSchema` implementation.  (This is actually used by the serializer and may be preferred depending upon your application's architecture.)
- `FromTypeBeta<T>()` and `FromTypeBeta(Type type)` - These two methods will use Reflection to determine the properties of a type and generate a schema.  As the name indicates, this functionality is still in beta and may produce undesired results.  Please use with care.

###Final Notes

Manatee.Json's schema implementation has been designed using the latest draft of JSON Schema: Draft-04.  This is a self-validating schema which serves as a basis for all other schema.  This means that any schema you create must pass validation by this base schema.  Furthermore, the Draft-04 schema has been created for you as a static property of the `JsonSchema` class.

Also available is an empty schema which can be used to declare that a property may be of any type.  However, this is the default when creating a new instance of `JsonSchemaPropertyDefinition`, so you will not likely need this property often.

[Home](/gregsdennis/manatee.json/wiki/Home/) | 
[Architecture](/gregsdennis/manatee.json/wiki/Architecture/) | 
[Usage](/gregsdennis/manatee.json/wiki/Usage) | 
[Serialization](/gregsdennis/manatee.json/wiki/Serialization/) |
Schema | 
[JSONPath](/gregsdennis/manatee.json/wiki/Path/) | 
[XML Conversion](/gregsdennis/manatee.json/wiki/XML/) | 
[Support](/gregsdennis/manatee.json/wiki/Support/)
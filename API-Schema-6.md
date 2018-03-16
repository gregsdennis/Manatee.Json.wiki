# JsonSchema06

Provides base functionality for the basic [IJsonSchema](API-Schema#ijsonschema) implementations.

**Assembly:** Manatee.Json.dll

**Namespace:** Manatee.Json.Schema

**Inheritance hierarchy:**

- Object
- JsonSchema06

## Fields

### static [JsonSchema06](API-Schema-6#jsonschema06) Empty

Defines an empty Schema. Useful for specifying that any schema is valid.

### static [JsonSchema06](API-Schema-6#jsonschema06) False

Defines a &quot;false&quot; boolean schema.

### static [JsonSchema06](API-Schema-6#jsonschema06) MetaSchema

Defines the Draft-06 Schema as presented at http://json-schema.org/draft-06/schema#

### static [JsonSchemaReference](API-Schema#jsonschemareference) Root

Defines the root reference schema for [JsonSchema04](API-Schema-4#jsonschema04).

### static [JsonSchema06](API-Schema-6#jsonschema06) True

Defines a &quot;true&quot; boolean schema.

## Methods

### bool Equals(IJsonSchema other)

Indicates whether the current object is equal to another object of the same type.

**Parameter:** other

An object to compare with this object.

**Returns:** true if the current object is equal to the *other* parameter; otherwise, false.

### bool Equals(Object obj)

Determines whether the specified System.Object is equal to the current System.Object.

**Parameter:** obj

The object to compare with the current object.

**Returns:** true if the specified System.Object is equal to the current System.Object; otherwise, false.

#### Filterpriority

2

### bool Equals(Object obj)

Determines whether the specified System.Object is equal to the current System.Object.

**Parameter:** obj

The object to compare with the current object.

**Returns:** true if the specified System.Object is equal to the current System.Object; otherwise, false.

#### Filterpriority

2

### void FromJson(JsonValue json, JsonSerializer serializer)

Builds an object from a [JsonValue](API-Json#jsonvalue).

**Parameter:** json

The [JsonValue](API-Json#jsonvalue) representation of the object.

**Parameter:** serializer

The [JsonSerializer](API-Serializer#jsonserializer) instance to use for additional
serialization of values.

### int GetHashCode()

Serves as a hash function for a particular type.

**Returns:** A hash code for the current System.Object.

#### Filterpriority

2

### [JsonValue](API-Json#jsonvalue) ToJson(JsonSerializer serializer)

Converts an object to a [JsonValue](API-Json#jsonvalue).

**Parameter:** serializer

The [JsonSerializer](API-Serializer#jsonserializer) instance to use for additional
serialization of values.

**Returns:** The [JsonValue](API-Json#jsonvalue) representation of the object.

### [SchemaValidationResults](API-Schema#schemavalidationresults) Validate(JsonValue json, JsonValue root)

Validates a [JsonValue](API-Json#jsonvalue) against the schema.

**Parameter:** json

A [JsonValue](API-Json#jsonvalue)

**Parameter:** root

The root schema serialized to a [JsonValue](API-Json#jsonvalue). Used internally for resolving references.

**Returns:** True if the [JsonValue](API-Json#jsonvalue) passes validation; otherwise false.


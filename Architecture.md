####ARCHITECTURE

The structure of JSON is quite simple.  You can read about the language on[json.org](http://json.org).

Each of the JSON constructs can be mapped to a .Net construct as follows:

<table>
<tr><th>JSON</th><th>↔</th><th>.Net</th></tr>
<tr><td>object</td><td>↔</td><td>Dictionary</td><tr>
<tr></td><td>array</td><td>↔</td><td>List</td><tr>
<tr></td><td>boolean</td><td>↔</td><td>Boolean</td><tr>
<tr></td><td>numeric</td><td>↔</td><td>Double</td><tr>
<tr></td><td>string</td><td>↔</td><td>String</td><tr>
</table>

This JSON structure is implemented in .Net through three classes: `JsonValue`, `JsonObject`, and `JsonArray`.

The `JsonValue` class is a container class for all of the JSON types.  In order for everything to remain strongly typed, the class exposes a property for each JSON type.  To implement the JSON null value, the static member `JsonValue.Null` was created.

The `JsonObject` class is implemented as `Dictionary<string, JsonValue>`.  As such it can be navigated and manipulated as any other dictionary instance would be.

Similarly to the `JsonObject` class, the `JsonArray` class is implemented as `List<JsonValue>`, which can be navigated and manipulated directly as a list instance.

>**NOTE** Because of `JsonObject`'s and `JsonArray`'s inheritance structure, they are fully LINQ-compatible!

Each of these three classes override the `ToString()` method to correctly output in a JSON format.

Implicit casts from `JsonObject`, `JsonArray`, `string`, `double`, and `bool` were created in `JsonValue` to simplify coding and readability.  Also, comparison operators were overridden for the `JsonValue` class.  You can read more on these casts and operators on the [Usage](/gregsdennis/manatee.json/wiki/Usage/) page.

[Home](/gregsdennis/manatee.json/wiki/Home/) | 
Architecture | 
[Usage](/gregsdennis/manatee.json/wiki/Usage/) | 
[Serialization](/gregsdennis/manatee.json/wiki/Serialization/) |
[Schema](/gregsdennis/manatee.json/wiki/Schema/) | 
[JSONPath](/gregsdennis/manatee.json/wiki/Path/) | 
[XML Conversion](/gregsdennis/manatee.json/wiki/XML/) | 
[Support](/gregsdennis/manatee.json/wiki/Support/)
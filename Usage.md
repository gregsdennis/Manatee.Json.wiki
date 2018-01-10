JSON constructs can be created directly through the use of the implicit cast operators:

    JsonValue jsonBool = false;
    JsonValue jsonNum = 42;
    JsonValue jsonString = "aString";
    JsonValue jsonObject = new JsonObject{{"aKey", 42}};
    JsonValue jsonArray = new JsonArray{4, true, "aValue"};

The above code creates five `JsonValue` instances.  To access these values, use these properties:

    jsonBool.Boolean
    jsonNum.Number
    jsonString.String
    jsonObject.Object
    jsonArray.Array

If a get accessor is used that does not correspond with the `JsonValue`’s type, an exception is thrown.  The default constructor for `JsonValue` creates a Null value.

These declarations can be combined in the same way as when declaring any other object.  For example, a moderately complex `JsonObject` can be built as follows:

    var json = new JsonObject
        {
            {"boolean", true},
            {"number", 42},
            {"string", "a string"},
            {"null", JsonValue.Null},
            {"array", new JsonArray {6.7, true, "a value"}},
            {"object", new JsonObject
				{
					{"aKey", 42},
					{"anotherKey", false}
				}
			}
        };

The object’s structure, and ultimately its output, is quite apparent directly from the code that created it.  Note also that we're not just building a string value to be parsed; we're actually building the object model, which will be checked at compile time, practically eliminating the occurrence of typographical errors.

Since `JsonObject` and `JsonArray` are implemented as strongly typed collections, all of the underlying operations (e.g. `Add()`, `AddRange()`, etc.) are accessible, including LINQ.  As such, the following statements are valid:

    json.Add("newItem", "a new string");
    var onlyStrings = json.Select(jkv => jkv.Value.Type == JsonValueType.String).ToJson();

Here, the `ToJson()` method is an extension method on the `IEnumerable<KeyValuePair<string, JsonValue>>` type returned by the LINQ `Select()` method.  It returns a `JsonObject`.  There is also a corresponding `ToJson()` method for the `IEnumerable<JsonValue>` which returns a `JsonArray`.

As you can see, creating these constructs is quite easy and very readable.  As is expected, calling `json.ToString()` yields:

    {"boolean":true,"number":42,"string":"a string","null":null,"array":[6.7,true,"a value"],"object",{"aKey":42,"anotherKey":false}}

Furthermore, feeding this output back into the `JsonObject` constructor yields the original structure (although using new instances).

## Getting JSON Output

There are two methods that create output:  `ToString()`, which simply outputs the most concise JSON (single line, no white spacing), and `GetIndentedString()`, which outputs a multiline, indented string.

## Handling Errors

While parsing JSON data (through either the `JsonObject` constructor or `JsonValue.Parse()`), errors may occur.  These errors will be reported by throwing a `JsonSyntaxException`.  This exception exposes a Path property which contains a path to the error in [JSONPath syntax](/gregsdennis/manatee.json/wiki/Path/).  The messaging has been designed to direct the user directly to the error.

Here are a few examples:

<table>
<tr><th>JSON</th><th>Error</th><th>Error Message</th></tr>
<tr><td><code>{"first":4,"int":no}</code></td><td><code>no</code> is not a predefined JSON value</td><td>Value not recognized: 'no} '. Path: '$.int'</td></tr>
<tr><td><code>["first",4,"int",no]</code></td><td><code>no</code> is not a predefined JSON value</td><td>Value not recognized: 'no] '. Path: '$[3]'</td></tr>
<tr><td><code>{"first":4,int:"no"}</code></td><td><code>int</code> should be a string value: <code>"int"</code></td><td>Expected key. Path: '$.first'</td></tr>
</table>

As shown, the error message will give information as to what went wrong and where the error occurred.  The location is given in [JSONPath](http://goessner.net/articles/JsonPath/) notation.  In the last example, the key could not be determined from the input, so it gave the last-recognized key.

`JsonValue.Parse()` will fail quickly at the first error.

## Equality Comparisons With Null

> **IMPORTANT** It was found that the below equality functionality was confusing instead of merely unintuitive.  Thus this behavior has been disabled as of v9.1.0.

> **IMPORTANT** As of v9.1.0, this functionality will be removed.  When passing null into JsonArray and JsonObject initializers, the null *is* converted to JsonValue.Null, but when setting a variable, the .Net notion is used.  This makes more sense when returning JsonValue from a method and in combination with the `?.` operator.

The equality operators (`==` and `!=`) have been overloaded and the `Equals()` method has been overridden to consider `JsonValue.Null` and `null` to be equal.  This was done to:

- Support the JSON construction described above.  Please see [issue #56](https://github.com/gregsdennis/Manatee.Json/issues/56) for my reasoning behind this.
- Unify .Net-null and JSON-null.  I feel this increases usability.

However, it may result in some unintuitive behavior during comparisons.  For instance:

    JsonValue.Null == null				            	// true

and

	string value = null;
	JsonValue json = value;
	var assignmentTest = json == null;		            // true
    var oddConsequence = json == JsonValue.Null         // true

If you really want to check for a .Net-null, you can still use the `object.ReferenceEquals(a,b)` method:

	var dotnetNullCheck = ReferenceEquals(json, null);	// false

> **NOTE** `object.Equals(a,b)` works as well, but I think `object.ReferenceEquals(a,b)` is more readable.
# How does Java use (read and write) JSON?

There is no built-in support for JavaScript Object Notation (JSON) in Java so we need to add a gradle dependency that includes a module that can communicate with JSON, e.g. json-simple or Jackson.

Java can create JSON representations of its objects using JSONArray and JSONObject. JSONArray has an add() method which adds objects of type JSONObject, and JSONObject has a put() method to populate fields.

For Java to read JSON, we need to parse the JSON file into a String using JSONParser. We can then start reading the JSON objects one by one based on their type.

# How are classes going to use this?

Create a class to map JSON to.

Create a dependency from existing classes to JSON and from JSON to existing classes. Make sure all names are the same e.g. methods or there will be bugs!

# How will tests use this? (Presumably you don't want to use the same JSON file for tests as you would in production)

Use map to convert json object to string and then serialize.
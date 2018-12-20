# How does Java use (read and write) JSON?

There is no built-in support for JavaScript Object Notation (JSON) in Java so we need to add a gradle dependency that includes a module that can communicate with JSON. Which module to use will depend on the size of the files. For lots of big files, Jaskson is most performant, for lots of small files, GSON is most performant, and for files of varying sizes JSON-simple is the best bet.

Java can create JSON representations of its objects using JSONArray and JSONObject. JSONArray has an add() method which adds objects of type JSONObject, and JSONObject has a put() method to populate fields. The difference between JSONArray/JavaList and JSONObject/JavaMap is that although they are both objects, array/list is an ordered sequence where components are identified by their place in the list. In contrast, object/map is an unordered collection of components that can be identified by their specified keys. For budjen we will use JSONArray.

```
|  JSON  |       Java       |
| ------ | ---------------- |
| string | java.lang.String |
| array  | java.util.List   |
| object | java.util.Map    |
```

# How are classes going to use this?

Create a PersistTransaction class with method. Method takes list of transactions as argument and converts to strings and writes to a file. Returns JSON representations of strings.

http://www.mkyong.com/java/jackson-2-convert-java-object-to-from-json/

# How will tests use this? (Presumably you don't want to use the same JSON file for tests as you would in production)

Write expected value in JSON and store in variable. Create new transaction and set values. Turn transaction into JSON. Get back string representation in JSON. Assert that values are same.
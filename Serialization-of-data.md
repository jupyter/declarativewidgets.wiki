Many of the features of DeclarativeWidgets involve moving data between the kernel and the browser. This transfer of data involved serializing objects in the kernel into JSON structures.

Some examples are:
* Return value from a function invocation
* Default values for function parameters
* Sending data through channels
* Getting the data from a DataFrame

#### Basic types

For the most part, may of the basic primitive types in the language of the kernel are supported, as well as basic collections types like Arrays, Sequences, and Maps. You can expect the following:

>TODO: show as table

* numerics -> Number
* booleans -> Booleans
* string -> Strings
* arrays and sequences -> []
* maps -> {}

#### Complex types

##### DataFrames
DataFrames from R, Pandas and Spark are serialized into the following structure:

```javascript
{
  columns: [], //array of column names
  data: [[]], //2 dimensional array with the data. The outer array holds each row.
  index: [] //index value for each row (partial support)  
}
```

#### Extend Serialization


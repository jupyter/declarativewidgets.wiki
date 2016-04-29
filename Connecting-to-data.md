Many of the packages for data analytics used in Notebooks contain a construct called DataFrame. Python has Pandas DataFrames, Spark has a DataFrame abstraction to big distributed data, R has DataFrames. DeclarativeWidgets provides a way to connect the data held by any of this DataFrames implementations to interactive visual elements in the Notebook.

The `urth-core-dataframe` element brings a representation of an actual DataFrame into the HTML template. It allows other elements in the template to visualize parts of the data held by the DataFrame. It supports a variety of DataFrames implementations and exposes a common interface to consume the data.

The following code shows an example of using `urth-core-dataframe` to visualize a Spark DataFrame.

> TODO: Code or Image of example here

#### Connecting the element to the DataFrame

The `urth-core-dataframe` elements connects to a DataFrame in the kernel by name using the `ref` property. 

#### Getting the content of the DataFrame

Once the element finds the DataFrame in the kernel, it get the data and makes it available through the `value` property. This property can be used in data bindings to render the data in variety of ways. The example above shows the data displayed as a set of cards, but the same data can be visualize using many of the `<urth-viz-*>` elements.

#### Format of the data

The `urth-core-dataframe` supports DataFrames created using R, Pandas in Python, Spark in Scala, Python and R. The data is serialized into a JSON structure and has the following format:

```javascript
{
  columns: [], //array of column names
  data: [[]], //2 dimensional array with the data. The outer array holds each row.
  index: [] //index value for each row (partial support)  
}
```

#### Updates to the data

It important to note that the `urth-core-dataframe` supports **READ-ONLY** access to the DataFrame. It does support automatic updates in the case that the content of the DataFrame changes due to code executing on the kernel. Use the `auto` property to turn on automatic updates. 

For more detail information about the `urth-core-dataframe` element, see the [api docs](http://jupyter-incubator.github.io/declarativewidgets/docs.html).
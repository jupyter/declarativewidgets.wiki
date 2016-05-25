To visualize static data or data from `urth-core-dataframe`, DeclarativeWidgets provide two visualization elements: `urth-viz-table` and `urth-viz-chart`.

To specify what kind of chart, an attribute maybe be specified, or the specific chart element could be used as well. For example, using `<urth-viz-chart type='bar'></urth-viz-chart>` is the same as using `<urth-viz-bar></urth-viz-bar>`. The chart types supported are:
* area
* bar
* line
* pie
* scatter

## Data Input
Both `urth-viz-table` and `urth-viz-chart` consume data in the same formats. They both have `datarows` and `columns` attributes to receive data.

### Static JSON Data
The following shows a simple way to create a bar chart with static JSON data. The same syntax can be applied for `urth-viz-table`.
```
%%html
<urth-viz-bar datarows='[["a",8,5],["b",2,6],["c",5,7]]' columns='["Index","Series 1","Series 2"]'></urth-viz-bar>
```
### From urth-core-dataframe
First, initialize a Pandas Dataframe:
```
aDataFrame1 = pd.DataFrame([
        [1, 10, 5],
        [2, 2, 6],
        [3, 5, 7]
    ], columns=["Index", "Series 1", "Series 2"]
)
```

Then, bind `aDataFrame1` to an `urth-core-dataframe` element, read [here](https://github.com/jupyter-incubator/declarativewidgets/wiki/Using-DataFrames) for more on how to use DataFrames. Now we can make use of this `urth-core-dataframe` to supply datarows and columns for a table visualization.

```
%%html
<template is="dom-bind">
    <urth-core-dataframe ref="aDataFrame1" value="{{df}}" auto></urth-core-dataframe>
    <urth-viz-table datarows="{{df.data}}" columns="{{df.columns}}"></urth-viz-table>
</template>
```
## Row Selection
Declarative Widgets allow for user interactivity with the table or chart by directly clicking on a row in table, a bar in bar chart, or a slice in pie chart, etc. and save the selection into a property `selection`.
By default, both table and chart allow single selection, to turn on multi selection, add attribute `multi-select`.
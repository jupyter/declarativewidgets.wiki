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
The following shows a simple way to create a bar chart with static JSON data. `urth-viz-table` could be used the same way.
```
%%html
<urth-viz-bar datarows='[["a",8,5],["b",2,6],["c",5,7]]' columns='["Index","Series 1","Series 2"]'></urth-viz-bar>
```
### From urth-core-dataframe

## Data Selection

Calling a function defined in the kernel is one of the core features of DeclarativeWidgets. For example, a function can be invoke as:

1. part of filling out and submitting an HTML form
2. loading data and making it available to the User Interface
3. for transforming and processing data between a two visual elements (i.e a table selection and a chart)
4. ...

The `urth-core-function` element is what enables tying a function to the rest of the HTML template. It exposes the arguments and result of invoking the function as binding variables that can be used by other visual elements in the template.

> TODO: Image of a simple use of a urth-core-function

It find the real function that it represents by name using the `ref` property. All parameter to the function are exposed as element properties with the name `arg-<param name>`'. For example in Python, a function like

```Python
def someFunction(a,b,c):
  return "something"
```

can be represented using the following

```html
%%HTML
<urth-core-function arg-a="..." arg-b="..." arg-c="..."></urth-core-function>
```

The result of the function call will be exposed on the `result` property.

For more detail information about the `urth-core-function` element, see the [api docs](http://jupyter-incubator.github.io/declarativewidgets/docs.html).

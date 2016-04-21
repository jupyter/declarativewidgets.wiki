In DeclarativeWidgets, building interactive areas in the Jupyter Notebook is a combination of 
* HTML markup
* [Polymer](https://www.polymer-project.org/1.0/) techniques for data binding
* DeclarativeWidgets elements to visualize and connect to data and functions
* 3rd party elements such as those in the [Polymer catalog](https://elements.polymer-project.org/)
* Code and data in the kernel (Python, Scala, or R)

#### HTML Markup
In DeclarativeWidgets, interactive areas of the Jupyter Notebook are authored primarily through HTML. In Python and Toree kernels, the HTML can easily be done by using the `%%HTML` magic in a code cell.

> TODO: Image of %%HTML example

In IRkernel, there is no magic syntax support, so the HTML is send as a string to the function `IRdisplay::display_html`.

> TODO: Image of IRdisplay::display_html.

#### Templates and data binding
DeclarativeWidgets is built using [Polymer](https://www.polymer-project.org/1.0/), so a typical HTML fragment combines a number of elements (native HTML or [Web Components](ç)) connected using data bindings within a `<template>` element.  

> TODO: Image of a simple template

The `<template>` element provides a context for the containing elements to share data using the `{{data}}` syntax. This syntactical sugar is known as a data binding and it's what powers the interactions between the user, the elements, and the code in the kernel. For more details about how to build `templates`, data binding and other Polymer utilities, refer to the Polymer [user guide](https://www.polymer-project.org/1.0/docs/devguide/feature-overview.html).

#### DeclarativeWidgets elements

DeclarativeWidgets provide a collection of elements and utilities that enable access to data and functions defined in the kernel. The combination of these elements with other native HTML or Polymer elements, create very powerful and rich interactive areas. More details on what can be done with some of the DeclarativeWidgets elements in the following topics.

#### 3rd party elements

One advantage of using Web Components and Polymer, is that the user can tap into the ecosystem of 3rd party elements and make those part of the Notebook. With the following snippet of HTML, the developer can download and install new components and then use them in the Notebook.

> TODO: Image of a link tag

In many of the example, we leverage the collection of elements in the [Polymer catalog](https://elements.polymer-project.org/).

#### Functions and data

The last piece is the code that runs in the kernel. Functions can be used to load data or handle events from the visual elements. The data from DataFrames created in Pandas, Spark and others can be shared to visualize in the Notebook.
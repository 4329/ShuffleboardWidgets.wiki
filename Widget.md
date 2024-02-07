## Class annotations
```Java
@Description(name = "Example Widget", dataTypes = {Number.class})
@ParametrizedController("ExampleWidget.fxml")
```
The name in description determines the name of a widget, and dataTypes determines which types the widget can use; even primitives should be included.

ParameterizedController connects the class to your fxml file using just the name by magic which we do not yet understand.
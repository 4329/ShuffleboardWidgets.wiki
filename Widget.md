## Class Annotations
```Java
@Description(name = "Example Widget", dataTypes = {Number.class})
@ParametrizedController("ExampleWidget.fxml")
```
The `name` parameter determines the name of a widget in Shuffleboard, and `dataTypes` determines which types the widget can use. Even primitives should be included.
> [!TIP]
> If using any numerical type, add the wrapper class `Number` instead of any single primitive in order to accept them all.

`ParameterizedController` connects the class to your fxml file using just the name by magic which we do not yet understand.

## Variable Declarations
```Java
  @FXML
  private Pane root;
```
To reference nodes in the fxml file, create a variable with the FXML annotation, and give make its name the same as that node’s `fx:id`.

## Initialize Method
```Java
  @FXML
  private void initialize() {
    dataProperty().addListener((__, prev, cur) -> {
      if (cur != null) {

      }
    });
  }
```
> [!NOTE]
> This method runs when Shuffleboard starts, before any widgets are placed.

The lambda function inside runs whenever something like `setDouble()` is used. To ensure that the proper type is given, add an if statement inside of everything else, and cast cur to the desired type.
```Java
if (cur instance of Type) {
  node.setTYPE((Type) cur)
}
```
if using `Number`, then cast to `Number`, and call `getTYPEValue()` from the resulting object for your desired primitive.
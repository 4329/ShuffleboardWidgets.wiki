# Upper Portion
## Class Annotations
```Java
@Description(name = "Example Widget", dataTypes = {Number.class})
@ParametrizedController("ExampleWidget.fxml")
```
The `name` parameter determines the name of a widget in Shuffleboard, and `dataTypes` determines which types the widget can use. Even primitives should be included. If using any numerical type, add the wrapper class `Number` instead of any single primitive in order to accept them all.

`ParameterizedController` connects the class to your fxml file using just the name by magic which we do not yet understand.

## Widget Type
```Java
public class ExampleWidget extends SimpleAnnotatedWidget<Double> {
```
SimpleAnnotatedWidget needs an input type in angle brackets, or `Object` if many different types are allowed.

&nbsp;

# Inside the Class
## Variable Declarations
```Java
  @FXML
  private Pane root;
```
To reference nodes in the fxml file, create a variable with the FXML annotation, and make its name the same as that node’s fx:id. 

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
The method itself runs when Shuffleboard starts, before any widgets are placed. The lambda function inside runs whenever something like `setDouble()` is used. To ensure that the proper type is given, add an if statement inside of everything else, and cast cur to the desired type.
```Java
if (cur instance of Type) {
  node.setTYPE((Type) cur)
}
```
if using `Number`, then cast to `Number`, and call `getTYPEValue()` from the resulting object for your desired primitive.

# Settings
```Java
@Override
  public List<Group> getSettings() {
    return ImmutableList.of(
      Group.of(“Header Name”,
        “Setting name1”, Property1, Type1.class,
        “Setting name2”, Property2, Type2.class
      );
  }
```
This method provides the settings which will be useable in the ‘properties’ window of a widget. Each section should have its own `Group.of()` within the list, with every individual setting being defined by a name, property, and type. Properties are a special kind of variable within fxml that can run specific code when set. Properties, therefore, are how the settings you create will actually affect a widget.

&nbsp;
# Full File
```Java
package com.example.simplewidget.widget;

import edu.wpi.first.shuffleboard.api.prefs.Group;
import edu.wpi.first.shuffleboard.api.prefs.Setting;
import edu.wpi.first.shuffleboard.api.widget.Description;
import edu.wpi.first.shuffleboard.api.widget.ParametrizedController;
import edu.wpi.first.shuffleboard.api.widget.SimpleAnnotatedWidget;

import com.google.common.collect.ImmutableList;

import java.util.List;

import javax.management.ValueExp;

import javafx.beans.property.BooleanPropertyBase;
import javafx.beans.property.Property;
import javafx.collections.FXCollections;
import javafx.collections.ObservableArrayBase;
import javafx.collections.ObservableList;
import javafx.fxml.FXML;
import javafx.scene.control.TextField;

import javafx.scene.layout.Pane;
import org.fxmisc.easybind.EasyBind;

@Description(name = "Example Widget", dataTypes = {Number.class, Boolean.class})
@ParametrizedController("ExampleWidget.fxml")
public class ExampleWidget extends SimpleAnnotatedWidget<Object> {

  @FXML
  private Pane root;

  @FXML
  private void initialize() {
    dataProperty().addListener((__, prev, cur) -> {
      if (cur != null) {

      }
    });
  }

  @Override
  public List<Group> getSettings() {
    return ImmutableList.of(

    );
  }

  @Override
  public Pane getView() {
    return root;
  }

}
```
# Upper Section
## Package and Imports
```Java
package com.example.simplewidget

import edu.wpi.first.shuffleboard.api.data.DataType;
import edu.wpi.first.shuffleboard.api.plugin.Description;
import edu.wpi.first.shuffleboard.api.plugin.Plugin;
import edu.wpi.first.shuffleboard.api.widget.ComponentType;
import edu.wpi.first.shuffleboard.api.widget.WidgetType;

import java.util.List;
import java.util.Map;
```
Intellisense doesn’t work in the widget zone, so you’ll have to type them in manually. These are the basic ones required.

## Description Annotation
```Java
@Description(
    group = "com.example",
    name = "ExampleWidget",
    version = "2019.1.1",
    summary="Widget which is an example"
)
```
This shouldn’t affect anything in the widget, just ensure that the name is unique from other plugins.


# Inside the Class

## Get Components
```Java
  @Override
  public List<ComponentType> getComponents() {
    return List.of(
        WidgetType.forAnnotatedWidget(ExampleWidget.class)
    );
  }
```
This is the most important part of the plugin. Replace `ExampleWidget` with your widget class’s name and it will appear in Shuffleboard’s widgets sidebar.

## Custom Types

```Java
  @Override
  public List<DataType> getDataTypes() {
    return List.of(
        ExampleType.Instance
    );
  }

  @Override
  public Map<DataType, ComponentType> getDefaultComponents() {
    return Map.of(
        ExampleType.Instance, WidgetType.forAnnotatedWidget(ExampleWidget.class)
    );
  }
```
These two methods complement the widget, allowing it to use custom types. The getDataTypes method is required for any custom types which you want the widget to use. getDefaultComponents is rather self-explanatory, and typically useless.

# Debugging
As has been mentioned before, fxml files don’t report errors in vscode. If Shuffleboard loads properly, yet the widget pane stops showing widgets right before yours, then it’s likely an fxml error. Enter the ~/Shuffleboard directory, which contains .txt files logging every error. Scroll down to the most recent log, and open it. Within that file you’ll find some error with the fxml loader. Scroll past that error, and you’ll see actually useful information.
<details>
<summary>Example</summary>
```
wip
```
</details>

# Full File
```Java
package com.example.simplewidget;

import edu.wpi.first.shuffleboard.api.data.DataType;
import edu.wpi.first.shuffleboard.api.plugin.Description;
import edu.wpi.first.shuffleboard.api.plugin.Plugin;
import edu.wpi.first.shuffleboard.api.widget.ComponentType;
import edu.wpi.first.shuffleboard.api.widget.WidgetType;

import com.example.simplewidget.widget.ExampleWidget
import com.example.simplewidget.data.type.ExampleType

import java.util.List;
import java.util.Map;

@Description(
    group = "com.example",
    name = "ExampleWidget",
    version = "2019.1.1",
    summary="Widget which is an example"
)
public final class ExamplePlugin extends Plugin {

  @Override
  public List<DataType> getDataTypes() {
    return List.of(
        ExampleType.Instance
    );
  }

  @Override
  public List<ComponentType> getComponents() {
    return List.of(
        WidgetType.forAnnotatedWidget(ExampleWidget.class)
    );
  }

  @Override
  public Map<DataType, ComponentType> getDefaultComponents() {
    return Map.of(
        ExampleType.Instance, WidgetType.forAnnotatedWidget(ExampleWidget.class)
    );
  }
}
```
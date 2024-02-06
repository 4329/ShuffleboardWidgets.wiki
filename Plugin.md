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

## Description Tag
```Java
@Description(
    group = "com.example",
    name = "ExampleWidget",
    version = "2019.1.1",
    summary="Widget which is an example"
)
```
This basically doesn’t matter, just ensure that the name is unique from other plugins.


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
These two methods complement the widget, allowing it to use types. The getDataTypes method is required for any inputs which you wish to give the widget such as `Double`, `String`, or a custom type. getDefaultComponents is rather self-explanatory, and typically useless.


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
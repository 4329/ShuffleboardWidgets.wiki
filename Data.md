# Main Body
## Variable Declarations
```Java
private final double example
```
The data class contains data, with type controlling how it’s used. Variables declared here store the data for a type, and should be final because a new instance of data will be created each time it’s changed.

## Constructors
```Java
public SometimesTextData(double example) {
    this.example = example;
}

public SometimesTextData(Map<String, Object> map) {
    this((double) map.getOrDefault("example", 0));
}
```
A data type should have two constructors. The first will be used generally, whenever a new data needs to be created. The second, however, must take a `Map<String, Object>`, so it can be used when connecting data to networktables. The specialized constructor will call the general constructor with this(), and cast `map.getOrDefault(“variableName”, defaultValue)` to the arguments of your general constructor.

## As Map
```Java
@Override
public Map<String, Object> asMap() {
    return Map.of("example", example);
}
```
This method should return a `map.of(“variableName”, variable)` to be used by networktables.

# Interfacing With Widget

## With Variable
```Java
public ExampleData withExample(double example) {
    return new ExampleData(example);
}
```
To use custom types effectively, each node of a widget will set a single variable. To make such easier, withVariable allows the setting of a single variable without having to call an entire constructor.

## Widget changes
```Java
@FXML
public void setExample() {
   setData(getData().withExample(exampleText.getText()));
}
```
This method has the @FXML annotation, allowing the fxml file to access it like so
```fxml
<TextField fx:id="exampleText" onAction="#setExample"/>
```
The onAction property can be set to a method from the Widget.java file via #methodName, so that any change to the node will also affect your custom type.

# Full File
```Java

package com.example.simplewidget.data;

import edu.wpi.first.shuffleboard.api.data.ComplexData;
import java.util.Map;
import java.util.Objects;

public class ExampleData extends ComplexData<ExampleData> {

    private final double example;

    public ExampleData(double example) {
        this.example = example;
    }

    public ExampleData(Map<String, Object> map) {
        this((double) map.getOrdefault(“example”, example));
    }

    @Override
    public Map<String, Object> asMap() {
        return Map.of(“example”, example);
    }

    public double getExample() {

        return example;
    }

    public ExampleData withExample(double example) {
        return new ExampleData(example);
    }

    public ExampleData withText(String text) {
        return new ExampleData(sometimes, text);
    }
```
```Java
public class ExampleWidget extends SimpleAnnotatedWidget<ExampleType> {
…
    @FXML
    private TextField exampleText;
…
    @FXML
    private void initialize() {
        dataProperty().addListener((__, prev, cur) -> {
            if (cur != null) {
                exampleText.setText((String)cur);
            }
        });
    }

    @FXML
    public void setExample() {
        setData(getData().withExample(exampleText.getText()));
    }
…
}
```
```fxml
<VBox fx:id=“root
…
<TextField fx:id="exampleText" onAction="#setExample"/>
…
```
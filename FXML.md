# Upper Section
```xml
<?import javafx.scene.control.Label?>
<?import javafx.scene.layout.Pane?>
<?import javafx.scene.layout.VBox?>
<?import javafx.geometry.Insets?>
<?import javafx.scene.control.TextField?>
```
> [!IMPORTANT]
> These imports don’t report errors, and must be added manually, so be very careful, especially in the difference between `javafx.scene.control` and `javafx.scene.layout`

# Main Pane
## Basic Pane
```xml
<Pane xmlns="http://javafx.com/javafx"
      xmlns:fx="http://javafx.com/fxml"
      fx:controller="com.example.simplewidget.widget.ExampleWidget"
      fx:id="root"
      minWidth="96" minHeight="96">
</Pane>
```
The xmlns and xmlns:fx properties should be the same in every base pane, along with the fx:id of root. fx:controller should contain the path to your Widget file using ‘.’ instead of ‘/‘. Lastly, 96 is the size of one square in shuffleboard, with multiples being as expected.
> [!NOTE]
> `javafx.scene.layout.Pane` may also be replaced with anything which extends it. Most widgets use `javafx.scene.layout.VBox`.


## Pane Children
Anything between `>` and `</Pane>` will be included in the widget. Also remember to set the fx:id for nodes which you plan to use in the Widget.java file. For example,
```xml
<Pane xmlns="http://javafx.com/javafx"
      xmlns:fx="http://javafx.com/fxml"
      fx:controller="com.example.simplewidget.widget.ExampleWidget"
      fx:id="root"
      minWidth="96" minHeight="96">
    <Label fx:id=“label”/>
</Pane>
```
> [!NOTE]
> Any valid Javafx node will also be valid for shuffleboard.


# Debugging
As has been mentioned before, fxml files don’t report errors in vscode. If Shuffleboard loads properly, yet the widget pane stops showing widgets right before yours, then it’s likely an fxml error. Enter the ~/Shuffleboard directory, which contains .txt files logging every error. Scroll down to the most recent log, and open it. Within that file you’ll find some error with the fxml loader. Scroll past that error, and you’ll see actually useful information.
<details>
<summary>Example</summary>
```Java
wip
```
</details>

# Full File
```xml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.scene.control.Label?>
<?import javafx.scene.layout.StackPane?>
<?import javafx.scene.layout.VBox?>
<?import javafx.geometry.Insets?>
<?import javafx.scene.control.TextField?>

<VBox xmlns="http://javafx.com/javafx"
      xmlns:fx="http://javafx.com/fxml"
      fx:controller="com.example.simplewidget.widget.ExampleWidget"
      fx:id="root"
      spacing="8"
      minWidth="96" minHeight="96">
</VBox>
```
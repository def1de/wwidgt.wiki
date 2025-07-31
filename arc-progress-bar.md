### Definition

Arc-progress-bar - displays a circular/arc progress bar with customizable appearance.

### Attributes

| Attribute | Description                                     |
| --------- | ----------------------------------------------- |
| label     | Text label displayed with the progress bar      |
| size      | Size of the arc in pixels                       |
| icon      | Icon to display (if any)                        |
| fg-color  | Foreground color (progress fill)                |
| bg-color  | Background color                                |
| update    | Update interval in milliseconds                 |
| class     | CSS class used for styling                      |
| action    | Script or command to execute for progress value |
| x-align   | Horizontal alignment offset                     |
| y-align   | Vertical alignment offset                       |

### Example

```xml
<arc-progress-bar
    label="CPU"
    size="150"
    icon="cpu"
    fg-color="#CC99FFFF"
    bg-color="#414149ff"
    update="1000"
    class="cpu_arc"
    action="/home/user/scripts/cpu_usage.sh"
    x-align="-3"
    y-align="0"/>
```

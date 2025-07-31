### Definition

Linear-progress-bar - displays a horizontal progress bar that can show dynamic values.

### Attributes

| Attribute | Description                                     |
| --------- | ----------------------------------------------- |
| action    | Script or command to execute for progress value |
| class     | CSS class used for styling                      |
| id        | Unique identifier used for styling              |
| update    | Update interval in milliseconds                 |

### Example

```xml
<linear-progress-bar action="/path/to/progress_script.sh" class="my_progress"/>
<linear-progress-bar action="/home/user/scripts/cpu_usage.sh" class="cpu_bar" update="2000"/>
```

### Definition

Button - an interactive clickable element that can execute actions.

### Attributes

| Attribute | Description                                   |
| --------- | --------------------------------------------- |
| label     | The text displayed on the button              |
| action    | Script or command to execute when clicked     |
| update    | Update interval in milliseconds for the label |
| class     | CSS class used for styling                    |
| id        | Unique identifier used for styling            |

### Dynamic Content

Button labels can contain dynamic content using template syntax:

-   `{% command %}` - Execute shell command and display output

### Example

```xml
<button label="Click me!" action="/path/to/script.sh"/>
<button label="Random: {% shuf -i 1-100 -n 1 %}!" update="1000" action="/home/user/script.sh"/>
```

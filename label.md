### Definition

Label - displays static or dynamic text content.

### Attributes

| Attribute | Description                        |
| --------- | ---------------------------------- |
| text      | The text content to display        |
| class     | CSS class used for styling         |
| id        | Unique identifier used for styling |

### Dynamic Content

Labels can contain dynamic content using template syntax:

-   `{% command %}` - Execute shell command and display output
-   Variables can be referenced in text

### Example

```xml
<label text="Hello, World!"/>
<label text="Current user: {% whoami %}"/>
<label text="Hello, {{name}}"/>
```

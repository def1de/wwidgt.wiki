### Definition

Clock - displays time and date information with customizable formatting.

### Attributes

| Attribute | Description                        |
| --------- | ---------------------------------- |
| class     | CSS class used for styling         |
| id        | Unique identifier used for styling |
| format    | Time/date format string            |

### Format Options

-   `hh:mm:ss` - Hours:minutes:seconds (24-hour format)
-   `--DAY--` - Day of the week
-   `DD-MM-YYYY` - Date in day-month-year format
-   Custom formats supported based on standard date formatting

### Example

```xml
<clock class="time_display" format="hh:mm:ss"/>
<clock class="day_display" format="--DAY--"/>
<clock class="date_display" format="DD-MM-YYYY"/>
```

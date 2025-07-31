# Variables System

## Definition

The variables system allows you to define, store, and dynamically control application variables that can be used throughout the layout and accessed at runtime.

## Container Element: `<variables>`

Container element for defining application variables.

### Attributes

| Attribute | Description            |
| --------- | ---------------------- |
| N/A       | No specific attributes |

### Child Elements

-   `var` - Individual variable definition

## Variable Definition: `<var>`

Defines a single variable that can be referenced throughout the application.

### Attributes

| Attribute | Description                                |
| --------- | ------------------------------------------ |
| name      | The variable name for reference            |
| data      | The initial value assigned to the variable |

## Usage in Layout

### Basic Declaration

```xml
<variables>
    <var name="username" data="John"/>
    <var name="theme" data="dark"/>
    <var name="counter" data="0"/>
</variables>
```

### Referencing Variables

Variables can be referenced in text content using `{{variable_name}}` syntax:

```xml
<label text="Hello, {{username}}!"/>
<label text="Current theme: {{theme}}"/>
<label text="Count: {{counter}}"/>
```

## Runtime Control

Variables can be controlled at runtime using the `wwidget` command-line interface:

### Getting Variable Values

```bash
wwidget variable <variable_name> get
```

**Examples:**

```bash
# Get the current value of 'username'
wwidget variable username get

# Get the current value of 'counter'
wwidget variable counter get
```

### Setting Variable Values

```bash
wwidget variable <variable_name> set "<new_value>"
```

**Examples:**

```bash
# Set username to a new value
wwidget variable username set "Alice"

# Update the counter
wwidget variable counter set "42"

# Change theme
wwidgt variable theme set "light"
```

## Important Notes

-   **Initialization Required**: Only variables that are previously declared in the `<variables>` section can be controlled at runtime
-   **Dynamic Updates**: When a variable is changed at runtime, all elements referencing that variable will update automatically
-   **Persistence**: Variable changes are runtime-only and will reset to initial values on application restart

## Complete Example

```xml
<app>
    <variables>
        <var name="user" data="Guest"/>
        <var name="status" data="offline"/>
        <var name="count" data="0"/>
    </variables>

    <window>
        <vbox>
            <label text="Welcome, {{user}}!"/>
            <label text="Status: {{status}}"/>
            <label text="Items: {{count}}"/>
        </vbox>
    </window>
</app>
```

**Runtime commands:**

```bash
# Update user name
wwidget variable user set "John Doe"

# Change status
wwidget variable status set "online"

# Increment counter
wwidget variable count set "5"
```

# Welcome to the **wwidgt** wiki!

This wiki will help you to set up and customize your wwidgt app as you wish.

## Getting Started

### Quick Setup

To get started with wwidgt, you'll need to set up your configuration files in the right location:

```bash
# Create the config directory
mkdir -p ~/.config/wwidgt

# Copy example files (adjust paths as needed)
cp examples/layout.xml ~/.config/wwidgt/
cp examples/style.css ~/.config/wwidgt/
cp examples/colors.css ~/.config/wwidgt/
cp -r examples/scripts ~/.config/wwidgt/
cp examples/pfp.png ~/.config/wwidgt/
```

### Configuration Structure

Your wwidgt configuration consists of several interconnected files:

```
~/.config/wwidgt/
├── layout.xml          # Main application structure
├── style.css           # Visual styling (GTK CSS)
├── colors.css          # Color scheme definitions
├── scripts/            # Shell scripts for actions
│   └── ...
└── assets/             # Images and other resources
    └── ...
```

This is the reccomended approach to keep the working tree clean, however the only requirement is only to have `layout.xml` and `style.css` at `~/.config/wwidgt/`

## How Elements Work Together

### 1. **Layout Structure (layout.xml)**

The `layout.xml` file defines your application structure:

```xml
<app>
    <variables>
        <!-- Define reusable variables -->
        <var name="username" data="Guest"/>
    </variables>

    <window>
        <!-- Your UI elements here -->
        <hbox class="main-container">
            <label text="Hello, {{username}}!"/>
        </hbox>
    </window>
</app>
```

### 2. **Visual Styling (CSS)**

CSS files control the appearance:

```css
/* style.css */
@import "colors.css";

.main-container {
    background-color: @base;
    padding: 20px;
    border-radius: 10px;
}
```

### 3. **Dynamic Content**

Elements can display dynamic content using:

-   **Commands**: `{% whoami %}` - Execute shell commands
-   **Variables**: `{{username}}` - Reference defined variables
-   **Scripts**: Button actions and progress bar updates

### 4. **Interactive Elements**

Buttons and progress bars can execute scripts:

```xml
<button label="Click me!" action="~/.config/wwidgt/scripts/my_action.sh"/>
<linear-progress-bar action="~/.config/wwidgt/scripts/get_progress.sh"/>
```

## Configuration Flow

1. **Define Variables** → Use throughout layout with `{{variable}}`
2. **Create Layout** → Structure your UI with containers and elements
3. **Apply Styling** → Use CSS classes and IDs for visual design
4. **Add Interactivity** → Connect scripts to buttons and dynamic elements
5. **Test & Iterate** → Run your app and refine the configuration

## Key Concepts

### Variables System

-   **Define**: `<var name="theme" data="dark"/>`
-   **Use**: `<label text="Current theme: {{theme}}"/>`
-   **Control**: `wwidget variable theme set "light"`

### Command Execution

-   **Static**: `<label text="User: {% whoami %}"/>`
-   **Dynamic**: `<label text="Time: {% date %}" update="1000"/>`
-   **Scripts**: `<button action="/path/to/script.sh"/>`

### Styling Hierarchy

1. **Global styles** apply to all elements of a type
2. **Class styles** (`.class-name`) apply to elements with that class
3. **ID styles** (`#element-id`) apply to specific elements
4. **Inline attributes** override CSS (like `fg-color`, `bg-color`)

## Example Walkthrough

Let's trace through a complete example:

```xml
<!-- layout.xml -->
<app>
    <variables>
        <var name="user" data="Guest"/>
    </variables>

    <window>
        <vbox class="main-panel">
            <label text="Welcome, {{user}}!" class="greeting"/>
            <button label="Current time: {% date '+%H:%M' %}"
                    update="1000"
                    action="~/.config/wwidgt/scripts/time_action.sh"/>
        </vbox>
    </window>
</app>
```

```css
/* style.css */
.main-panel {
    background-color: #1e1e2e;
    padding: 20px;
    border-radius: 12px;
}

.greeting {
    font-size: 24px;
    color: #cdd6f4;
    margin-bottom: 10px;
}

button {
    background-color: #89b4fa;
    color: white;
    padding: 10px 20px;
    border-radius: 6px;
}
```

```bash
#!/bin/bash
# scripts/time_action.sh
notify-send "Time clicked!" "Current time: $(date)"
```

**What happens:**

1. Variable `user` is initialized as "Guest"
2. Layout creates a vertical container with greeting and button
3. CSS styles the container with dark background and rounded corners
4. Button shows current time (updates every second)
5. Clicking button runs script that shows notification
6. You can change user at runtime: `wwidgt variable user set "Alice"`

## Next Steps

### Learn the Components

-   [**Layout Elements**](Layout.md) - All available UI elements
-   [**Variables System**](variables.md) - Dynamic data management
-   [**Commands Guide**](commands.md) - Template syntax and scripting
-   [**CSS Styling**](css-styling.md) - Visual design with GTK CSS
-   [**Debugging Guide**](debugging.md) - Troubleshooting and logs

### Explore Examples

Check the `examples/` folder for a complete working configuration that demonstrates:

-   Multi-column layout with hbox/vbox
-   Dynamic clock displays
-   Interactive buttons with scripts
-   Progress bars with live data
-   Custom color schemes
-   Professional styling

### Advanced Features

-   **Runtime Control**: Modify variables while app is running
-   **Script Integration**: Use variables in bash scripts
-   **Dynamic Updates**: Auto-refreshing content with `update` attribute
-   **Custom Styling**: Create your own themes and color schemes

Start with the examples, then gradually customize to build your perfect wwidgt setup!

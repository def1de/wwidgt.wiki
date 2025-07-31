# Layout System

## Overview

The layout system defines the structure and organization of your wwidgt application through the `layout.xml` file. This file determines what elements are displayed, their positioning, and how they interact with each other.

## Layout File Structure

The `layout.xml` file follows a hierarchical XML structure:

```xml
<app>
    <variables>
        <!-- Variable definitions -->
    </variables>

    <window>
        <!-- UI elements and containers -->
    </window>
</app>
```

## Root Elements

### Application Container

-   **[app](app)** - Root container for the entire application

### Variable System

-   **[variables](variables)** - Container for variable definitions
-   **[var](variables#variable-definition-var)** - Individual variable definition

### Main Window

-   **[window](window)** - Main application window container

## Layout Containers

These elements organize and position child elements:

-   **[hbox](hbox)** - Horizontal box layout (arranges children side by side)
-   **[vbox](vbox)** - Vertical box layout (arranges children top to bottom)

## UI Elements

### Text and Media

-   **[label](label)** - Text display with dynamic content support
-   **[image](image)** - Image display from file paths

### Interactive Elements

-   **[button](button)** - Clickable button with actions and dynamic labels

### Progress Indicators

-   **[linear-progress-bar](linear-progress-bar)** - Horizontal progress bar
-   **[arc-progress-bar](arc-progress-bar)** - Circular/arc progress bar

### System Integration

-   **[clock](clock)** - Time and date display with formatting
-   **[tray](tray)** - System tray integration

## Layout Principles

### Hierarchical Structure

Elements are nested within containers to create the desired layout:

```xml
<window>
    <hbox>                    <!-- Main horizontal container -->
        <vbox>                <!-- Left column -->
            <label text="Title"/>
            <button label="Action"/>
        </vbox>
        <vbox>                <!-- Right column -->
            <clock format="hh:mm"/>
            <tray/>
        </vbox>
    </hbox>
</window>
```

### Container Behavior

-   **hbox**: Children flow horizontally (left to right)
-   **vbox**: Children flow vertically (top to bottom)
-   Containers can be nested for complex layouts

### Styling Integration

Every element can be styled using CSS:

```xml
<button class="primary-btn" id="save-button" label="Save"/>
```

```css
.primary-btn {
    background-color: #89b4fa;
    border-radius: 6px;
    padding: 10px 20px;
}

#save-button {
    margin-top: 10px;
}
```

## Complete Example

```xml
<app>
    <variables>
        <var name="username" data="User"/>
        <var name="status" data="Active"/>
    </variables>

    <window>
        <hbox class="main-container">
            <!-- Left Panel -->
            <vbox class="sidebar" width="300">
                <image src="~/.config/wwidgt/avatar.png" size="100"/>
                <label text="Welcome, {{username}}!" class="greeting"/>
                <label text="Status: {{status}}" class="status"/>
                <button label="Update Profile" action="~/.config/wwidgt/scripts/update.sh"/>
            </vbox>

            <!-- Center Panel -->
            <vbox class="content">
                <label text="Current Time: {% date '+%H:%M:%S' %}" update="1000"/>
                <linear-progress-bar action="~/.config/wwidgt/scripts/cpu.sh" class="cpu-bar"/>
                <arc-progress-bar
                    label="Memory"
                    action="~/.config/wwidgt/scripts/memory.sh"
                    size="120"
                    fg-color="#a6e3a1"
                    bg-color="#313244"/>
            </vbox>

            <!-- Right Panel -->
            <vbox class="clock-panel" width="200">
                <clock class="time" format="hh:mm:ss"/>
                <clock class="date" format="DD-MM-YYYY"/>
                <clock class="day" format="--DAY--"/>
                <tray/>
            </vbox>
        </hbox>
    </window>
</app>
```

## Layout Tips

### 1. **Use Meaningful Classes**

Apply CSS classes for consistent styling:

```xml
<vbox class="panel">
<button class="action-button">
```

### 2. **Set Container Widths**

Control layout proportions with width attributes:

```xml
<vbox width="200">  <!-- Fixed width -->
<vbox>              <!-- Flexible width -->
```

### 3. **Nest Containers**

Create complex layouts by nesting containers:

```xml
<hbox>
    <vbox>        <!-- Left side -->
        <hbox>    <!-- Nested horizontal section -->
            <button/>
            <button/>
        </hbox>
    </vbox>
    <vbox>        <!-- Right side -->
</hbox>
```

### 4. **Group Related Elements**

Keep related UI elements together in containers:

```xml
<vbox class="user-info">
    <image src="avatar.png"/>
    <label text="{{username}}"/>
    <label text="{{status}}"/>
</vbox>
```

## Dynamic Content Integration

Layout elements can display dynamic content through:

-   **Variables**: `{{variable_name}}` - Reference defined variables
-   **Commands**: `{% command %}` - Execute shell commands
-   **Scripts**: Execute `.sh` files for actions and data

See the [[Commands Guide|commands]] for detailed information on dynamic content.

## Next Steps

-   Explore individual [[element documentation|Home#learn-the-components]] for detailed attributes
-   Learn about [[CSS styling|css-styling]] for visual design
-   Check the [[examples folder|Home#explore-examples]] for complete layouts
-   Use the [[debugging guide|debugging]] for troubleshooting

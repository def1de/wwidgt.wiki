# CSS Styling Guide

## Overview

wwidgt uses **GTK CSS** for styling, which provides powerful theming capabilities similar to web CSS but specifically designed for GTK applications. This guide covers how to style your wwidgt application elements.

## CSS File Structure

Your styling should be organized in CSS files that can be imported and referenced:

```css
/* Main style.css */
@import "colors.css";

/* Your styles here */
```

## GTK CSS Basics

### Selectors

GTK CSS uses similar selectors to web CSS:

```css
/* Element selectors */
window {
}
button {
}
label {
}

/* Class selectors */
.my-class {
}

/* ID selectors */
#my-id {
}

/* Universal selector */
* {
}
```

### Color Variables

Define color variables using `@define-color`:

```css
@define-color primary #89b4fa;
@define-color background #1e1e2e;
@define-color text #cdd6f4;
```

Reference them with `@`:

```css
label {
    color: @text;
    background-color: @background;
}
```

## Element-Specific Styling

### Window

```css
window {
    background-color: transparent; /* For overlay windows */
    background-color: @base; /* For solid backgrounds */
}
```

### Layout Containers (hbox, vbox)

```css
.wrapper {
    background-color: @crust;
    padding: 20px 10px;
    border-radius: 10px;
    margin: 5px;
}

/* Specific container styling */
.master_box {
    background-color: transparent;
    spacing: 10px; /* Space between children */
}
```

### Labels

```css
label {
    font-size: 20px;
    color: @text;
    font-family: "JetBrainsMono NF", monospace;
    font-weight: bold;
}

/* Specific label classes */
.clock_time {
    font-size: 3.5rem;
    color: @mauve;
    font-weight: 300;
}

.clock_day {
    font-size: 2rem;
    color: @sapphire;
    text-transform: uppercase;
}
```

### Buttons

```css
button {
    outline: none;
    box-shadow: none;
    background-color: @base;
    color: @text;
    border-radius: 5px;
    padding: 5px 10px;
    border: 1px solid @surface0;
    transition: all 200ms ease;
}

button:hover {
    background-color: @mantle;
    border-color: @surface1;
}

button:active {
    background-color: @surface0;
}

button:focus {
    outline: none;
    box-shadow: 0 0 0 2px @blue;
}
```

### Images

```css
image {
    padding: 10px;
    background-color: @crust;
    border-radius: 50%; /* Circular images */
    border: 2px solid @surface0;
}

.profile_image {
    border-radius: 10px; /* Rounded corners */
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
}
```

### Progress Bars

```css
/* Linear progress bars */
progressbar {
    background-color: @surface0;
    border-radius: 5px;
    min-height: 10px;
}

progressbar progress {
    background-color: @blue;
    border-radius: 5px;
}

.test_pb {
    background-color: @crust;
    border: 1px solid @surface1;
}

.test_pb progress {
    background: linear-gradient(90deg, @green, @blue);
}
```

### Arc Progress Bars

Arc progress bars are styled through attributes in the XML, but can have additional CSS:

```css
.arc {
    background-color: transparent;
    margin: 10px;
}
```

### Clock Elements

```css
.clock_time {
    font-size: 3.5rem;
    color: @mauve;
    font-weight: 300;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
}

.clock_day {
    font-size: 2rem;
    color: @sapphire;
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 2px;
}

.clock_date {
    font-size: 2.5rem;
    color: @sapphire;
    font-weight: 400;
}
```

### Tray

```css
tray {
    background-color: @mantle;
    border-radius: 5px;
    padding: 5px;
    border: 1px solid @surface0;
}
```

## Advanced Styling

### Gradients

```css
.gradient-bg {
    background: linear-gradient(45deg, @blue, @mauve);
}

.radial-gradient {
    background: radial-gradient(circle, @green, @teal);
}
```

### Shadows and Effects

```css
.elevated {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.glow {
    box-shadow: 0 0 20px @blue;
}

.text-glow {
    text-shadow: 0 0 10px @mauve;
}
```

### Animations and Transitions

```css
button {
    transition: all 300ms cubic-bezier(0.4, 0, 0.2, 1);
}

.fade-in {
    opacity: 0;
    animation: fadeIn 500ms ease-in forwards;
}

@keyframes fadeIn {
    to {
        opacity: 1;
    }
}
```

### Responsive Spacing

```css
.compact {
    padding: 5px;
    margin: 2px;
}

.spacious {
    padding: 20px;
    margin: 10px;
}

.no-spacing {
    padding: 0;
    margin: 0;
}
```

## Color Schemes

### Example: Catppuccin Mocha Theme

```css
/* colors.css */
@define-color base   #1e1e2e;
@define-color mantle #181825;
@define-color crust  #11111b;

@define-color text     #cdd6f4;
@define-color subtext0 #a6adc8;
@define-color subtext1 #bac2de;

@define-color blue      #89b4fa;
@define-color lavender  #b4befe;
@define-color sapphire  #74c7ec;
@define-color mauve     #cba6f7;
@define-color green     #a6e3a1;
@define-color red       #f38ba8;
```

### Example: Custom Theme

```css
/* custom-colors.css */
@define-color primary   #3b82f6;
@define-color secondary #8b5cf6;
@define-color accent    #06d6a0;
@define-color bg-dark   #1f2937;
@define-color bg-light  #374151;
@define-color text-primary   #f9fafb;
@define-color text-secondary #d1d5db;
```

## Complete Example

```css
/* style.css - Complete styling example */
@import "colors.css";

* {
    font-family: "Inter", sans-serif;
}

window {
    background-color: transparent;
}

.master_box {
    background-color: transparent;
    spacing: 15px;
}

.wrapper {
    background-color: @crust;
    padding: 20px;
    border-radius: 12px;
    border: 1px solid @surface0;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
}

button {
    background: linear-gradient(135deg, @blue, @sapphire);
    color: @crust;
    border: none;
    border-radius: 8px;
    padding: 12px 24px;
    font-weight: 600;
    transition: all 250ms ease;
    box-shadow: 0 4px 12px rgba(137, 180, 250, 0.3);
}

button:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(137, 180, 250, 0.4);
}

label {
    color: @text;
    font-size: 16px;
    line-height: 1.5;
}

.clock_time {
    font-size: 4rem;
    font-weight: 200;
    color: @mauve;
    text-shadow: 0 4px 8px rgba(203, 166, 247, 0.3);
}

progressbar {
    background-color: @surface0;
    border-radius: 50px;
    min-height: 8px;
    box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.2);
}

progressbar progress {
    background: linear-gradient(90deg, @green, @teal);
    border-radius: 50px;
    box-shadow: 0 2px 4px rgba(166, 227, 161, 0.3);
}
```

## Best Practices

### 1. Use Color Variables

Always define colors in a separate file and reference them with `@color-name`.

### 2. Consistent Spacing

Use consistent padding and margin values throughout your design.

### 3. Readable Typography

Choose appropriate font sizes and weights for different UI elements.

### 4. Subtle Effects

Use shadows and transitions sparingly for a polished look.

### 5. Test Different States

Style hover, active, and focus states for interactive elements.

### 6. Modular CSS

Split your CSS into logical files (colors, typography, components).

## Debugging Tips

### 1. GTK Inspector

Use GTK Inspector to debug styling issues:

```bash
GTK_DEBUG=interactive your-app
```

### 2. CSS Validation

Ensure your CSS syntax is valid - GTK CSS is more strict than web CSS.

### 3. Color Testing

Test your color scheme in different lighting conditions.

### 4. Element Hierarchy

Understand the GTK widget hierarchy to apply styles correctly.

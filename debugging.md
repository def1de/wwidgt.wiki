# Debugging Guide

## Overview

Debugging wwidgt applications involves checking logs, validating configuration files, and testing individual components. This guide covers the essential debugging techniques.

## Log Monitoring

### View Application Logs

Use the `wwidget log` command to monitor your application's runtime behavior:

```bash
# View current logs
wwidget log

# Follow logs in real-time (similar to tail -f)
wwidget log -f

# View logs with timestamps
wwidget log --timestamps
```

### Common Log Messages

**Startup Issues:**

-   Configuration file parsing errors
-   Missing script file permissions
-   Invalid CSS syntax warnings

**Runtime Issues:**

-   Script execution failures
-   Variable access errors
-   Command execution timeouts

**Example Log Output:**

```
[INFO] Loading layout from ~/.config/wwidgt/layout.xml
[INFO] Applying styles from ~/.config/wwidgt/style.css
[WARNING] Script not executable: /path/to/script.sh
[ERROR] Variable 'username' not found in layout
[INFO] Button action executed: test_button.sh
```

## Common Issues & Solutions

### 1. **Script Not Executing**

**Problem:** Button actions or progress bars not working

**Debug Steps:**

```bash
# Check if script exists and is executable
ls -l ~/.config/wwidgt/scripts/my_script.sh

# Make script executable if needed
chmod +x ~/.config/wwidgt/scripts/my_script.sh

# Test script manually
~/.config/wwidgt/scripts/my_script.sh
```

### 2. **Variable Not Found**

**Problem:** `{{variable}}` showing as literal text

**Debug Steps:**

```bash
# Check if variable is defined in layout.xml
grep "variable_name" ~/.config/wwidgt/layout.xml

# Test variable access
wwidget variable variable_name get
```

### 3. **CSS Not Applied**

**Problem:** Styling not showing up

**Debug Steps:**

```bash
# Validate CSS syntax
# Check for typos in class/id names
grep "class-name" ~/.config/wwidgt/layout.xml
grep ".class-name" ~/.config/wwidgt/style.css
```

### 4. **Commands Not Working**

**Problem:** `{% command %}` not executing

**Debug Steps:**

```bash
# Test command in terminal first
whoami
date '+%H:%M:%S'

# Check for command availability
which command_name
```

## Debugging Workflow

### 1. Check Logs First

```bash
wwidget log
```

Look for error messages or warnings that indicate the issue.

### 2. Validate Files

```bash
# Check configuration files exist
ls -la ~/.config/wwidgt/

# Verify XML syntax (basic check)
xmllint --noout ~/.config/wwidgt/layout.xml
```

### 3. Test Components Individually

**Test Scripts:**

```bash
# Run scripts manually
~/.config/wwidgt/scripts/script_name.sh
```

**Test Variables:**

```bash
# Check variable values
wwidget variable variable_name get

# Set test values
wwidget variable variable_name set "test_value"
```

**Test Commands:**

```bash
# Run commands in terminal
whoami
date
sensors
```

### 4. Incremental Testing

Start with a minimal configuration and gradually add complexity:

```xml
<!-- Minimal test layout -->
<app>
    <window>
        <vbox>
            <label text="Test label"/>
        </vbox>
    </window>
</app>
```

Add one element at a time until you identify the problematic component.

## Development Tips

### 1. **Use Meaningful Names**

```xml
<!-- Good -->
<button class="action-button" id="save-button"/>

<!-- Hard to debug -->
<button class="btn1" id="b1"/>
```

### 2. **Test Scripts Separately**

Always test your scripts in a terminal before using them in the layout:

```bash
# Test and debug the script first
bash -x ~/.config/wwidgt/scripts/my_script.sh
```

### 3. **Validate Paths**

Use absolute paths to avoid path-related issues:

```xml
<!-- Reliable -->
<button action="/home/user/.config/wwidgt/scripts/action.sh"/>

<!-- May cause issues -->
<button action="./scripts/action.sh"/>
```

### 4. **Check Permissions**

Ensure scripts are executable and paths are accessible:

```bash
# Check script permissions
ls -l ~/.config/wwidgt/scripts/

# Fix permissions if needed
chmod +x ~/.config/wwidgt/scripts/*.sh
```

## Quick Troubleshooting Checklist

-   [ ] Run `wwidget log` to check for errors
-   [ ] Verify all script files are executable (`chmod +x`)
-   [ ] Test commands manually in terminal
-   [ ] Check variable names match exactly (case-sensitive)
-   [ ] Validate CSS class/id names match layout
-   [ ] Ensure all file paths are absolute
-   [ ] Test with minimal configuration first
-   [ ] Check file permissions and ownership

## Advanced Debugging

### GTK Inspector

For CSS debugging, use GTK Inspector:

```bash
GTK_DEBUG=interactive wwidget
```

This opens a visual inspector to examine the widget tree and applied styles.

### Verbose Output

Run wwidget with verbose logging:

```bash
WWIDGT_DEBUG=1 wwidget
```

### Configuration Validation

Create a simple validation script:

```bash
#!/bin/bash
# validate_config.sh

echo "Checking configuration..."

# Check required files
[ -f ~/.config/wwidgt/layout.xml ] || echo "ERROR: layout.xml missing"
[ -f ~/.config/wwidgt/style.css ] || echo "ERROR: style.css missing"

# Check script permissions
find ~/.config/wwidgt/scripts -name "*.sh" ! -executable -exec echo "WARN: {} not executable" \;

echo "Validation complete."
```

Most wwidgt issues are configuration-related and can be quickly resolved by checking logs and validating file paths and permissions.

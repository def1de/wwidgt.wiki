# Commands Guide

## Overview

The wwidgt framework supports dynamic content and interactive functionality through commands and shell scripts. This guide explains how to use commands, the template syntax, and which attributes support script execution.

## Template Syntax: `{% %}`

The `{% %}` syntax is used to execute shell commands and display their output dynamically within text content.

### Basic Usage

```xml
<label text="Current user: {% whoami %}"/>
<label text="Current directory: {% pwd %}"/>
<label text="Random number: {% shuf -i 1-100 -n 1 %}"/>
```

### How it Works

-   Commands within `{% %}` are executed by the shell
-   The output replaces the command text in the display
-   Commands are re-executed based on update intervals (if specified)
-   Standard shell commands and pipes are supported

### Examples

```xml
<!-- Display current time -->
<label text="Time: {% date '+%H:%M:%S' %}"/>

<!-- Show system uptime -->
<label text="Uptime: {% uptime -p %}"/>

<!-- Display memory usage -->
<label text="Memory: {% free -h | grep Mem | awk '{print $3"/"$2}' %}"/>

<!-- Show CPU temperature -->
<label text="CPU Temp: {% sensors | grep 'Core 0' | awk '{print $3}' %}"/>
```

## Variable References: `{{ }}`

Variables defined in the `<variables>` section can be referenced using `{{variable_name}}` syntax.

### Basic Usage

```xml
<variables>
    <var name="username" data="John"/>
    <var name="status" data="active"/>
</variables>

<!-- Reference variables in text -->
<label text="Welcome, {{username}}!"/>
<label text="Status: {{status}}"/>
```

### Runtime Control

Variables can be controlled at runtime from command line or scripts:

```bash
# Get variable value
wwidget variable username get

# Set variable value
wwidget variable username set "Alice"

# Use in scripts
NEW_USER=$(wwidget variable username get)
echo "Current user: $NEW_USER"
```

### Combined Usage

Variables and commands can be used together:

```xml
<label text="{{username}} logged in at {% date '+%H:%M' %}"/>
<button label="Hello {{username}}!" action="/scripts/greet_user.sh"/>
```

## Script Execution Attributes

Several attributes support executing shell scripts (`.sh` files) or commands:

### `action` Attribute

Used by interactive and dynamic elements to execute scripts.

**Supported Elements:**

-   `button` - Executes script when clicked
-   `linear-progress-bar` - Executes script to get progress value
-   `arc-progress-bar` - Executes script to get progress value

**Examples:**

```xml
<!-- Button that runs a script when clicked -->
<button label="Backup Files" action="/home/user/scripts/backup.sh"/>

<!-- Progress bar that shows CPU usage -->
<linear-progress-bar action="/home/user/scripts/cpu_usage.sh" class="cpu_bar"/>

<!-- Arc progress bar showing disk usage -->
<arc-progress-bar
    label="Disk Usage"
    action="/home/user/scripts/disk_usage.sh"
    size="120"/>
```

### `update` Attribute

Controls how frequently commands or scripts are re-executed (in milliseconds).

**Supported Elements:**

-   `button` - Updates button label with dynamic content
-   `linear-progress-bar` - Updates progress value
-   `arc-progress-bar` - Updates progress value
-   Any element with `{% %}` commands in text attributes

**Examples:**

```xml
<!-- Update every second (1000ms) -->
<button label="Time: {% date '+%H:%M:%S' %}" update="1000"/>

<!-- Update every 5 seconds -->
<arc-progress-bar action="/scripts/memory.sh" update="5000"/>

<!-- Update every 30 seconds -->
<label text="Load: {% uptime | awk '{print $NF}' %}" update="30000"/>
```

## Script Requirements

### Return Values for Progress Bars

Scripts used with progress bars should return a number between 0 and 100:

```bash
#!/bin/bash
# cpu_usage.sh - Returns CPU usage percentage
top -bn1 | grep "Cpu(s)" | awk '{print int($2)}' | sed 's/%us,//'
```

```bash
#!/bin/bash
# disk_usage.sh - Returns disk usage percentage
df / | tail -1 | awk '{print int($5)}' | sed 's/%//'
```

### Button Action Scripts

Scripts used with button actions can perform any operation:

```bash
#!/bin/bash
# backup.sh - Backup script
rsync -av /home/user/Documents/ /backup/documents/
notify-send "Backup Complete" "Documents backed up successfully"
```

### Script Permissions

Make sure your scripts are executable:

```bash
chmod +x /path/to/your/script.sh
```

### Using Variables in Scripts

Scripts can interact with wwidgt variables using the `wwidget` command-line interface:

#### Reading Variables

```bash
#!/bin/bash
# Get variable value in a script
USERNAME=$(wwidget variable username get)
COUNTER=$(wwidget variable counter get)

echo "Hello, $USERNAME! Count is: $COUNTER"
```

#### Setting Variables

```bash
#!/bin/bash
# Update variables from a script
NEW_COUNT=$(($(wwidget variable counter get) + 1))
wwidget variable counter set "$NEW_COUNT"

# Set status based on condition
if ping -c 1 google.com > /dev/null 2>&1; then
    wwidget variable status set "online"
else
    wwidget variable status set "offline"
fi
```

#### Complete Script Example

```bash
#!/bin/bash
# interactive_counter.sh - Button action that increments a counter
CURRENT=$(wwidget variable counter get)
NEW_VALUE=$((CURRENT + 1))
wwidget variable counter set "$NEW_VALUE"

# Also show notification
notify-send "Counter Updated" "New value: $NEW_VALUE"
```

**Important Notes:**

-   Only variables declared in the layout's `<variables>` section can be accessed
-   Variable changes update the UI automatically
-   Variables reset to initial values on application restart

## Best Practices

### 1. Use Absolute Paths

Always use absolute paths for script files:

```xml
<!-- Good -->
<button action="/home/user/.config/wwidgt/scripts/backup.sh"/>

<!-- Avoid relative paths -->
<button action="./scripts/backup.sh"/>
```

### 2. Handle Errors Gracefully

Scripts should handle errors and provide meaningful output:

```bash
#!/bin/bash
if command -v sensors > /dev/null; then
    sensors | grep 'Core 0' | awk '{print $3}' || echo "N/A"
else
    echo "N/A"
fi
```

### 3. Optimize Update Intervals

-   Use reasonable update intervals to avoid excessive CPU usage
-   For static information: 30000ms (30 seconds) or more
-   For dynamic information: 1000ms-5000ms
-   For real-time data: 500ms-1000ms

### 4. Test Commands Separately

Test your commands in a terminal before using them in the layout:

```bash
# Test the command first
$ sensors | grep 'Core 0' | awk '{print $3}'

# Then use in layout
<label text="CPU: {% sensors | grep 'Core 0' | awk '{print $3}' %}" update="2000"/>
```

## Common Use Cases

### System Monitoring

```xml
<!-- CPU usage -->
<arc-progress-bar
    label="CPU"
    action="/scripts/cpu_usage.sh"
    update="2000"/>

<!-- Memory usage -->
<linear-progress-bar
    action="/scripts/memory_usage.sh"
    update="5000"/>

<!-- Network status -->
<label text="Network: {% ping -c 1 google.com > /dev/null && echo 'Connected' || echo 'Disconnected' %}" update="10000"/>
```

### Interactive Controls

```xml
<!-- Volume control -->
<button label="Volume Up" action="/scripts/volume_up.sh"/>
<button label="Volume Down" action="/scripts/volume_down.sh"/>

<!-- Screenshot -->
<button label="Screenshot" action="/scripts/screenshot.sh"/>

<!-- Lock screen -->
<button label="Lock" action="/scripts/lock_screen.sh"/>
```

### Information Display

```xml
<!-- Weather -->
<label text="Weather: {% curl -s 'wttr.in/YourCity?format=3' %}" update="1800000"/>

<!-- Git status -->
<label text="Git: {% cd /path/to/repo && git status --porcelain | wc -l %} changes" update="60000"/>

<!-- Battery level -->
<label text="Battery: {% cat /sys/class/power_supply/BAT0/capacity %}%" update="30000"/>
```

### Variable-Based Interactions

```xml
<variables>
    <var name="counter" data="0"/>
    <var name="username" data="Guest"/>
    <var name="theme" data="dark"/>
    <var name="status" data="offline"/>
</variables>

<!-- Display variables -->
<label text="Welcome, {{username}}!"/>
<label text="Count: {{counter}} | Status: {{status}}"/>

<!-- Interactive buttons that modify variables -->
<button label="Increment Counter" action="/scripts/increment.sh"/>
<button label="Change User" action="/scripts/change_user.sh"/>
<button label="Toggle Theme" action="/scripts/toggle_theme.sh"/>

<!-- Mixed dynamic content -->
<label text="{{username}} has {{counter}} items ({% date '+%H:%M' %})" update="60000"/>
```

**Example Scripts:**

```bash
# increment.sh
#!/bin/bash
CURRENT=$(wwidget variable counter get)
NEW_VALUE=$((CURRENT + 1))
wwidget variable counter set "$NEW_VALUE"

# toggle_theme.sh
#!/bin/bash
CURRENT=$(wwidget variable theme get)
if [ "$CURRENT" = "dark" ]; then
    wwidget variable theme set "light"
else
    wwidget variable theme set "dark"
fi

# change_user.sh
#!/bin/bash
USERS=("Alice" "Bob" "Charlie" "Diana")
RANDOM_USER=${USERS[$RANDOM % ${#USERS[@]}]}
wwidget variable username set "$RANDOM_USER"
```

## Troubleshooting

### Common Issues

1. **Script not executing**: Check file permissions and path
2. **No output**: Verify script returns output to stdout
3. **High CPU usage**: Increase update intervals
4. **Commands not found**: Use absolute paths for binaries

### Debugging Tips

1. Test scripts manually in terminal
2. Check script output with `echo` statements
3. Use `journalctl` or logs to see error messages
4. Verify script permissions with `ls -l`

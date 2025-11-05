# CLI Auto Tools

A collection of lightweight shell scripts that automatically select the correct tool for different tasks, similar to `xdg-open` but for various purposes like opening folders, editing files, and more.

## Overview

Automatically selects the right application to open files or URLs based on your system's preferences, these tools automatically select the best available tool for specific tasks. This eliminates the need to remember different tool names or check what's installed on your system.

## Tools

### `folder.open` - Open Directories

Opens the current or specified directory in the best available file manager.

**Usage:**
```bash
folder.open          # Opens current directory
folder.open /path/to/dir  # Opens specified directory
```

**Behavior:**
- Tries GUI file managers first (xdg-open, nautilus, nemo, dolphin, thunar, pcmanfm, caja, krusader)
- Falls back to terminal file managers if no GUI is available (yazi, lf, ranger, mc, nnn)
- Returns an error if no compatible file manager is found

## Philosophy

Each tool follows a simple pattern:
1. **Try the best tools first** - Prioritize GUI applications or modern tools
2. **Graceful fallback** - Try alternatives if the preferred tool isn't available
3. **POSIX-compatible** - Written in portable shell script for maximum compatibility
4. **Zero configuration** - Works out of the box without setup

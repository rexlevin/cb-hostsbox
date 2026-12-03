# HostsBox

A cross-platform hosts file manager built on the [Canbox platform](https://canbox-io.github.io/canbox-pages/). Manage multiple hosts configurations and switch them on with a single click — no more hand-editing system files.

[简体中文](./README_zh-CN.md)

## Features

### Configuration management

- **Multiple configs**: Create any number of hosts configurations (e.g. dev, test, production), each fully independent and switchable at any time
- **Default config**: A built-in "default" config that always serves as the base content of hosts
- **One-click activate / deactivate**: Toggle any config on or off without deleting or rewriting it
- **Batch operations**: Select multiple entries to activate, deactivate or delete them in bulk
- **Auto save**: Edits are saved automatically (800 ms debounce) — no save button needed

### System integration

- **Read-only view of system hosts**: Shows the raw content of the current `/etc/hosts` (`C:\Windows\System32\drivers\etc\hosts` on Windows)
- **Privileged writes**: Applying hosts triggers the system privilege prompt and writes only after confirmation
- **Cross-platform**: Works on Windows, macOS and Linux
- **Open containing folder**: Jump to the directory that holds the hosts file

### Editor

- **Syntax highlighting**: CodeMirror 6 based, with hosts-format highlighting
- **Search & replace**: `Ctrl+F` to search, `Ctrl+H` to replace
- **Quick navigation**: `Ctrl+G` to jump between results, `Ctrl+D` to select the current word, `Ctrl+Home/End` to jump to the start/end of the file
- **Dark theme**: Built-in One Dark theme for comfortable long editing sessions

### Other

- **UI scaling**: Adjust the interface with `Ctrl+wheel`, `Ctrl+=` or `Ctrl+-` (0.8x ~ 1.5x); the setting persists automatically
- **Window state memory**: Remembers window position and size and restores them on the next launch
- **First-run backup**: On first launch the current hosts file is backed up to your documents folder to prevent accidental loss

## Keyboard shortcuts

### Interface

| Shortcut            | Action                              |
| ------------------- | ----------------------------------- |
| `Ctrl` + `N`    | Create a new custom configuration   |
| `Ctrl` + `S`    | Save the current edit               |
| `Ctrl` + `wheel` | Zoom the interface (0.8x - 1.5x)    |
| `Ctrl` + `=`    | Zoom in                             |
| `Ctrl` + `-`    | Zoom out                            |
| `Esc`             | Close the search / replace panel    |

### Editor (CodeMirror)

| Shortcut                   | Action                       |
| -------------------------- | ---------------------------- |
| `Ctrl` + `F`             | Search                       |
| `Ctrl` + `H`             | Search and replace           |
| `Ctrl` + `G`             | Jump to the next match       |
| `Ctrl` + `Shift` + `G` | Jump to the previous match   |
| `Ctrl` + `D`             | Select the current word      |
| `Ctrl` + `Home`          | Jump to the start of the file |
| `Ctrl` + `End`           | Jump to the end of the file  |

## Usage

### Create a configuration

1. Click the **+** button next to "Custom configurations" on the left (or press `Ctrl+N`)
2. Enter a name (e.g. "Development"), then confirm
3. Type the hosts content in the editor on the right
4. Content is saved automatically; you can also press `Ctrl+S` to save manually

### Activate a configuration

- Turn on the switch on the right of a configuration to mark it active
- The system privilege prompt appears; after confirmation the content is appended to the system hosts
- Multiple active configurations are merged and written in order

### Edit the default configuration

1. Select "Default" on the left
2. Click **Edit** to enter edit mode
3. After changing the content, click **Save & apply** to save and apply it to the system at once

### Batch operations

- Tick the checkboxes in front of multiple configurations
- A batch action bar appears at the bottom to activate all, deactivate all or delete all

### hosts file format

Each line follows `IP domain1 domain2 ...`; lines starting with `#` are comments:

```
# Local loopback
127.0.0.1 localhost

# Development
10.0.0.1 dev.example.com api.example.com
```

## Permissions

Writing the system hosts file requires administrator / root privileges. The system privilege prompt appears when applying:

- **Linux**: pkexec (GUI privilege escalation)
- **macOS**: osascript (administrator privileges)
- **Windows**: PowerShell (-Verb RunAs)

If you cancel the prompt, hosts stays unchanged and the configuration state is reverted automatically.

## Notes

- Changes to hosts may require restarting the browser or flushing the DNS cache to take effect
- Some DNS caching services need to wait for the TTL to expire
- An invalid hosts format may break system name resolution
- Back up your hosts file before important operations (the first run already backs it up to your documents folder)

## Development

### Requirements

- Node.js >= 24
- Electron >= 41

### Commands

```bash
# Install dependencies
npm install

# Start development mode (start the vite dev server first)
npm run dev    # front-end dev server
npm run start  # Electron dev mode (opens devtools in detach mode)

# Build production version
npm run build

# Package for distribution
npm run dist   # packages with electron-builder
```

## License

Apache-2.0

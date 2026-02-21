# Spec: Linux (X11) Platform Support

**Status:** Draft
**Version:** 1.0
**Author:** Generated from codebase analysis of codriver-mcp v0.5.0

---

## 1. Overview

Add Linux support to codriver-mcp, targeting X11 display servers. This brings feature parity with the existing macOS and Windows implementations across all six modules: screen capture, input control, window management, accessibility, app launching, and OCR.

Wayland is explicitly **out of scope** for this spec. X11 is the target because it has stable, well-documented APIs, broad tooling support, and remains the default or available session type on most Linux distributions used for development workstations.

---

## 2. Scope

### In Scope

| Module | X11 Implementation Strategy |
|---|---|
| **ScreenCapture** | `screenshot-desktop` already supports Linux (uses `scrot` or `imagemagick`). Wire it up. |
| **InputController** | X11 XTest extension via `xdotool` CLI |
| **WindowManager** | `xdotool` + `wmctrl` for window enumeration and focus |
| **AccessibilityReader** | AT-SPI2 over D-Bus via `gdbus` / `busctl` CLI |
| **AppLauncher** | Standard process management (`xdg-open`, `pgrep`, `kill`) |
| **OCR** | Already cross-platform (`tesseract.js`). No changes needed. |

### Out of Scope

- Wayland compositors (Sway, Mutter/GNOME Wayland, KWin Wayland)
- Snap/Flatpak sandboxing considerations
- Custom desktop environments without X11 compatibility
- Headless / virtual framebuffer (`Xvfb`) automation (future work)

---

## 3. Prerequisites & System Dependencies

The Linux/X11 implementation relies on standard, widely-available system tools rather than native Node.js bindings. This matches the project's existing pattern (macOS uses `swift -e` and `osascript`; Windows uses `powershell` with inline C#).

### Required System Packages

| Package | Purpose | Install (Debian/Ubuntu) | Install (Fedora/RHEL) |
|---|---|---|---|
| `xdotool` | Input simulation + window management | `apt install xdotool` | `dnf install xdotool` |
| `wmctrl` | Window enumeration with geometry | `apt install wmctrl` | `dnf install wmctrl` |
| `xdpyinfo` | Display/screen information | `apt install x11-utils` | `dnf install xorg-x11-utils` |
| `scrot` or `maim` | Screenshot capture (for `screenshot-desktop`) | `apt install scrot` | `dnf install scrot` |
| `at-spi2-core` | Accessibility tree (AT-SPI2 daemon) | Usually pre-installed with GNOME/KDE | Usually pre-installed |
| `gdbus` (from `glib2`) | D-Bus CLI for AT-SPI2 queries | Usually pre-installed | Usually pre-installed |

### Runtime Check

On startup when `process.platform === 'linux'`, the server should verify the `DISPLAY` environment variable is set and the critical tools are on `$PATH`. If missing, emit a clear error message listing what to install.

```
Error: CoDriver requires an X11 session. Missing dependencies:
  - xdotool: sudo apt install xdotool
  - wmctrl: sudo apt install wmctrl
Set DISPLAY if running in a non-standard environment.
```

---

## 4. Module Specifications

### 4.1 ScreenCapture

**Current state:** `screenshot-desktop` npm package already handles Linux internally (it shells out to `scrot` or `import` from ImageMagick). The module's code has a Windows-specific path (`process.platform === 'win32'`) and an `else` branch that calls `screenshot-desktop` generically — this else branch already covers Linux.

**Changes required:**

1. **Verify the `else` path works on Linux.** The current code at `screen-capture.ts:94-98` calls `screenshot(captureOpts)` for non-Windows platforms. This should work on Linux with `scrot` installed. No code change needed for basic capture.

2. **Multi-monitor support.** `screenshot.listDisplays()` must be tested on X11 multi-monitor setups. If it doesn't return correct screen IDs, fall back to parsing `xdpyinfo` or `xrandr` output:
   ```
   xrandr --listmonitors
   ```
   Parse the output to extract monitor names, geometries, and IDs.

3. **Window-specific screenshots.** On macOS, window-specific capture uses CGWindowListCreateImage. On Linux, use `xdotool` to find the window ID, then capture with:
   ```
   import -window <window_id> png:-
   ```
   or use `maim -i <window_id>` for potentially better performance.

**Estimated changes:** ~20 lines in `screen-capture.ts` for the `xrandr` fallback and window-specific capture path.

---

### 4.2 InputController

**Current state:** macOS uses Swift/CGEvent for mouse, `@jitsi/robotjs` for keyboard. Windows uses `@jitsi/robotjs` for both. Linux needs its own approach because `@jitsi/robotjs` has unreliable Linux support and requires X11 headers at native compile time.

**Strategy:** Use `xdotool` for both mouse and keyboard input. `xdotool` uses the XTest extension under the hood, which is the standard X11 mechanism for synthetic input events.

#### 4.2.1 Mouse Operations

| Operation | `xdotool` Command |
|---|---|
| Move cursor | `xdotool mousemove --sync x y` |
| Left click | `xdotool mousemove --sync x y click 1` |
| Right click | `xdotool mousemove --sync x y click 3` |
| Middle click | `xdotool mousemove --sync x y click 2` |
| Double click | `xdotool mousemove --sync x y click --repeat 2 --delay 50 1` |
| Scroll up | `xdotool mousemove --sync x y click --repeat N 4` |
| Scroll down | `xdotool mousemove --sync x y click --repeat N 5` |
| Scroll left | `xdotool mousemove --sync x y click --repeat N 6` |
| Scroll right | `xdotool mousemove --sync x y click --repeat N 7` |

**Button mapping:** X11 buttons: 1=left, 2=middle, 3=right, 4=scroll-up, 5=scroll-down, 6=scroll-left, 7=scroll-right.

#### 4.2.2 Drag Operations

```bash
xdotool mousemove --sync sx sy mousedown 1
# Smooth interpolation (20 steps, matching macOS behavior)
xdotool mousemove --sync x1 y1
xdotool mousemove --sync x2 y2
...
xdotool mousemove --sync ex ey mouseup 1
```

Generate the 20-step interpolated path in TypeScript (reuse the same logic from the macOS Swift implementation) and issue sequential `mousemove` commands. Alternatively, chain them in a single `xdotool` invocation for lower latency:

```bash
xdotool mousemove --sync sx sy mousedown 1 mousemove --sync ex ey mouseup 1
```

The `--sync` flag ensures each move completes before the next, preventing race conditions with slow window managers.

#### 4.2.3 Keyboard Operations

| Operation | `xdotool` Command |
|---|---|
| Type text | `xdotool type --clearmodifiers 'text'` |
| Type slowly | `xdotool type --clearmodifiers --delay 50 'text'` |
| Key press | `xdotool key --clearmodifiers keyname` |
| Key combo | `xdotool key --clearmodifiers ctrl+c` |
| Key repeat | `xdotool key --repeat N --delay 50 keyname` |

**Key name mapping.** `xdotool` uses X11 keysym names. A mapping from the existing `KEY_MAP` to X11 keysyms is needed:

| CoDriver Key | X11 Keysym (`xdotool`) |
|---|---|
| `ctrl` | `ctrl` (alias works) |
| `alt` | `alt` |
| `shift` | `shift` |
| `cmd` / `meta` / `win` | `super` |
| `enter` / `return` | `Return` |
| `tab` | `Tab` |
| `escape` | `Escape` |
| `backspace` | `BackSpace` |
| `delete` | `Delete` |
| `space` | `space` |
| `up/down/left/right` | `Up` / `Down` / `Left` / `Right` |
| `home/end` | `Home` / `End` |
| `pageup/pagedown` | `Page_Up` / `Page_Down` |
| `f1`...`f12` | `F1`...`F12` |
| `printscreen` | `Print` |
| `insert` | `Insert` |
| `capslock` | `Caps_Lock` |
| `numlock` | `Num_Lock` |

Add a `LINUX_KEY_MAP` constant in `input-controller.ts` and use it in a new `resolveKeyLinux()` function.

#### 4.2.4 Implementation Pattern

Add a `linux` platform branch to each public method, following the existing pattern:

```typescript
async click(options: ClickOptions): Promise<void> {
  const { coordinate, button = 'left', doubleClick = false } = options;
  const [x, y] = coordinate;

  if (process.platform === 'darwin') {
    await this.clickMacOS(x, y, button, doubleClick);
  } else if (process.platform === 'linux') {
    await this.clickLinux(x, y, button, doubleClick);
  } else {
    // Windows (robotjs)
    robot.moveMouse(x, y);
    robot.mouseClick(button, doubleClick);
  }
}
```

All Linux-specific methods (`clickLinux`, `dragLinux`, `scrollLinux`, `typeLinux`, `keyLinux`) are private methods that build `xdotool` argument arrays and call `execFileAsync('xdotool', args)`.

**Estimated changes:** ~120 lines of new private methods + ~30 lines of key mapping + ~15 lines of platform branching edits in existing methods.

---

### 4.3 WindowManager

**Current state:** macOS uses Swift/CoreGraphics for listing + AppleScript for focusing. Windows uses PowerShell + Win32 P/Invoke.

**Strategy:** Combine `wmctrl` (for listing with geometry) and `xdotool` (for focus) via shell execution, matching the project's pattern of using platform-native CLI tools.

#### 4.3.1 Window Listing

```bash
wmctrl -l -G -p
```

Output format (one line per window):
```
0x04000003  0 12345  10   20   800  600  hostname  Firefox - Google
```

Fields: `window_id  desktop  pid  x  y  width  height  host  title`

Parse this into `WindowInfo[]`:

```typescript
private async listWindowsLinux(): Promise<WindowInfo[]> {
  const { stdout } = await execFileAsync('wmctrl', ['-l', '-G', '-p']);
  const activeId = await this.getActiveWindowLinux();

  return stdout.trim().split('\n')
    .filter(line => line.trim())
    .map((line, index) => {
      const parts = line.trim().split(/\s+/);
      const windowId = parseInt(parts[0], 16);
      const pid = parseInt(parts[2], 10);
      const x = parseInt(parts[3], 10);
      const y = parseInt(parts[4], 10);
      const width = parseInt(parts[5], 10);
      const height = parseInt(parts[6], 10);
      // Title is everything after the hostname (field 8+)
      const title = parts.slice(8).join(' ');

      let processName = '';
      try {
        // Read process name from /proc
        processName = readFileSync(`/proc/${pid}/comm`, 'utf8').trim();
      } catch {}

      return {
        id: windowId,
        processName,
        title,
        x, y, width, height,
        isFocused: windowId === activeId,
      };
    });
}
```

Get the active (focused) window:
```bash
xdotool getactivewindow
```

Returns the X11 window ID as a decimal integer. Convert to match `wmctrl`'s hex IDs.

#### 4.3.2 Window Focusing

```bash
xdotool search --name 'title_substring' windowactivate --sync
```

The `--sync` flag blocks until the window manager completes the activation, ensuring subsequent screenshots and UI reads target the correct window.

Fallback if no match by name:
```bash
wmctrl -a 'title_substring'
```

`wmctrl -a` does substring matching on window titles and activates the first match.

**Estimated changes:** ~80 lines for two new private methods + platform branching in `listWindows()` and `focusWindow()`.

---

### 4.4 AccessibilityReader (AT-SPI2)

**Current state:** macOS uses JXA/osascript to walk the AX API. Windows uses PowerShell + System.Windows.Automation. Linux has no implementation.

**Strategy:** Use AT-SPI2 (Assistive Technology Service Provider Interface), the standard Linux accessibility framework. AT-SPI2 exposes a D-Bus interface that can be queried with `gdbus` or the `busctl` CLI.

#### 4.4.1 Background

AT-SPI2 is the Linux accessibility standard, supported by GTK (GNOME), Qt (KDE), and most major toolkits. It exposes a tree of accessible objects via D-Bus at the well-known bus name `org.a11y.Bus`. Each accessible object has:

- **Role:** Button, CheckBox, Frame, Text, etc. (AT-SPI role enum)
- **Name:** Human-readable label
- **Description:** Additional context
- **State:** Enabled, focused, checked, etc. (bitfield)
- **Bounds:** Position and size via the Component interface
- **Value:** Current value (for sliders, text fields, etc.)

#### 4.4.2 Querying Strategy

Use Python with the `pyatspi2` bindings (pre-installed on GNOME systems) as the query engine, invoked via `python3 -c`. This is the most reliable way to access AT-SPI2:

```python
import atspi
import json

def read_element(accessible, depth, max_depth):
    if depth > max_depth:
        return None
    try:
        role = accessible.getRoleName()
        name = accessible.name or ""
        desc = accessible.description or ""

        # Get bounds via Component interface
        pos, size = None, None
        try:
            comp = accessible.queryComponent()
            bbox = comp.getExtents(0)  # DESKTOP_COORDS
            pos = [bbox.x, bbox.y]
            size = [bbox.width, bbox.height]
        except:
            pass

        # Get value
        value = None
        try:
            val_iface = accessible.queryValue()
            value = str(val_iface.currentValue)
        except:
            pass
        try:
            text_iface = accessible.queryText()
            value = text_iface.getText(0, text_iface.characterCount)
        except:
            pass

        # Get states
        states = accessible.getState()
        enabled = states.contains(atspi.StateType.STATE_ENABLED)

        children = []
        if depth < max_depth:
            for i in range(accessible.childCount):
                child = read_element(accessible.getChildAtIndex(i), depth + 1, max_depth)
                if child:
                    children.append(child)

        return {
            "role": role,
            "title": name,
            "description": desc or None,
            "value": value,
            "enabled": enabled,
            "position": pos,
            "size": size,
            "children": children
        }
    except:
        return None
```

The full Python script will:
1. Connect to the AT-SPI2 accessibility bus
2. Find the target application (by window title or frontmost window)
3. Recursively walk the accessible tree up to `maxDepth`
4. Output JSON matching the existing `RawUIElement` interface

#### 4.4.3 Finding the Target Window

To find the frontmost application's accessibility tree:
1. Get the active window's PID: `xdotool getactivewindow getwindowpid`
2. In AT-SPI2, iterate desktop children to find the application with matching PID
3. Walk its accessible tree

To find by window title:
1. Iterate all AT-SPI2 desktop children (applications)
2. For each application, check frame/window children for matching names
3. Walk the matching window's tree

#### 4.4.4 Role Mapping

AT-SPI2 roles need to map to the project's friendly role names. Add to `friendlyRole()`:

```typescript
// Linux AT-SPI2 roles
'push button': 'button',
'check box': 'checkbox',
'radio button': 'radio',
'text': 'textfield',
'password text': 'password',
'combo box': 'combobox',
'menu': 'menu',
'menu item': 'menuitem',
'menu bar': 'menubar',
'tool bar': 'toolbar',
'page tab': 'tab',
'page tab list': 'tabgroup',
'scroll bar': 'scrollbar',
'slider': 'slider',
'spin button': 'spinner',
'status bar': 'statusbar',
'table': 'table',
'table cell': 'cell',
'tree': 'outline',
'tree item': 'treeitem',
'list': 'list',
'list item': 'listitem',
'link': 'link',
'label': 'text',
'image': 'image',
'panel': 'group',
'frame': 'window',
'dialog': 'window',
'filler': 'group',
'separator': 'separator',
'heading': 'heading',
'document frame': 'webarea',
'document web': 'webarea',
'unknown': 'unknown',
```

Add the interactive AT-SPI2 roles to the `INTERACTIVE_ROLES` set:
```typescript
'push button', 'check box', 'radio button', 'text', 'password text',
'combo box', 'menu item', 'slider', 'spin button', 'link',
'page tab', 'toggle button', 'tree item', 'list item',
```

#### 4.4.5 Fallback: `accerciser` / `gdbus`

If `pyatspi2` is not available, provide a degraded fallback using raw D-Bus calls:
```bash
gdbus call --session --dest org.a11y.atspi.Registry \
  --object-path /org/a11y/atspi/accessible/root \
  --method org.a11y.atspi.Accessible.GetChildren
```

This is more complex to parse but works without Python bindings.

**Estimated changes:** ~150 lines for the Python script template + ~60 lines for `readTreeATSPI()` method + ~40 lines of role mappings + ~15 lines of platform branching.

---

### 4.5 AppLauncher

**Current state:** macOS uses AppleScript. Windows uses PowerShell Start-Process/Stop-Process.

**Strategy:** Standard Linux process management tools.

#### 4.5.1 Launch

```bash
# For GUI applications: use xdg-open, gtk-launch, or direct execution
gtk-launch <app_name>  # Preferred: uses .desktop files
# Fallback:
nohup <app_name> &>/dev/null &
```

`gtk-launch` resolves `.desktop` files, handling proper application launching with correct environment variables and working directories. Fall back to direct execution if `gtk-launch` is unavailable.

#### 4.5.2 Quit

```bash
# Graceful: send SIGTERM
pkill -f <app_name>
# The -f flag matches against the full command line, not just the process name
```

#### 4.5.3 Is Running

```bash
pgrep -f <app_name>
```

Returns exit code 0 if any matching process exists, non-zero otherwise.

#### 4.5.4 Implementation

```typescript
private async launchLinux(appName: string): Promise<string> {
  try {
    // Try gtk-launch first (handles .desktop files)
    await execFileAsync('gtk-launch', [appName], { timeout: 10000 });
    return `Launched: ${appName}`;
  } catch {
    // Fallback: direct execution, detached
    const child = spawn(appName, [], {
      detached: true,
      stdio: 'ignore',
    });
    child.unref();
    return `Launched: ${appName}`;
  }
}

private async quitLinux(appName: string): Promise<string> {
  await execFileAsync('pkill', ['-f', appName], { timeout: 5000 });
  return `Quit: ${appName}`;
}

private async isRunningLinux(appName: string): Promise<boolean> {
  try {
    await execFileAsync('pgrep', ['-f', appName], { timeout: 3000 });
    return true;
  } catch {
    return false;
  }
}
```

**Estimated changes:** ~40 lines for three new private methods + ~6 lines of platform branching.

---

### 4.6 Display Enumeration

For `desktop_displays`, parse `xrandr` output:

```bash
xrandr --listmonitors
```

Output:
```
Monitors: 2
 0: +*eDP-1 1920/344x1080/193+0+0  eDP-1
 1: +HDMI-1 2560/597x1440/336+1920+0  HDMI-1
```

Parse into `DisplayInfo[]` with id and name.

---

## 5. Dependency Changes

### package.json

```diff
  "os": [
    "darwin",
-   "win32"
+   "win32",
+   "linux"
  ],
  "keywords": [
    ...
    "macos",
    "windows",
+   "linux",
+   "x11",
    "robotjs",
    ...
  ]
```

### @jitsi/robotjs on Linux

`@jitsi/robotjs` requires X11 development headers (`libxtst-dev`, `libx11-dev`, `libxinerama-dev`) to compile on Linux. Since the Linux implementation avoids `robotjs` for mouse operations (using `xdotool` instead), robotjs is still needed for keyboard `typeString()` and `keyTap()`.

**Decision point:** Either:
- **(A) Keep robotjs for keyboard on Linux** — requires native compilation dependencies but reuses existing keyboard code.
- **(B) Use xdotool for all input on Linux** — no native compilation, fully shell-based, matches macOS pattern of using platform-native tools.

**Recommendation: Option B.** This eliminates the native compilation dependency on Linux, simplifies installation, and is consistent with the macOS approach (Swift/CGEvent is also a shell-based platform-native tool). The `type()` and `key()` methods should branch on `process.platform === 'linux'` to use `xdotool` instead of robotjs.

If option B is chosen, robotjs can be made an optional dependency on Linux (only required on Windows).

---

## 6. Error Handling & Permissions

### X11 Display Access

All X11 tools require the `DISPLAY` environment variable. If unset:
```
Error: DISPLAY environment variable not set. CoDriver requires an X11 session.
```

### AT-SPI2 Not Running

If the AT-SPI2 bus is not available:
```
Error: AT-SPI2 accessibility service not running.
Enable it: gsettings set org.gnome.desktop.interface toolkit-accessibility true
Or set: export ACCESSIBILITY_ENABLED=1
```

### Missing Tools

Each module should check for its required tool at first use (not at import time) and throw a descriptive error:
```
Error: xdotool not found. Install it: sudo apt install xdotool
```

Cache the check result so it only runs once per session.

---

## 7. Testing

### Unit Tests

Follow the existing pattern with platform stubbing. Add a `linux` describe block to each test file:

```typescript
describe('Linux', () => {
  beforeEach(() => {
    vi.stubGlobal('process', { ...process, platform: 'linux' });
  });

  it('should list windows using wmctrl', async () => {
    mockExecFile.mockImplementation((cmd, args, opts, cb) => {
      if (cmd === 'wmctrl') {
        cb(null, { stdout: '0x04000003  0 1234  10  20  800  600  host  Firefox' });
      }
      // ...
    });
    const windows = await windowManager.listWindows();
    expect(windows).toHaveLength(1);
    expect(windows[0].title).toBe('Firefox');
  });
});
```

Tests to add per module:
- **input-controller.test.ts**: Click, double-click, right-click, drag, scroll, type, key combos — all verifying correct `xdotool` command construction
- **window-manager.test.ts**: wmctrl output parsing, active window detection, focus by title
- **accessibility.test.ts**: AT-SPI2 Python script JSON output parsing, role mapping, element tree construction
- **app-launcher.test.ts**: Launch via gtk-launch + fallback, quit via pkill, isRunning via pgrep
- **screen-capture.test.ts**: Linux screenshot path, xrandr display parsing

### CI/CD

Add `ubuntu-latest` to the GitHub Actions test matrix:

```yaml
strategy:
  matrix:
    os: [macos-latest, windows-latest, ubuntu-latest]
```

The Ubuntu runner will need system packages installed in a setup step:
```yaml
- name: Install X11 dependencies (Linux)
  if: runner.os == 'Linux'
  run: |
    sudo apt-get update
    sudo apt-get install -y xdotool wmctrl scrot xvfb x11-utils
```

For tests that require an X11 display, use `xvfb-run`:
```yaml
- name: Run tests
  run: |
    if [ "$RUNNER_OS" = "Linux" ]; then
      xvfb-run npm test
    else
      npm test
    fi
```

---

## 8. Implementation Plan

### Phase 1: Foundation (screen capture + input)

1. Add `"linux"` to `package.json` `"os"` field
2. Add a shared `execTool()` helper that checks for tool existence and caches the result
3. Wire up `ScreenCapture` on Linux — verify `screenshot-desktop` works, add `xrandr` display enumeration fallback
4. Implement `InputController` Linux methods — `clickLinux`, `dragLinux`, `scrollLinux`, `typeLinux`, `keyLinux` using `xdotool`
5. Add Linux unit tests for screen capture + input
6. Add `ubuntu-latest` to CI matrix

### Phase 2: Window management + app launcher

7. Implement `WindowManager.listWindowsLinux()` using `wmctrl`
8. Implement `WindowManager.focusWindowLinux()` using `xdotool`
9. Implement `AppLauncher` Linux methods — `gtk-launch`, `pkill`, `pgrep`
10. Add Linux unit tests for window manager + app launcher

### Phase 3: Accessibility

11. Write the AT-SPI2 Python query script
12. Implement `AccessibilityReader.readTreeATSPI()` — invoke Python script, parse JSON output
13. Add AT-SPI2 role mappings to `friendlyRole()` and `INTERACTIVE_ROLES`
14. Add Linux unit tests for accessibility
15. Test with GTK apps (GNOME Files, gedit), Qt apps (Dolphin, Kate), and Electron apps (VS Code)

### Phase 4: Integration & polish

16. Add startup dependency check (validate `DISPLAY`, required tools on `$PATH`)
17. End-to-end testing on a real Linux desktop (Ubuntu 22.04/24.04 with GNOME)
18. Update README with Linux setup instructions
19. Update `CLAUDE.md` architecture diagram

---

## 9. Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| `xdotool` latency from process spawning | Input feels slow | Batch commands where possible (xdotool supports chaining). If latency is unacceptable, consider `node-x11` native bindings as a future optimization. |
| AT-SPI2 not enabled by default on some distros | Accessibility tree empty | Detect and provide clear enable instructions. Fall back to OCR. |
| `wmctrl` doesn't work with tiling WMs (i3, sway) | Window listing incomplete | xdotool has its own window search that works across more WMs. Use as fallback. |
| `pyatspi2` not installed | Accessibility unavailable | Detect at first use, provide install instructions (`apt install python3-pyatspi`). Consider a pure D-Bus fallback. |
| `screenshot-desktop` Linux support untested in this project | Screenshots may fail | Test early in Phase 1. If issues, fall back to `scrot` or `maim` directly. |
| robotjs native compilation fails on Linux | Build breaks | Option B (xdotool for all input) eliminates this risk entirely. If keeping robotjs, make it optional on Linux. |

---

## 10. Future Considerations

- **Wayland support:** Would require a separate spec. Key challenges: no global input injection (by design), compositor-specific screenshot APIs, portal-based screen capture via `xdg-desktop-portal`.
- **node-x11 bindings:** If xdotool process-spawning latency becomes a problem, a native X11 binding would give direct XTest/Xlib access from Node.js without shelling out.
- **DBus native bindings:** `dbus-next` npm package could replace `python3` for AT-SPI2 queries, removing the Python dependency.
- **Headless automation:** `Xvfb` virtual framebuffer support would enable CI/CD and server-side desktop automation.

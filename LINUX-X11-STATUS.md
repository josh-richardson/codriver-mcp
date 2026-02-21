# Linux X11 Support — Implementation Status

**Date:** 2026-02-21
**Status:** ✅ COMPLETE — All source changes implemented, all 147 tests passing, TypeScript compiles cleanly.

---

## Overview

Linux X11 support has been added to all CoDriver MCP modules. The implementation follows the existing platform-branching pattern (`process.platform === 'linux'`) used for macOS and Windows, using native Linux CLI tools instead of robotjs to avoid native compilation issues.

### Linux Tool Dependencies

| Tool | Purpose | Install |
|------|---------|---------|
| `xdotool` | Mouse/keyboard input, window focus, active window detection | `apt install xdotool` |
| `wmctrl` | Window listing with geometry | `apt install wmctrl` |
| `scrot` | Screenshots (used internally by `screenshot-desktop`) | `apt install scrot` |
| `gtk-launch` | App launching by `.desktop` name | Typically pre-installed with GTK |
| `pkill` / `pgrep` | App quit / running check | Part of `procps` (pre-installed) |
| `python3-gi` + `gir1.2-atspi-2.0` + `at-spi2-core` | Accessibility tree reading via AT-SPI2 | `apt install python3-gi gir1.2-atspi-2.0 at-spi2-core` |

---

## Files Modified

### Source Files

#### 1. `src/modules/input-controller.ts`
- **Added** `LINUX_KEY_MAP` constant (lines ~61–103) mapping user-friendly key names to X11 keysym names (e.g., `enter` → `Return`, `cmd` → `super`, `esc` → `Escape`).
- **Added** `resolveKeyLinux(name)` function to resolve keys via `LINUX_KEY_MAP`.
- **Added** `xdotool(...args)` async helper function wrapping `execFileAsync('xdotool', ...)`.
- **Added** Linux branches (`process.platform === 'linux'`) in all 5 public methods: `click()`, `type()`, `key()`, `drag()`, `scroll()`.
- **Added** 5 private Linux methods:
  - `clickLinux(x, y, button, doubleClick)` — `xdotool mousemove --sync X Y click BTN` (button mapping: left→1, middle→2, right→3; double-click uses `--repeat 2 --delay 50`)
  - `typeLinux(text, slowly)` — `xdotool type --clearmodifiers TEXT` (slow mode adds `--delay 50`)
  - `keyLinux(key, repeat)` — `xdotool key --clearmodifiers KEYCOMBO` (repeat adds `--repeat N --delay 50`)
  - `dragLinux(sx, sy, ex, ey)` — `xdotool mousemove --sync SX SY mousedown 1 mousemove --sync EX EY mouseup 1`
  - `scrollLinux(x, y, direction, amount)` — `xdotool mousemove --sync X Y click --repeat AMOUNT BTN` (up→4, down→5, left→6, right→7)
- All existing macOS/Windows code is **unchanged**.

#### 2. `src/modules/window-manager.ts`
- **Added** `import { readFileSync } from 'node:fs'` for reading `/proc/{pid}/comm`.
- **Added** `xdotoolExec(...args)` async helper function.
- **Added** Linux branches in `listWindows()` and `focusWindow()`.
- **Added** `listWindowsLinux()`:
  - Calls `xdotool getactivewindow` to get active window ID (decimal).
  - Calls `wmctrl -l -G -p` to list all windows with geometry and PID.
  - Parses wmctrl output: splits by whitespace, extracts hex window ID, PID, x, y, width, height, hostname, title.
  - Reads `/proc/{pid}/comm` for process name (gracefully handles errors).
  - Compares window ID to active window for `isFocused`.
- **Added** `focusWindowLinux(title)`:
  - Primary: `xdotool search --name TITLE windowactivate --sync`
  - Fallback: `wmctrl -a TITLE`
  - Throws if both fail.

#### 3. `src/modules/app-launcher.ts`
- **Added** `import { spawn } from 'node:child_process'` (in addition to existing `execFile`).
- **Added** Linux branches in `launch()`, `quit()`, `isRunning()`.
- **Added** `launchLinux(appName)`:
  - Primary: `gtk-launch appName`
  - Fallback: `spawn(appName, [], { detached: true, stdio: 'ignore' })` + `child.unref()`
- **Added** `quitLinux(appName)` — `pkill -f appName` (timeout 5s)
- **Added** `isRunningLinux(appName)` — `pgrep -f appName` (timeout 3s, returns boolean)

#### 4. `src/modules/accessibility.ts`
- **Added** Linux branch in `readUI()`: `else if (process.platform === 'linux') rawTree = await this.readTreeATSPI(windowTitle, depth)`
- **Added** AT-SPI2 interactive roles to `INTERACTIVE_ROLES` set: `'push button'`, `'check box'`, `'radio button'`, `'text'`, `'password text'`, `'combo box'`, `'menu item'`, `'slider'`, `'spin button'`, `'link'`, `'page tab'`, `'toggle button'`, `'tree item'`, `'list item'`
- **Added** ~30 AT-SPI2 role mappings in `friendlyRole()` (e.g., `'push button'` → `'button'`, `'frame'` → `'window'`, `'page tab'` → `'tab'`, `'tool bar'` → `'toolbar'`, `'label'` → `'text'`, etc.)
- **Added** `readTreeATSPI(windowTitle, maxDepth)`:
  - Constructs a Python script using `gi.repository.Atspi` that walks the AT-SPI2 tree.
  - Python script iterates desktop children (applications), finds windows by title match or active state.
  - Recursively reads role, name, description, position (via component interface), value (via text or value interface), enabled state (via state set SENSITIVE flag), and children.
  - Outputs JSON matching the `RawUIElement` interface.
  - Executes via `python3 -c SCRIPT` with 60s timeout and 10MB buffer.
  - Error handling:
    - Missing `gi` module → helpful install message (`apt install python3-gi gir1.2-atspi-2.0 at-spi2-core`)
    - AT-SPI2 bus unavailable → message about `at-spi2-core`

#### 5. `src/modules/screen-capture.ts`
- **No changes needed.** The existing `else` branch already handles Linux via `screenshot-desktop` which uses `scrot` on Linux.

### Infrastructure Files

#### 6. `package.json`
- Added `"linux"` to `"os"` array: `["darwin", "win32", "linux"]`
- Added `"linux"` and `"x11"` to `"keywords"` array

#### 7. `.github/workflows/ci.yml`
- Added `ubuntu-latest` to OS matrix: `[macos-latest, windows-latest, ubuntu-latest]`
- Added conditional step for Linux: installs `xdotool`, `wmctrl`, `xvfb`, `scrot`, `python3-gi`, `gir1.2-atspi-2.0`, `at-spi2-core`, `libx11-dev`, `libxtst-dev`, `libpng-dev`
- Split test step: regular `npm test` for non-Linux, `xvfb-run npm test` for Linux

#### 8. `CLAUDE.md`
- Updated version to v0.6.0
- Updated architecture diagram to show Linux tools for each module

### Test Files

#### 9. `tests/input-controller.test.ts` (42 tests total, +17 Linux)
- **Added** 6 describe blocks for Linux:
  - `click (Linux - xdotool)` — left click, right click, middle click, double click
  - `type (Linux - xdotool)` — normal type, slow type with delay
  - `key (Linux - xdotool)` — single key, ctrl+c combo, cmd→super mapping, repeat, escape alias
  - `scroll (Linux - xdotool)` — down, up, left, right (verifies button numbers 4/5/6/7)
  - `drag (Linux - xdotool)` — mousedown/mousemove/mouseup sequence
- All tests verify `xdotool` is called with correct arguments and that `robot.*` is NOT called on Linux.

#### 10. `tests/window-manager.test.ts` (17 tests total, +6 Linux)
- **Added** `node:fs` mock returning `'firefox\n'` for `/proc/pid/comm` reads.
- **Added** `describe('Linux', ...)` with:
  - `listWindows` — parses wmctrl output, handles /proc read failures, throws on wmctrl error
  - `focusWindow` — focuses via xdotool, fallback to wmctrl, throws when both fail
- **Changed** unsupported platform stub from `'linux'` to `'freebsd'`.

#### 11. `tests/accessibility.test.ts` (38 tests total, +11 Linux)
- **Added** `sampleTreeATSPI` fixture with AT-SPI2 role names (`frame`, `tool bar`, `push button`, `text`, `label`).
- **Added** `describe('Linux (AT-SPI2)', ...)` with:
  - `readUI` — parses output, calls python3, converts AT-SPI2 roles, filters interactive, handles empty tree, error for missing gi module, error for AT-SPI2 bus
  - `getElementByRef / getElementCenter` — caching and center calculation
  - `findElements` — by name, by friendly role
- **Changed** unsupported platform stub from `'linux'` to `'freebsd'`.

#### 12. `tests/app-launcher.test.ts` (27 tests total, +7 Linux)
- **Added** `spawn` to the `node:child_process` mock.
- **Added** `describe('Linux', ...)` with:
  - `launch` — gtk-launch primary, spawn fallback when gtk-launch fails
  - `quit` — pkill -f, throws on failure
  - `isRunning` — pgrep -f, returns false on error
- **Changed** unsupported platform stub from `'linux'` to `'freebsd'`.

---

## What Was NOT Changed

- **No Wayland support** — X11 only, as specified.
- **No multi-monitor support** — explicitly excluded per user request.
- **No changes to `src/types/index.ts`** — existing types (`WindowInfo`, `UIElement`, `RawUIElement`, etc.) work for Linux as-is.
- **No changes to `src/server.ts` or `src/index.ts`** — the MCP tool registration is platform-agnostic; modules handle platform branching internally.
- **No changes to `src/modules/ocr-engine.ts`** — tesseract.js is already cross-platform.

---

## Verification

```
$ npx tsc --noEmit     # ✅ Clean — no type errors
$ npx vitest run       # ✅ 147 tests passing across 7 test files
```

---

## Architecture Pattern

All modules follow the same pattern:
```typescript
// In public method:
if (process.platform === 'darwin') return this.methodMacOS(args);
if (process.platform === 'win32') return this.methodWindows(args);
if (process.platform === 'linux') return this.methodLinux(args);
throw new Error(`... not implemented for ${process.platform}.`);

// Private platform-specific method:
private async methodLinux(args): Promise<Result> {
  // Uses CLI tools (xdotool, wmctrl, python3, gtk-launch, pkill, pgrep)
  // via execFileAsync() — never shell execution, always execFile for safety
}
```

---

## Spec Reference

The full specification is at `.agent-os/specs/linux-x11-support.md`. It covers the original 4-phase plan, risk mitigations, and dependency analysis. The implementation matches the spec except for the explicitly excluded multi-monitor support.

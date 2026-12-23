# ReCraftLaunch Release Notes {#release_notes}

## 1.0.3 - 2026-12-23

- **Improvements**
  - You can now open a registered command's containing folder from its absolute `Link` path even after the target disappears. Folder-root replacement also works when the original containing folder is unavailable, provided the resulting folder exists.

## 1.0.2 - 2026-12-12

- **Improvements**
  - You can now use environment variables in paths entered in the main input field to open files and folders, open context menus, or show properties with plain Alt+Enter. If the path exists exactly as typed, it takes priority.
  - File and folder completion keeps environment variables as typed, including in paths within arguments. Launch arguments, history, and input sent to external applications or web searches retain the original variable names.
- **Fixes**
  - Canceling a file or folder context menu or choosing an item now keeps the main input open and preserves the text, cursor position, selection, and history.

## 1.0.1 - 2026-11-18

- **Additions**
  - Added ReCraftLaunch release history to the offline Japanese and English manuals.
- **Improvements**
  - Improved warnings when saving commands. If the editor rejects a `Link` as relative, the warning shows the command name, the modifier combination, the entered `Link`, and possible causes. Closing the warning focuses the affected `Link` field and keeps your unsaved edits.
  - Added details to command launch failure logs. The console shows the command name, the modifier combination used, the expanded `Link`, and the working directory (`WorkDir`). For an alias, the log shows the command name and modifier combination you invoked.
- **Fixes**
  - Fixed horizontal scrolling in the command editor. When the editor opens, unfocused fields show the start of long values. Switching modifiers or dropping files resets the scroll position in fields whose values were replaced. The editor selects all text and scrolls long values to the end in the initially focused field and in fields reached with Tab or an access key, matching standard Win32 dialogs.

## 1.0.0 - 2026-11-03

- Initial release.

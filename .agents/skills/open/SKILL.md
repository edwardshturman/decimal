---
name: open
description: Open the current directory in the system file viewer
---

Open the current working directory in the system file viewer.

Detect the platform and run the appropriate command:
- macOS: `open .`
- Linux: `xdg-open .`
- Windows (WSL): `explorer.exe .`

Do not output anything else.

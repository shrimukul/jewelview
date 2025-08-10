Jewelview - Ready-to-build Electron (Windows)
-------------------------------------------
What this is:
- A ready-to-build Electron project preloaded with sample model and earring SVG assets.
- Configured to use electron-builder to create a Windows installer (NSIS).

Steps to produce installer (on Windows):
1. Install Node.js LTS (https://nodejs.org/) and Git if not present.
2. Unzip this folder to a location on your PC.
3. Open Command Prompt and `cd` into this folder.
4. Run: `npm install`
5. Run: `npm run dist`
   - This will use electron-builder and produce a `dist/` folder containing the installer (Jewelview Setup.exe).
6. Run `dist/Jewelview Setup.exe` to install the app.

Notes:
- First build may download Electron binaries (~100MB). Ensure you have internet during `npm install`.
- If you want me to build the installer and provide the `.exe` for you, I can do that if you confirm and want me to upload the compiled installer.

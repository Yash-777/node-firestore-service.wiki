# nvm-windows (manual install) — Simple guide

This is a short, simple summary of the manual installation steps for nvm-windows (nvm-noinstall.zip). Source: https://github.com/coreybutler/nvm-windows/wiki

Overview
- If you have an existing Node.js installation, uninstall it first.
- nvm-windows uses a small folder with nvm.exe and "elevate" scripts to switch Node versions using Windows symlinks. The symlink operations require administrative permissions.

Steps (manual install)

1. Download
- Get `nvm-noinstall.zip`<sup>[`1.2.2/nvm-noinstall.zip`](https://github.com/coreybutler/nvm-windows/releases/download/1.2.2/nvm-noinstall.zip)</sup> from the nvm-windows releases page.

2. Extract
 - Extract the zip to the directory you want nvm to live in. Default used by installer: `C:\Users\<username>\AppData\Roaming\nvm` but any folder is fine.
   * `C:\Softwares\nvm-noinstall`
   * `C:\Installed_Softwares\nvm-noinstall`
 - The archive must contain: `nvm.exe`, `elevate.vbs`, and `elevate.cmd`. Keep all three.

3. Environment variables
- Create two system environment variables (Control Panel → System → Advanced → Environment Variables):
  - `NVM_HOME` = path where you extracted files (e.g. `C:\Users\<username>\AppData\Roaming\nvm` | `C:\Softwares\nvm-noinstall` | `C:\Installed_Softwares\nvm-noinstall`).
  - `NVM_SYMLINK` = path for the Node symlink (e.g. `C:\Program Files\nodejs`). <b>IMPORTANT: this directory MUST NOT exist before installation; nvm will create it.</b>
- Append to the system PATH: `%NVM_HOME%;%NVM_SYMLINK%`
- Optional: you may set these as User variables instead to avoid a full reboot.

4. Create settings.txt
- In the NVM_HOME folder, create `settings.txt` with these keys (example):

```
-- root: C:\Users\<username>\AppData\Roaming\nvm
root: C:\Softwares\nvm-noinstall
path: C:\Program Files\nodejs
proxy: none
arch: 64
```

- `root` = same as `NVM_HOME`.
- `path` = same as `NVM_SYMLINK`.
- `proxy` = `none` unless you use a proxy.
- `arch` = `32` or `64` depending on Windows.

5. Why admin privileges are needed
- nvm-windows recreates a symlink (mklink) that points `NVM_SYMLINK` at the selected Node version. Creating/updating the symlink requires elevated (administrator) permissions. The shipped `elevate` scripts help request elevation when needed.

6. Test
- Open a new Command Prompt or PowerShell (restart if you updated System PATH and it doesn't appear).
- Run `nvm` — you should see the help output.

```shell
C:\>echo %nvm_home%
C:\Softwares\nvm-noinstall

C:\>echo %NVM_SYMLINK%
C:\\nodejs

C:\>echo %path%
C:\WINDOWS\system32;C:\Softwares\nvm-noinstall;C:\\nodejs;C:\Users\ymerugu\AppData\Local\Microsoft\WindowsApps;

C:\>nvm -v
1.2.2

C:\>node
'node' is not recognized as an internal or external command,
operable program or batch file.

C:\>nvm install 24.0.0

ERROR open C:\Installed_Softwares\nvm-noinstall\settings.txt: The system cannot find the file specified.

C:\>nvm install 24.0.0
Downloading node.js version 24.0.0 (64-bit)...
Extracting node and npm...
Complete
Installation complete.
If you want to use this version, type:

nvm use 24.0.0

C:\>nvm use 24.0.0                            ---> Opens popup to ask, do you want to allow this to make changes in you system [select Yes]
Now using node v24.0.0 (64-bit)

C:\>nvm list

  * 24.0.0 (Currently using 64-bit executable)
```

7. Common commands
```shell
# install node version
nvm install 24.0.0
# list installed versions
nvm list
# use a version
nvm use 24.0.0
# uninstall a version
nvm uninstall 10.24.1
```

```shell
C:\>nvm install 24.0.0
Downloading node.js version 24.0.0 (64-bit)...
Extracting node and npm...
Complete
Installation complete.
If you want to use this version, type:

nvm use 24.0.0
## C:\Softwares\nvm-noinstall\v24.0.0

C:\>node
'node' is not recognized as an internal or external command,
operable program or batch file.

C:\>nvm list

    24.0.0

C:\>nvm use 24.0.0
Now using node v24.0.0 (64-bit)
## Create link: C:\\nodejs -> C:\Softwares\nvm-noinstall\v24.0.0

C:\>nvm list

  * 24.0.0 (Currently using 64-bit executable)
  
C:\>node -v
v24.0.0
C:\>npm -v
11.3.0
```

8. Notes & tips
- If `nvm` is not recognized after installation, either restart Windows or add the variables to User environment variables and re-open the console.
- If your shell/terminal is running as non-admin, `nvm use` will prompt for elevation via the elevate scripts.
- If you need native build tools (node-gyp), use `node:24` image or install `python`, `make`, and `g++` on the build machine.

9. Safety
- Because `NVM_SYMLINK` will be created/modified, pick a location where you want `node.exe` to be globally available (commonly `C:\Program Files\nodejs`).
- Keep backups of any important node installation folders before changing symlinks.

More information
- Official nvm-windows wiki: https://github.com/coreybutler/nvm-windows/wiki

---
Simple manual install summary created from the nvm-windows wiki. If you want, add screenshots or an automated installer section for nvm-setup.exe.
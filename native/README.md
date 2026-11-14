# Tray

Cross-platform native implementation of a tray notification icon.

* File [tray.h](src/tray.h) was forked from [Serge Zaitsev's implementation](https://github.com/zserge/tray) to fix bugs and add threading support on Windows
* Changed build system to CMake for cross-platform compilation (try opening with Visual Studio Code)

## Building

### Linux

* Install build dependencies:
```shell
# For Ubuntu
sudo apt install cmake gcc libappindicator3-dev
# For Fedora
sudo dnf install cmake gcc-c++ libappindicator-gtk3-devel.x86_64
```

* Build:
```shell
rm -rf out/build/x64-Release
cmake -B out/build/x64-Release -DCMAKE_BUILD_TYPE=Release
cmake --build out/build/x64-Release
```

### Windows

* Install [Visual Studio](https://visualstudio.microsoft.com/)

* Build:
```powershell
& "${env:ProgramFiles}\Microsoft Visual Studio\18\Community\Common7\Tools\Launch-VsDevShell.ps1" -Arch amd64 -HostArch amd64 -SkipAutomaticLocation

Remove-Item -Recurse -Force out/build/x64-Release -ErrorAction SilentlyContinue
cmake -B out/build/x64-Release -G Ninja -DCMAKE_BUILD_TYPE=Release "-DCMAKE_POLICY_VERSION_MINIMUM=3.10"
cmake --build out/build/x64-Release
```

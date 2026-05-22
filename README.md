# Orca-Flashforge

## Fork notes: Ubuntu AppImage build fixes

This fork contains a small set of Linux/Ubuntu build and packaging fixes made while building Orca-Flashforge as an AppImage on Ubuntu 24.04.

Goal:
- Produce a working Ubuntu x86_64 AppImage from the upstream Orca-Flashforge source tree.
- Keep the changes limited to build/dependency/package scripts; no slicer behavior or printer-profile logic was intentionally changed.

What was changed and why:
- `BuildLinux.sh`: uses the actual CMake target `OrcaSlicer_profile_validator` instead of the non-existing `Orca-Flashforge_profile_validator` target.
- `deps/GLFW/GLFW.cmake`: disables vendored GLFW Wayland support for this build path to avoid the extra KDE ECM dependency; the app can still run on Wayland desktops through XWayland.
- `deps/TIFF/TIFF.cmake`: updates the TIFF archive checksum to match the currently downloaded upstream archive.
- `src/platform/unix/BuildLinuxImage.sh.in`: quotes the `flash studio` executable name correctly and patches the packaged binary RUNPATH to `$ORIGIN`, preventing Homebrew GTK/GLib from leaking into the AppImage runtime.
- `src/platform/unix/build_appimage.sh.in`: fixes the AppImageTool download URL and handles the `flash studio` executable name correctly.

Result of the local build:
- AppImage produced locally at `build/Orca-Flashforge_Linux_V2.3.0.AppImage`.
- Tar package produced locally at `build/Orca-Flashforge.tar`.
- The AppImage is not committed to git; it should be attached as a GitHub release asset if distribution is needed.
- A headless smoke test with `xvfb-run` confirmed that the AppImage starts without the previous GTK resource crash/segmentation fault.

Rebuild command used:

```sh
cd /home/marcel/projects/ad5x/Orca-Flashforge
export PATH=/home/linuxbrew/.linuxbrew/bin:/home/linuxbrew/.linuxbrew/opt/texinfo/bin:$PATH
./BuildLinux.sh -dsi
```

If the application has already been compiled and only the AppImage packaging needs to be regenerated:

```sh
cd /home/marcel/projects/ad5x/Orca-Flashforge/build
./src/BuildLinuxImage.sh -i
```

---

Orca-Flashforge is an open source slicer for FDM printers.

# How to compile
- Windows 64-bit  
  - Tools needed: Visual Studio 2022, CMake, Git, Strawberry Perl.
  - Run `build_release.bat` in `x64 Native Tools Command Prompt for VS 2022`

- Mac 64-bit  
  - Tools needed: Xcode, CMake, Git, gettext, Automake, Perl
  - run `build_release_macos.sh`

# License
Orca-Flashforge is licensed under the GNU Affero General Public License, version 3. Orca-Flashforge is based on Orca Slicer by SoftFever.

Orca Slicer is licensed under the GNU Affero General Public License, version 3. Orca Slicer is based on Bambu Studio by BambuLab.

Bambu Studio is licensed under the GNU Affero General Public License, version 3. Bambu Studio is based on PrusaSlicer by PrusaResearch.

PrusaSlicer is licensed under the GNU Affero General Public License, version 3. PrusaSlicer is owned by Prusa Research. PrusaSlicer is originally based on Slic3r by Alessandro Ranellucci.

Slic3r is licensed under the GNU Affero General Public License, version 3. Slic3r was created by Alessandro Ranellucci with the help of many other contributors.

The GNU Affero General Public License, version 3 ensures that if you use any part of this software in any way (even behind a web server), your software must be released under the same license.

Orca-Flashforge includes a pressure advance calibration pattern test adapted from Andrew Ellis' generator, which is licensed under GNU General Public License, version 3. Ellis' generator is itself adapted from a generator developed by Sineos for Marlin, which is licensed under GNU General Public License, version 3.

The flashforge networking plugin is based on non-free libraries from FlashForge. It is optional to the Orca-Flashforge and provides extended functionalities for FlashForge printer users.

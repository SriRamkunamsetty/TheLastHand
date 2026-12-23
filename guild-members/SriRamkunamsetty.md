**Name**: MOHAN SRIRAM KUNAMSETTY

**Roll Number**: 24491A44D6

**Favorite Book/Anime/Series/Game**: RAMAYANAM

**College Name**: QIS COLLEGE OF ENGINEERING AND TECHNOLOGY

**Build report**:

**Status**: Does not work

**OS and version**: Microsoft Windows 11 Home Single Language (Version 10.0.26300, Build 26300, 64-bit)

**Compiler and version**: g++.exe (MinGW-W64 x86_64-ucrt-posix-seh, built by Brecht Sanders, r2) 16.2.0 (with Ninja 1.13.2)

**Problems with INSTALLATION.md**: Official `Kitware.CMake` (`C:\Program Files\CMake\bin\cmake.exe`) was not installed; only WinLibs' bundled `cmake.exe` (`BrechtSanders.WinLibs.POSIX.UCRT`) was on `PATH`, and both `cmake --version` and `cmake -B build -G Ninja` exit immediately with no output and exit code `-1058471934` (`0xC0E90002`, blocked by Windows Code Integrity / Smart App Control). `g++` and `ninja` run normally. Installing official CMake (`winget install --id Kitware.CMake -e`) should avoid this; `INSTALLATION.md` could note that WinLibs' bundled `cmake.exe` may be blocked on Windows 11.


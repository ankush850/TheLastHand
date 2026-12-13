**Name**: Ankush Singh Rawat

**Roll Number**: 230111763

**Favorite Book/Anime/Series/Game**: GTA V

**College Name**: Graphic Era Bhimtal

**Build report**:

**Status**: Works

**OS and version**: Windows 11 Home Single Language (Version 10.0.26300, Build 26300, 64-bit)

**Compiler and version**: MSVC 19.44.35230.0 (Visual Studio Build Tools 2022, v17.14.45, x64; CMake 3.31.6-msvc6)

**Problems with INSTALLATION.md** (steps that are wrong, missing or unclear, and what fixes them; write "none" if there were none): In Step 4, on Windows with Visual Studio (multi-config generator), `./build/the_last_hand --validate` needs to be `.\build\Release\the_last_hand.exe --validate`, and `ctest --test-dir build --output-on-failure` fails with `Test not available without configuration. (Missing "-C <config>"?)` unless `-C Release` is passed (`ctest --test-dir build -C Release --output-on-failure`). Also note that Visual Studio's Developer PowerShell (e.g., `Launch-VsDevShell.ps1`) is required for `cmake`, `ctest`, and `cl` to be on `PATH`.

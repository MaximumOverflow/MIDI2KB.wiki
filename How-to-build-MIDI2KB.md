## Linux
Before building, make sure that the following dependencies are installed:
* xdo
* xdotool
* rtmidi
* antlr4
* antlr4-runtime

The aforementioned dependency names are relative to arch-based distros.
If you're using a debian-based distro, make sure to install the correct packages and update the CMakeLists.txt file accordingly.

***

Then follow the following steps to build the application:
1. Clone the MIDI2KB repository using `git clone https://github.com/MaximumOverflow/MIDI2KB/`
2. Open the newly downloaded folder using `cd MIDI2KB`
3. Create a new folder called 'Build' using `mkdir Build`
4. Generate the required CMake files using `cmake . -B Build/`
5. Open the 'Build' folder using `cd Build`
6. Build the project using `make`

***

## Windows
Unfortunately, the application currently can't be built on Windows using the latest antlr binaries.
It can, however, be built by re-generating the various parsers and lexers via an earlier version on antlr using the provided grammar files, replacing the antlr-runtime headers in the libs/common/ folder, and the associated lib files in the libs/win/ folder.
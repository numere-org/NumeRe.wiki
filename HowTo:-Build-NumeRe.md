Building this application can be done in multiple ways, but is (for the moment) only supported on Windows machines in combination with a 64 bits MinGW compiler or a compiler with a similar toolset.
We do only support TDM-GCC-64 v10.3.0 out-of-the-box, but it is likely that also other compilers will build the application just fine.

## Recommended: the easy way
We recommend to use our prepared compiler suite containing a TDM-GCC-64 v10.3.0 together and all necessary libs and combine it with Code::Blocks. You can then just unpack the compiler on your machine (something like `C:\TDM-GCC-64` is recommended), add the bin path to your `PATH` environment variable (`C:\TDM-GCC-64\bin` in this case) and then (after cloning the repository and initializing the submodules) just load the project file NumeRe.cbp in Code::Blocks and give it a go (recommended target is "Profiling_x64").

### Step-by-step
1. Install NumeRe into the default directory `C:\Software\NumeRe`, so that you have all libs, images and other resource files prepared (you can also do the whole thing manually, but why should you?)
2. Download the compiler suite from: [TDM-GCC-64 for NumeRe on SourceForge](https://sourceforge.net/projects/numere/files/Compiler%20suite%20for%20building%20NumeRe/TDM-GCC-64-1030-Compiler-Suite-for-NumeRe.7z/download)
3. Unzip it to e.g. `C:\TDM-GCC-64` and add the embedded `bin` directory to your `PATH` system environment variable (e.g. `C:\TDM-GCC-64\bin`)
4. Download the latest release of Code::Blocks (25.03 as of today) and install it (can also be done using `winget`)
5. Start Code::Blocks after installing. It should detect the compiler as a GNU GCC compiler automatically
6. Clone this repository
7. Remember to initialize the used submodules (run `git submodules init` within the cloned repository)
8. Open the project file `NumeRe.cbp` with Code::Blocks, select a fitting target (e.g. "Profiling_x64") and hit "Build" (or `CTRL-F9`)
9. NumeRe should appear in `C:\Software\NumeRe`, if you used our recommendations. This is also the default installation directory, which is intended
10. NumeRe should run out-of-the-box, if you had NumeRe already installed in the said directory

## The hard way
You can also use the contained Makefile NumeRe.win.make to build the application with your compiler after you've set up all the necessary dependencies. The typical command line will look something like this:
```
mingw32-make -f NumeRe.win.make -j TARGET_COMPILER_DIR=[COMPILER_ROOT_DIR] [TARGET]
```
For the setup mentioned in the previous section you want to write for the Profiling_x64 target (note the trailing backslash in the compiler root directory):
```
mingw32-make -f NumeRe.win.make -j TARGET_COMPILER_DIR=D:\TDM-GCC-64\ profiling_x64
```
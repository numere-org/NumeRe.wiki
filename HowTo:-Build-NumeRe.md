Building this application can be done in multiple ways, but is (for the moment) only supported on Windows machines in combination with a 64 bits MinGW compiler or a compiler with a similar toolset.
We do only support TDM-GCC-64 v10.3.0 out-of-the-box, but it is likely that also other compilers will build the application just fine.

## Recommended: the easy way
We recommend to use our prepared compiler suite containing a TDM-GCC-64 v10.3.0 and all necessary libs for NumeRe and combine it with Code::Blocks. You can then just unpack the compiler on your machine (something like `C:\TDM-GCC-64` is recommended), add the bin folder path to your `PATH` environment variable (`C:\TDM-GCC-64\bin` in this case) and then (after cloning the repository and initializing the submodules) just load the project file NumeRe.cbp in Code::Blocks and give it a go (recommended target is "Profiling_x64").

### A step-by-step guide
1. Install NumeRe into the default directory `C:\Software\NumeRe`, so that you have all libs, images and other resource files prepared (you can also do the whole thing manually, but why should you?)
2. Download the compiler suite from: [TDM-GCC-64 for NumeRe on SourceForge](https://sourceforge.net/projects/numere/files/Compiler%20suite%20for%20building%20NumeRe/TDM-GCC-64-1030-Compiler-Suite-for-NumeRe.7z/download)
3. Unzip it to e.g. `C:\TDM-GCC-64` and add the embedded `bin` directory to your `PATH` system environment variable (e.g. `C:\TDM-GCC-64\bin`)
4. Download the latest release of [Code::Blocks](https://www.codeblocks.org/downloads/binaries/) (25.03 as of today, the one without a bundled compiler) and install it (can also be done using `winget`)
5. Start Code::Blocks after installing. It should detect the compiler as a GNU GCC compiler automatically
6. Clone this repository
7. Remember to initialize the used submodules (run `git submodules init` within the cloned repository)
8. Open the project file `NumeRe.cbp` with Code::Blocks, select a fitting target (e.g. "Profiling_x64") and hit "Build" (or `CTRL-F9`)
9. NumeRe should appear in `C:\Software\NumeRe`, if you used our recommendations. This is also the default installation directory, which is intended
10. NumeRe should run out-of-the-box, if you had NumeRe already installed in the said directory

In case you experience troubles due to missing libraries, definitions or includes, we probably added or updated libraries. Read the section at the bottom to figure out, what to do.

## The medium and really hard ways
You can also use the contained Makefile `NumeRe.win.make` to build the application with our compiler suite (the medium way) or your compiler after you've set up all the necessary dependencies (following the really hard way).

Start by installing NumeRe to the default directory. This way, you'll have all resource files at hand. Now clone this repository and initialize the submodules (run `git submodules init` within the cloned repository). If you want to use our compiler collection, follow step 2 and 3 from the previous section. Otherwise prepare your own compiler according the requirements mentioned for the really hard way (see the next section for more information).

Now you can use the provided Makefile. The typical command line will look something like this:
```
mingw32-make -f NumeRe.win.make -j TARGET_COMPILER_DIR=[COMPILER_ROOT_DIR] [TARGET]
```
For the setup with our compiler suite mentioned in the previous section, you want to write for the Profiling_x64 target (note the trailing backslash in the compiler root directory):
```
mingw32-make -f NumeRe.win.make -j TARGET_COMPILER_DIR=C:\TDM-GCC-64\ profiling_x64
```

### Dependencies and requirements for the really hard way
**Note** that there are some additional requirements and dependencies to resolve before building this way:
- Have all libraries integrated within your compiler helps: `./include -> ./include`, `./bin -> ./bin` and `./lib -> ./lib`. If your setup looks different, you'll have to supply custom values for the `inc`, `bin` and `lib` build variables
- Exception: wxWidgets v3.0.2 is expected at `COMPILER-ROOT-DIR/wxWidgets-3.0.2`. You can change that by supplying another value for the `wx` build variable
- Have the following additional libraries ready (either self-built or usable by your compiler, take a look in the `THIRD_PARTY.licenses` file for links):
  - `libmgl.dll`: MathGL v8.0.1, with additional dependencies `libpng16.dll`, `libjpeg-8.dll`, `libzlib.dll`. Pre-Built variants have further dependencies like HDF5
  - `libgsl.dll`: GNU Scientific Library v2.7.0
  - Boost libraries: (static libraries) v1.82.0
  - Eigen libraries: (header-only) v3.3.0
  - `libcurl.dll`: cURL v8.1.2 or later
  - `noise.dll`: LibNoise v1.0.0
  - `fast_float`: header only, v4.0.0
  - `sqlite3.dll`: SQLite v3.47.0 or later
  - `libmariadb.dll`: MariaDB v3.4.1 or later
  - `libjsoncpp.dll`: JsonCPP v1.9.6
  - `libgomp***.dll`: any current version of the OpenMP library
  - If you still face issues: probably other libraries, which might have been added later, see `THIRD_PARTY.licenses` and the next section

## Missing or updated libraries
Sometimes, we will add or update libraries, which are not mirrored in the online available compiler suite (wo do not update that very often). In this case, you'll have to build that on your own. We're mostly using only libraries, which can be build with cmake, so if you have cmake and a bit of patience, you'll be able to do that by yourself.

If you face this issue, you'll most likely have missing symbols, includes or linker errors. Googling them might be helpful. If they start with the `wx` prefix, then they are related to an update of a wxWidgets library. Why is that important? We've patched some of them, to resolve problems or give us better control.

### Re-building wxWidgets
If you experience problems with wxWidgets, you might want to rebuild it. We have an NumeRe-Script in the repository `build_wxwidgets.nscr`, which will automatically apply all the necessary patches and rebuild wxWidgets (that will take some minutes). This is mostly intended for the "easy" building setup, but you might be able to change some sections of the script to cope with your specific setup. You might also need to [change the called makefile](https://wiki.wxwidgets.org/Compiling_wxWidgets_with_MinGW) within the script.

### Building a new library with cmake
Of course, we do not explain how to build a lib with cmake. This is just a coarse explanation of what we're more or less doing:
1. Open the cmake GUI application, select the library repo and the building folder
2. Configure the build setup with either a Code::Blocks project or your selected setup. That will take a bit of time
3. Try to fill as many dependencies as possible
4. Generate your Code::Blocks project or the selected makefiles
5. Build the library with the generated project/makefile
6. Integrate the library into the compiler: `./include -> ./include`, `./bin -> ./bin` and `./lib -> ./lib`
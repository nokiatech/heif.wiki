# Build Guide:

## Pre-requisites:
  - CMake and make
  - (Windows) MSVS 2015, MSVS 2017 or MinGW compilation toolchain installed and PATH is properly set.
  - Doxygen(optionally for documentation generation)
  - HEIF Source Code repository is cloned to heif/ directory:
**(from command line/terminal, just type in (with no quotations):
"git clone https://github.com/nokiatech/heif.git")**

## Compiling under Linux Environment
In order to build HEIF Writer and Reader Library apply the following commands:
>
    cd heif/build
    cmake ../srcs
    make


The output executables are under build\bin and libraries are under build\lib.

Note that you can provide additional CMake flags for default path and installation path. If they are not provided, default values (based on your Linux distro) applies.

### Optional: Generating the documentation:
After the above-listed steps, issue the following commands:
>
    make doc                           # Generate both Doxygen documentation
    links Docs/doxygen_html/index.html # Optional: open generated Doxygen documentation index with Links web browser (press Ctrl-c to exit)


## Compiling under Windows Environment
In order to build HEIF Writer and Reader Library using the MSVS, apply the following commands:
>
    cd heif
    mkdir build
    cd build
    cmake ..\srcs -G "Visual Studio 15 2017 Win64"
    cmake --build . --target ALL_BUILD --config Release
    

The output executables are under heif\build\bin and libraries are under heif\build\lib
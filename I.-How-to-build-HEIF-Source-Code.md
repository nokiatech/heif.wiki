# Build Guide:

## Pre-requisites:
  - CMake and make 
  - (Windows) MinGW compilation toolchain installed and PATH is properly set.
  - Doxygen(for documentation generation)
  - HEIF Source Code repository is cloned to heif/ directory:    
**(from command line/terminal, just type in (with no quotations): 
"git clone https://github.com/nokiatech/heif.git")**

## Compiling under Linux Environment
In order to build HEIF Writer and Reader Library apply the following commands:
>
    cd heif
    mkdir build
    cd build
    cmake ..
    make


The output executables are under \Bins and libraries are under their specific directories under \Srcs directory.

Note that you can provide additional CMake flags for default path and installation path. If they are not provided, default values (based on your Linux distro) applies.	

### Optional: Generating the documentation:
After the above-listed steps, issue the following commands:
>
    make doc                           # Generate both Doxygen documentation
    links Docs/doxygen_html/index.html # Optional: open generated Doxygen documentation index with Links web browser (press Ctrl-c to exit)


## Compiling under Windows Environment
In order to build HEIF Writer and Reader Library using the MinGW Toolchain, apply the following commands:
>
    cd heif
    mkdir build
    cd build
    cmake .. -G "MinGW Makefiles"
    mingw32-make


The output executables are under \Bins and libraries are under their specific directories under \Srcs directory.

### Optional: Generating the documentation:
After the above-listed steps, issue the following commands:
>
    mingw32-make doc                           # Generate both Doxygen documentation
    links Docs/doxygen_html/index.html # Optional: open generated Doxygen documentation index with Links web browser (press Ctrl-c to exit)
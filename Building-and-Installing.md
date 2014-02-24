### Clang/SPIR Generator
Oclgrind requires a SPIR-capable version of Clang is available on the system. The Khronos workgroup group has created a [patched version of Clang 3.2 that can generate SPIR](https://github.com/KhronosGroup/SPIR), and this is the recommended version to use with Oclgrind (some SPIR functionality is now available in the LLVM trunk, but this has not yet been extensively tested with Oclgrind). Follow the instructions in the ```README.md``` file to build the Clang/SPIR generator. For best performance, it is recommended to build Clang for release mode, using ```CMAKE_BUILD_TYPE=RelWithDebInfo```.

### Building Oclgrind
If you are building Oclgrind directly from the Git repository, run ```autoreconf -i``` to generate the necessary autotools files.

Run ```./configure``` to generate the Makefile, optionally using ```--prefix=PATH``` to specify the target installation directory. If you don't have the Clang/SPIR generator includes and libraries on your
search path, you should specify the location of the generator using the ```--with-spir=PATH```option. For example:

    ./configure --prefix=$PWD/build/ --with-spir=PATH/TO/CLANG/SPIR/BUILD

Next, build and install with make:

    make install

### Post-Install
TODO
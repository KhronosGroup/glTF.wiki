**converter is catching up with the SPEC evolving quickly. [issues](https://github.com/KhronosGroup/glTF/issues/).**  

To satisfy GL APIs constraints, the provided tool named COLLADA2GLTF performs the following transformations:
(Most of these are work in progress)
* Unify index buffers with unique indices for all vertex attributes. (Known as "deindexing")
* Split meshes into buffers that do not exceed 65535 indices to satisfy the WebGL's maximum index size of UNSIGNED_SHORT 
* Generate default GLSL shaders from the COLLADA materials.
* [Normalize the "Up" axis.](https://github.com/KhronosGroup/glTF/issues/22) TBD
* [Flatten scenes](https://github.com/KhronosGroup/glTF/issues/20) TBD
* [Interleave vertex attributes](https://github.com/KhronosGroup/glTF/issues/21) TBD

Watch the GitHub issues tracker for updates on the status of these features.

## Converter build instructions

#### Clone repository & submodules 
```
git clone --recurse-submodules https://github.com/KhronosGroup/glTF.git
```
##### Windows

* Install [CMake](http://cmake.org/cmake/resources/software.html)
* `cd glTF/converter/collada2gltf`
* `cmake CMakeLists.txt`

open `COLLADA2GLTF.sln` and build the default startup project, `ALL_BUILD`.

##### Mac OSX

* some packages are required.They can be easily installed using a terminal with [brew](http://mxcl.github.com/homebrew/) type:
 * ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
 * brew install cmake
 * brew install pkgconfig
 * brew install pcre
 * brew install libpng (*)
* `cd glTF/converter/COLLADA2GLTF`
* `cmake -G Xcode`

> (*) it has been reported issues to find PNG package, work-around is to:
> * download install from [libpng](http://www.libpng.org/pub/png/libpng.html)
> * ./configure
> * make check
> * sudo make install

open `COLLADA2GLTF.xcodeproj` and build, or if you installed xcode command line tools you can also build in the terminal: `xcodebuild -target collada2gltf`

##### Linux

> cmake 2.8.9+ required

* `cmake .`
* `make`

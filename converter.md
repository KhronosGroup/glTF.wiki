**converter is catching up with the SPEC evolving quickly. [issues](https://github.com/KhronosGroup/glTF/issues/).**  

To satisfy GL APIs constraints, the provided tool named COLLADA2GLTF performs the following transformations:
(Most of these are work in progress)
* Unify index buffers with unique indices for all vertex attributes. (Known as "deindexing")
* Split meshes into buffers that do not exceed 65535 indices to satisfy the WebGL's maximum index size of UNSIGNED_SHORT 
* Generate default GLSL shaders from the COLLADA materials.
* [Normalize the "Up" axis.](https://github.com/KhronosGroup/glTF/issues/22) TBD
* [Flatten scenes](https://github.com/KhronosGroup/glTF/issues/20) TBD
* [Interleave vertex attributes](https://github.com/KhronosGroup/glTF/issues/21) TBD

Using an external binary blob has several advantages:
 
- The JSON format references the buffers as opaque typed arrays.
- The binary format provides opportunities for better data compression.

Watch the GitHub issues tracker for updates on the status of these features.

#### Common setup 
```
git clone https://github.com/KhronosGroup/glTF.git
cd glTF
git submodule update --init --recursive
```

## Converter build instructions

##### Windows

* Install [CMake](http://cmake.org/cmake/resources/software.html)
* `cd glTF/converter/collada2gltf`
* `cmake CMakeLists.txt`

open `COLLADA2GLTF.sln` , select "COLLADA2GLTF" as startup project and build.

##### Mac OSX

* some packages are required.They can be easily installed using a terminal with [brew](http://mxcl.github.com/homebrew/) type:
 * ruby <(curl -fsSkL raw.github.com/mxcl/homebrew/go)
 * brew install cmake
 * brew install pkgconfig
 * brew install pcre
 * brew install libpng
* `cd glTF/converter/collada2gltf`
* `cmake -G Xcode`

open `COLLADA2GLTF.xcodeproj` and build, or if you installed xcode command line tools you can also build in the terminal: `xcodebuild -target collada2gltf`
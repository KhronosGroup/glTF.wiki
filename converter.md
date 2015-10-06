**Specification is catching up with the converter evolving quickly. [issues](https://github.com/KhronosGroup/glTF/issues/).**  

To satisfy GL APIs constraints, the provided tool named COLLADA2GLTF performs the following transformations:
(Most of these are work in progress)
* Unify index buffers with unique indices for all vertex attributes. (Known as "deindexing")
* Split meshes into buffers that do not exceed 65535 indices to satisfy the WebGL's maximum index size of UNSIGNED_SHORT 
* Generate default GLSL shaders from the COLLADA materials.
* Normalize the "Up" to always be the Y axis.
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
* `cd glTF/converter/COLLADA2GLTF`
* `cmake CMakeLists.txt`

open `COLLADA2GLTF.sln` and build the default startup project, `ALL_BUILD`.

##### Mac OSX
* first you need to have installed Xcode, e.g. via App Store
* some dependency packages are required. They can be easily installed using a terminal with [brew](http://mxcl.github.com/homebrew/):
  * If you don't have brew already: `ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"`
  * `brew install cmake pkgconfig pcre libpng` (*)
* `cd glTF/converter/COLLADA2GLTF`
* `cmake -G Xcode`

> (*) it has been reported issues to find PNG package, work-around is to:
> * download install from [libpng](http://www.libpng.org/pub/png/libpng.html) (get the *.tar.gz version)
> ```
> ./configure
> make check
> sudo make install
> ```

open `COLLADA2GLTF.xcodeproj` and build, or if you installed xcode command line tools you can also build in the terminal: `xcodebuild -target collada2gltf`

##### Linux

> cmake 2.8.9+ required

* `cd glTF/converter/COLLADA2GLTF`
* `cmake .`
* `make`

Recent changes requires having C++11 enabled, thus GCC 4.7 must be installed.
As an example, for Unbuntu please check [this](http://askubuntu.com/questions/113291/how-do-i-install-gcc-4-7) and [this]( http://charette.no-ip.com:81/programming/2011-12-24_GCCv47/)

> Depending on your distribution you may have to install some libs.  
> As an exemple, here are the dependencies reported by ldd on Unbuntu 12.04  
> * linux-vdso.so.1 =>  (0x00007fffa81fe000)  
> * libpng12.so.0 => /lib/x86_64-linux-gnu/libpng12.so.0 (0x00007f72580b7000)  
> * librt.so.1 => /lib/x86_64-linux-gnu/librt.so.1 (0x00007f7257eaf000)  
> * libxml2.so.2 => /usr/lib/x86_64-linux-gnu/libxml2.so.2 (0x00007f7257b52000)  
> * libpcre.so.3 => /lib/x86_64-linux-gnu/libpcre.so.3 (0x00007f7257915000)  
> * libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007f7257615000)  
> * libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f7257318000)  
> * libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007f7257102000)  
> * libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f7256d42000)  
> * libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f7256b24000)  
> * libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007f725690d000)  
> * libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007f7256709000)  
> * /lib64/ld-linux-x86-64.so.2 (0x00007f72582e7000)  

## Limitations
See [Converter Limitations](converter-limitations)

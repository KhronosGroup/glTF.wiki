## What is Open3DGC
[Open3DGC](https://github.com/amd/rest3d/tree/master/server/o3dgc) is an open source library (MIT license), which provides an efficient implementation of MPEG 3D Graphics Codecs. Open3DGC encoders are implemented in C++ for fast server side or offline compression. Decoders are implemented in both javascript and C++ to target mobile and web applications.

## What codecs are supported?
Open3DGC provides codecs for:
* 3D meshes with multiple attributes (e.g., positions, normals, texture coordinates, animation weights and joint IDs).
* Bone-based animations.
* Morphing (coming soon).

## How efficient is it?

### Evaluated codecs
* Gzip (default  level=6)
* OpenCTM (default settings)
* Open3DGC and Webgl-loader
Positions on 14 bits
Normals and texCoords on 10 bits


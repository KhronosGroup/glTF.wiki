## What is Open3DGC?
The [Open3DGC](https://github.com/amd/rest3d/tree/master/server/o3dgc) library provides an efficient implementation (MIT license) of MPEG 3D Graphics Codecs. Open3DGC encoders are implemented in C++ for fast server side or offline compression. Decoders are implemented in both javascript and C++ to target mobile and web applications.

## Can I try Open3DGC?
You can use the following links to try Open3DGC in your Web browser: [Duck](http://khaledmammou.com/o3dgc/index.php?model=duck.s3d), [Hand](http://khaledmammou.com/o3dgc/index.php?model=hand.s3d), [Ben](http://khaledmammou.com/o3dgc/index.php?model=ben.s3d), [Dance](http://khaledmammou.com/o3dgc/index.php?model=dance.s3d), [Dilo](http://khaledmammou.com/o3dgc/index.php?model=dilo.s3d), [Bunny](http://khaledmammou.com/o3dgc/index.php?model=bunny_normals.s3d), [Octopus](http://khaledmammou.com/o3dgc/index.php?model=octopus.s3d), [Troll](http://khaledmammou.com/o3dgc/index.php?model=troll.s3d), [Diable](http://khaledmammou.com/o3dgc/index.php?model=DIABLE_F.s3d)

[![Screenshot](https://raw.github.com/wiki/KhronosGroup/glTF/imgs/open3dgc/test.jpg)](http://khaledmammou.com/o3dgc/index.php?model=bunny_normals.s3d)

## What codecs are supported?
Open3DGC provides codecs for:
* 3D meshes with multiple attributes (e.g., positions, normals, texture coordinates, animation weights and joint IDs).
* Bone-based animations.
* Morphing (coming soon).

## How efficient is it?
Evaluation datasets
* CAD models: meshes with a high number of connected components and irregular sampling.
* Scanned models: dense and almost uniformly sampled meshes.
* MPEG data set: a wide variety of models (i.e., manifold, non-manifold, open/closed, arbitrary genus).

![Evaluation dataset](https://raw.github.com/wiki/KhronosGroup/glTF/imgs/open3dgc/testDataSet.jpg)

Evaluated codecs
* [Gzip](http://www.gzip.org/) with default settings (level=6)
* [OpenCTM](http://openctm.sourceforge.net/) with default settings
* [Webgl-loader](https://code.google.com/p/webgl-loader/) with 14 bits quantization for positions and 10 bits quantization for normals and texture coordinates
* [Open3DGC](https://github.com/amd/rest3d/tree/master/server/o3dgc) with 14 bits quantization for positions and 10 bits quantization for normals and texture coordinates

![Compression efficiency evaluation](https://raw.github.com/wiki/KhronosGroup/glTF/imgs/open3dgc/compression_perf.jpg)

## How fast is it?
* Javascript decoding speed

![Javascript Decoding Speed](https://raw.github.com/wiki/KhronosGroup/glTF/imgs/open3dgc/decoding_speed.jpg)
* C++ encoding speed: 2525K triangles per second (Intel i7-2600 CPU @ 3.4 GHz, Win7 x64, RAM 10 GB)
* C++ decoding speed: 3300K triangles per second (Intel i7-2600 CPU @ 3.4 GHz, Win7 x64, RAM 10 GB)

## What algorithms are implemented in Open3DGC?
* [Mesh compression overview](https://raw.github.com/wiki/KhronosGroup/glTF/pdfs/open3dgc/MeshCompression_Open3DGC3.pdf)
* [Mesh compression details](http://khaledmammou.com/AllPublications/casa2009.pdf)

## How to use Open3DGC in glTF?
Try out [glTF viewer](http://khaledmammou.com/gltf-webgl-viewer/) with Open3DGC compression

[![glTF Viewer](https://raw.github.com/wiki/KhronosGroup/glTF/imgs/open3dgc/glTFViewer.jpg)](http://khaledmammou.com/gltf-webgl-viewer/)
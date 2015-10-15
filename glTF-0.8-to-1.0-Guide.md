# glTF 0.8 to 1.0 Guide

The following major changes were made between glTF 0.8 to 1.0:

* `material` and `technique` were simplified, [#419](https://github.com/KhronosGroup/glTF/issues/419)
   * `technique.pass.details` was removed.  Use the KHR_materials_common extension, [#424](https://github.com/KhronosGroup/glTF/issues/424)
* `node.rotation` is now a unit quaternion with the order `(x, y, z, w)`, [#144](https://github.com/KhronosGroup/glTF/issues/144)
   * When `node.rotation` is targeted for animation, spherical linear interpolation (slerp) should be used, [#156](https://github.com/KhronosGroup/glTF/issues/156)
* `node.instanceSkin` was removed.  Its properties are now directly on `node`, [#255](https://github.com/KhronosGroup/glTF/issues/255)
* `mesh.primitive.primitive` was renamed to `mesh.primitive.mode`, [#341](https://github.com/KhronosGroup/glTF/issues/341)
* `mesh.primitive.indices` are now optional, [#60](https://github.com/KhronosGroup/glTF/issues/60)
* `technique.parameter.source` we renamed to `technique.parameter.node` (this was in 0.8 schema, but not the converter), [#239](https://github.com/KhronosGroup/glTF/issues/239)
* `allExtensions` was renamed to `extensionsUsed`, [#404](https://github.com/KhronosGroup/glTF/issues/404)
* `asset.profile` was changed from a string to an object with `api` and `version` string properties, [#325](https://github.com/KhronosGroup/glTF/issues/325)
* The CESIUM_binary_glTF extension was replaced with KHR_binary_glTF, [#400](https://github.com/KhronosGroup/glTF/issues/400) and [#413](https://github.com/KhronosGroup/glTF/issues/413)

For more on glTF 0.8, see the [glTF 0.8 spec and schema](https://github.com/KhronosGroup/glTF/tree/v0.8/specification)
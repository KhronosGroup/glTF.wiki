# Converter Limitations
### Propagating IDs from COLLADA
* Animations are combined if they target the same node, so IDs are generated. Sampler IDs however are propagated.
* Due to bug/missing feature in OpenCOLLADA scene IDs can't be propagated.
## Getting Started

Blender Add-on with extra tools for mesh and object manipulation.

### Operators

3D View / Object Mode:

* **Link materials directly to the object**

    First select objects and then `Object` > `Make Links` > `Link materials directly to the object`

    Links all the materials currently linked to the object's Mesh data directly
    to the Object data-block.

    Blender keeps track of which material was linked to the object and which
    to the mesh for the given material index (slot). Changing link type will
    make corresponding material assigned to the slot.
    For example, if slot link is set to Object and material is linked and then
    link type is changed to Mesh, but no material is linked to mesh for
    the given slot index (i.e. is is None), then executing this operator will
    restore slot link type back to Object, but will not unlink the material
    which was previously linked to the object for the given slot index.

* **Rename all Mesh Data to match linked Object name**

    `Object` > `Rename all Mesh Data to match linked Object name`

    Rename each Mesh data-block linked to a single object with mismatched
    name to match the linked object's name.

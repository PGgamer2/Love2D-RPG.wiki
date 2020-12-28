Level creation and management using bump.

Some of the functions were inspired from [kikito](https://love2d.org/forums/viewtopic.php?f=4&t=78729&p=173524#p173524).

| Function  | Description |
| --- | --- |
| [addBlock (id, x, y, w, h, drawable, layer, collidable, execOnInteract)](#addblock-id-x-y-w-h-drawable-layer-collidable-execoninteract)  | Add object to the current level. |
| [updateBlock (id, x, y, w, h, drawable, layer, collidable, execOnInteract)](#updateblock-id-x-y-w-h-drawable-layer-collidable-execoninteract)  | Modify object by ID. |
| [moveBlock (id, goalx, goaly)](#moveblock-id-goalx-goaly)  | Move object by ID. |
| [removeBlock (id)](#removeblock-id)  | Remove object by ID. |
| [drawBlocks (layer)](#drawblocks-layer)  | Draw every object of the level. |
| [searchByID (id)](#searchbyid-id)  | Search level object by ID. |
| [LoadLevel (lvl)](#loadlevel-lvl)  | Load levels from lua files. |

### addBlock (id, x, y, w, h, drawable, layer, collidable, execOnInteract)
*Add object to the current level.*

### updateBlock (id, x, y, w, h, drawable, layer, collidable, execOnInteract)
*Modify object by ID.*

### moveBlock (id, goalx, goaly)
*Move object by ID.*

### removeBlock (id)
*Remove object by ID.*

### drawBlocks (layer)
*Draw every object of the level. Put this inside love.draw()*

### searchByID (id)
*Search level object by ID.*

### LoadLevel (lvl)
*Load levels from lua files. Inside the level file put a load() and an update(dt) function*


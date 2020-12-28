| Function  | Description |
| --- | --- |
| [hasValue (tab, val)](#hasvalue-tab-val)  | Check if table has value. |
| [cropImage (imgpath, cropX, cropY, cropWidth, cropHeight)](#cropimage-imgpath-cropx-cropy-cropwidth-cropheight)  | Crop images. |
| [addBlock (id, x, y, w, h, drawable, layer, collidable, execOnInteract)](#addblock-id-x-y-w-h-drawable-layer-collidable-execoninteract)  | Add object to the current level. |
| [updateBlock (id, x, y, w, h, drawable, layer, collidable, execOnInteract)](#updateblock-id-x-y-w-h-drawable-layer-collidable-execoninteract)  | Modify object by ID. |
| [moveBlock (id, goalx, goaly)](#moveblock-id-goalx-goaly)  | Move object by ID. |
| [removeBlock (id)](#removeblock-id)  | Remove object by ID. |
| [drawBlocks (layer)](#drawblocks-layer)  | Draw every object of the level. |
| [searchByID (id)](#searchbyid-id)  | Search level object by ID. |
| [SetPlayerDefaultSettings ()](#setplayerdefaultsettings-)  | Set player settings to the default ones. |
| [LoadLevel (lvl)](#loadlevel-lvl)  | Load levels from lua files. |

### hasValue (tab, val)
*Check if table has value.*

### cropImage (imgpath, cropX, cropY, cropWidth, cropHeight)
*Crop images. I'm using this instead of Love2D quads.*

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

### SetPlayerDefaultSettings ()
*Set player settings to the default ones.*

The player will be: 
 * Able to move
 * Able to interact
 * Able to open the inventory
 * Able to open the menu
 * Visible

### LoadLevel (lvl)
*Load levels from lua files. Inside the level file put a load() and an update(dt) function*


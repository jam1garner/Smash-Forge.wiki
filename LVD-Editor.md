The LVD Editor is used to edit Stage data, such as collisions, spawn points, camera boundaries, and death boundaries. These are stored in a single .lvd file, which is located in a stage's "param" folder.

## The Editor

The LVD Editor is located in the tab labelled "Level Editor" at the bottom of the rightmost sidebar. The entry list for the LVD is located at the bottom of the leftmost sidebar, labelled "LVDList". To add an entry, simply click "Edit" at the top of the window, then "Add LVD Entry", and finally select an entry to add.

## Collisions

### Parameters

**Name -** The name of the collision  
**Start Position -** A point of origin for the collision, check the box if the point will be used  
**Rig Collision -** Whether or not the collision is connected to a bone  
**flag3 -**  
**Drop Through -** Determines whether or not a player can tap down to drop through the collision  
**Bone to Rig to -** The bone the collision is attached to  

### Vertices

One corner of a collision, they connect to each other automatically. They can be created with the **+** button, and can be removed with the **-** button. Their X and Y coordinates specify where they are placed in the stage.

### Lines

Created when two vertices connect to each other.

**Passthrough Angle -** The angle at which an object can travel through the collision. Usually are perpendicular to the Line they are assigned to.  
**Physics Material -** Specifies what sound will be played when interacted with with the exception of "Hurt", which damages players  
**Left Ledge -** Allows the leftmost vertex of the line to be grabbed  
**Right Ledge -** Allows the rightmost vertex of the line to be grabbed  
**No Wall Jump -** Disables the ability for players to perform a Wall Jump on the Line

### Passthrough Angle Values

* **45 to 135:** Floor (Blue)
* **136 to 224:** Left Wall (Green)
* **225 to 315:** Ceiling (Red)
* **316 to 44:** Right Wall (Green)

## Spawns

Where players are spawned in at the beginning of a match. 4 to 8 Spawns can be created for one LVD. The naming for them is as follows:

**Name 1:** SPAWN\_00\_P0X  
**Name 2:** 00\_P0X

"X" is the player number, ranging from 1 to 8. You can use the X and Y wheels to adjust the position of the Respawns.

## Respawns

Where a player's Repsawn Platform stops moving after they die. You must have 1 Respawn for each Spawn. The naming for Respawns is as follows:

**Name 1:** RESPAWN\_00\_P0X  
**Name 2:** 00\_P0X

"X" is the player number, ranging from 1 to 8. You can use the X and Y wheels to adjust the position of the Respawns.

## Camera Bounds

The boundaries of where the edge of the camera will go. Each edge of the boundary will visually create a square around the stage. Outside the camera bounds, players will take a small amount of damage each second.

**X+ -** The boundary in the positive X direction, to the right of the stage  
**X- -** The boundary in the negative X direction, to the left of the stage  
**Y+ -** The boundary in the positive Y direction, above the stage  
**Y- -** The boundary in the negative Y direction, underneath the stage

## Death Boundaries

The boundaries of where players will die if they cross them. It is generally a good practice to make these around 50 units away from the Camera Boundaries.

**X+ -** The boundary in the positive X direction, to the right of the stage  
**X- -** The boundary in the negative X direction, to the left of the stage  
**Y+ -** The boundary in the positive Y direction, above the stage  
**Y- -** The boundary in the negative Y direction, underneath the stage

## Item Spawners

The areas where Items will be spawned in. Each entry has Sections that are further divided into Vertices. The area between the Vertices is where Items will be spawned periodically.

### Sections

These can be created using the **+** button and can be removed with the **-** button. You must have one selected to edit its Vertices

### Vertices

These can be created using the **+** button and can be removed with the **-** button. They can be moved using the X and Y boxes.

## General Points

Used to mark the placement of certain actions within the stage. They must exist in order for the actions to work properly. They must all be named:

GeneralPoint3D\_\_tag\_\_\_0000\_Kir

### General Point Names

**\_tag\_\_\_0000\_KirifudaPikmin -** Olimar Final Smash; Point where the ship spawns  
**\_tag\_\_\_0000\_KirifudaIke1 -** Location of any action that takes a player above the stage to unleash a barrage of hits before slamming downwards  
**\_tag\_\_\_0000\_KirifudaNess -** Ness and Lucas Final Smash, Point where PK Starstorm projectiles originate from

## General Shapes

## Hurtboxes

## Enemy Spawners
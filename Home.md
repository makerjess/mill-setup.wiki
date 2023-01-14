# Open SCAD Milling Setup Fixtures Wiki

## Angle Gauge Block 
The angle gauge block is generated in Open SCAD by generating two cube structures.  

### Base Cube
The first structure is the base and defines the footprint for the gauge block.  The parameters are defined as
* Height - Base block height
* Length - Base block length
* Width  - Base block thickness

### Angle Cube
The second cube is used in Open SCAD to "cut" the angle into the base block.  The cube is the same size as the base cube.  The parameters are defined as
* Shoulder Width - Width of the shoulder
* Step Height - The distance above the base to start the angle.

### Shoulder
If a shoulder is needed at the base of the angle, to prevent parts from sliding off the gauge block, set the shoulder width to a non-zero value.  If just an angle block is needed, set the shoulder width to zero.

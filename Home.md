# Open SCAD Milling Setup Fixtures Wiki

***
## Angle Gauge Block 
The angle gauge block is generated in Open SCAD by generating two cube structures and taking the difference.  

![angle_jig](https://user-images.githubusercontent.com/122682735/212776804-30fd1a17-dd57-4a86-a829-815880e513c2.png)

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

***
## Small toe clamp
The small toe clamp is similar to those used by Joe Piezinski (Joe Pie on Youtube).  


![toe_clamp](https://user-images.githubusercontent.com/122682735/212776967-023d874a-fe47-490e-be3b-d3caf2873a9e.png)

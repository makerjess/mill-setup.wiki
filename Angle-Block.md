# Angle Blocks

## Angle block with shoulder

![angle_jig](https://user-images.githubusercontent.com/122682735/216775238-ecea389f-a567-49c2-ab9a-7cd780721618.png)


## Basic Angle Block


![angle_jig_10_flat](https://user-images.githubusercontent.com/122682735/216775175-649fcf7e-7352-4ed4-985a-491d24d359c3.png)

# How the code works
## Base Cube
The first structure is the base and defines the footprint for the gauge block.  The parameters are defined as
* Height - Base block height
* Length - Base block length
* Width  - Base block thickness

## Angle Cube
The second cube is used in Open SCAD to "cut" the angle into the base block.  The cube is the same size as the base cube.  The parameters are defined as
* Shoulder Width - Width of the shoulder
* Step Height - The distance above the base to start the angle.

## Shoulder
If a shoulder is needed at the base of the angle, to prevent parts from sliding off the gauge block, set the shoulder width to a non-zero value.  If just an angle block is needed, set the shoulder width to zero.

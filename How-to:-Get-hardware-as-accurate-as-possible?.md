## How-to get the bed hardware wise as accurate as possible?

* Tools you gonna need
  * Calipers
  * Square tool
  * Metal rules (optional)

If you are in the assembly process take the time to measure the dimensions of the bed spacers:
* MK42 bed which is used on the Prusa i3 MK2/s
  * Use the depth measuring part of the calipers and measure the distance of all spacers to the PCB they should be identical. There are several Prusa forum and Facebook groups posts that some weren't that equal. You can try to shim all to the same length. Few users reported that the washers had different dimensions and removed them.
* MK52 bed which is used on Prusa i3 MK2.5 and MK3
  * Measure all 6x6x3t spacers with the calipers

You want to get the bed as perpendicular as possible in x,y,z but at the same time you also should try to get the bed as leveled as possible.

After having the printer perpendicular with a low skewed degrees value and xyz calibrated is the time to get the bed hardware wise as leveled as possible.

Before you try to do anything with the bed check the y-rods are leveled
  * Measure at all 4 corners the distance of the y-rods to the
     * threaded rod on MK2/s and MK2.5
     * extrusion on MK3
     * flat surface the printer stands on on the MK2/s and MK2.5

Now we can start with the bed leveling
* Measure the distance from the y-carriage to PCB at all point where the it is screwed to
  * double check that all screws are tightened the same and there no spaces between bed and spacers
  * you can shim the spacers if needed (but try to keep all the same)
  * if there is a significant difference at some places you can try to put precision shim washers between
* Connect your printer via USB and connect it to Pronterface
  * Do a z-calibration
  * Use G1 X20 Y0 Z100 to move the x-axis and extruder
  * Measure from the top x-rod to the bed, while the depth measure part touches both x-rods, on the left, center, and right
  * Move bed with G1 Y95 and measure again like before
  * Move bed with G1 Y180 and measure again

### Example of measurements:

|        |        | Left   | Center | Right  |        |
|--------|--------|--------|--------|--------|--------|
|        |        |        |        |        |        |
|  Rear  |        | 131.15 | 131.57 | 131.82 |        |
| Middle |        | 131.13 | 131.33 | 131.37 |        |
| Front  |        | 131.27 | 131.33 | 131.05 |        |

We can use these values to find potential spots to investigate by [visualize](http://lokspace.eu/3d-printer-auto-bed-leveling-mesh-visualizer/) it
![Measured Bed](https://github.com/3d-gussner/Prusa-Firmware/blob/MK3-private_build/Images/Hyperfine_Bed_Leveling/Measured-bed.png)

Here you can see that the back right corner is quiet high compared to the center. By subtracting the center value from the others you can see how much it differs:

|        |        | Left   | Center | Right  |        |
|--------|--------|--------|--------|--------|--------|
|        |  -0.18 |        |   0.24 |        |   0.49 |
|  Rear  |        | 131.15 | 131.57 | 131.82 |        |
| Middle |  -0.20 | 131.13 | 131.33 | 131.37 |   0.04 |
| Front  |        | 131.27 | 131.33 | 131.05 |        |
|        |  -0.06 |        |   0.00 |        |  -0.28 |

As we should be able to use precision shim washers or shim the spacers to +-0.10 try to fix the spacers/washers/screws at least with an value above/below +-0.20.
In this case
* With a MK42 heated bed (Prusa i3 MK2/s) Rear/Right and Front/Right (as it has 6 spacers, 4 in the corners and 2 in the center
* With a MK52 heated bed (Prusa i3 MK2.5 and MK3) Middle/Left, Rear/Center, Rear/Right and Front/Right (as it has 9 spacers)

### All the credit for the Hyperfine bed tuning goes to @Jeff-Jordan or [JeffJordan](https://shop.prusa3d.com/forum/memberlist.php?mode=viewprofile&u=7696) and [PJR](https://shop.prusa3d.com/forum/memberlist.php?mode=viewprofile&u=115) who are incredible active, innovative, helpful and nice persons and can be found quite often in the [Prusa forums](https://shop.prusa3d.com/forum/) !!! Also a big THANKS to @robrps who ported this idea to github!
- If you have any issues/problems with my modifications please let me know via the [issues](https://github.com/3d-gussner/Prusa-Firmware/issues) section.
- If you have questions or problems with Hyperfine bed tuning please use the Prusa Forum Topic [Hyperfine bed leveling?](https://shop.prusa3d.com/forum/prusa-i3-kit-building-calibrating-first-print-main-f6/hyperfine-bed-leveling--t4330.html)

The Hyperfine Bed leveling/correction is an advanced 'Bed level correct' version of the original Prusa code, which allows to manually adjust Left/Right/Front/Rear bed heights. Next to the default Left/Right/Front/Rear it now allows to adjust the four corner points FrontLeft/FrontRight/RearRight/RearLeft.
Best explanation can be found here by JeffJordan https://shop.prusa3d.com/forum/prusa-i3-kit-building-calibrating-first-print-main-f6/hyperfine-bed-leveling--t4330-s110.html#p41311

![hyperfine bed leveling jeffjordan](https://user-images.githubusercontent.com/25530011/31574785-b5060a88-b0d6-11e7-87b9-a76ed8875e3a.jpg)


**If you use different material here my [Hyperfine_Calibration.STL](https://github.com/3d-gussner/Prusa-Firmware/releases/download/v3.1.0-001-HFM/Hyperfine_Calibration.zip) files.**
To slice them them correctly in Slic3rPE you need:
- Add... 'center_HyperCal.stl'
- Double click on HyperCal.stl
- Load part... and choose all other stl files from a_HyperCal.stl to h_HyperCal.stl or just one for the corner you need.
You also can slice these with PrusaControl:
- Go to 'File' and 'Import multipart model file'
- Choose all files

**Helpful Hyperfine Bed Leveling commands:**
- G80 = Meshbed leveling
- G81 = This will report out the interpolated Z values for a 7 x 7 array that composes the mesh bed. It needs G80 run before

Advanced gcodes:
- M45 V20 = Run XYZ-Calibration in verbose mode and lot of information
- G80 V20 = Run Meshbed leveling in verbose mode and lot of information
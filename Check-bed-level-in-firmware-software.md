# Check bed level in firmware/software
After having everything done hardware wise, let's get into the firmware/software part.

###  Tools/Software you gonna need
   * Computer/Single board computer connected 
     * via USB to controller board on MK2 / MK2.5 / MK3
     * via RPi connector on the EINSY board
     * via any other serial communication
   * Terminal to communicate with the printer
     * Pronterface which is included in the [Prusa Drivers](https://www.prusa3d.com/drivers/)
     * [Octoprint](https://octoprint.org/) great videos by [Chris Riley](https://www.youtube.com/watch?v=7Saa1HpLRoM&t=1s) and [Joe Mike Terranella](https://www.youtube.com/watch?v=vKmLAnb4KrA&list=PLGc0ilxmLZs8UwoQMdpOkYF4gZMMu_Qro)
     * [ESP3D](https://github.com/luc-github/ESP3D) great video by [Chris Riley](https://www.youtube.com/watch?v=pJGBRriNc9I)
     * any other software you may use where you can send g-code commands
   * Spreadsheet software
     * Excel (Microsoft/LibreOffice)
     * [Google spreadsheets](https://docs.google.com/spreadsheets)
   * Bed level visualizer
     * [Online bed level visualizer](http://lokspace.eu/3d-printer-auto-bed-leveling-mesh-visualizer/)
     * or if you have Octoprint the [Bed Level Visualizer-Plugin](https://plugins.octoprint.org/plugins/bedlevelvisualizer/)
       * [Read the instructions for your printer](https://github.com/jneilliii/OctoPrint-BedLevelVisualizer/)

### g-codes
| g-code  |parameters|function|  | 
|--------|--------|--------|--------|
|G80||Mesh bed leveling|no output|
|G80|V|Mesh bed leveling verbose mode low|output of z-probe values|
|G80|V10|Mesh bed leveling verbose mode medium|output of z-probe values with x/y coordinates|
|G80|V20|Mesh bed leveling verbose mode high|output of z-probe values with x/y coordinates and MESH_HOME_Z_SEARCH|
||||
|G81||Print mesh bed leveling status and bed profile||

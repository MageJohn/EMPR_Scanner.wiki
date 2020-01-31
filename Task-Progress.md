# X-Y-Z FUNCTIONALITY [20% OF GROUP PART]

## A1
_A scanning API should be written, to permit control of all three stepper motors._
_It should be possible to demonstrate its functionality by performing test_
_patterns as defined below,_

_• The stepper motors should be operated via the I2C ports provided,_
_• Care should be taken to ensure that microswitch end-stops prevent motor_
_overun and belt-strain at the edges of the scanning platform._
_• The X-Y functional test will include scan patterns:_
_• (a) A full-size circle_
_• (b) A square at the boundaries of the platform_
_• (c) You should be able to demonstrate that Z axis can be moved up and_
_down._
_• Tests should be selectable via a user interface on the MBED board._

Progress:


## A2
_The X-Y Platform should perform a boundary detection setup procedure, such_
_that the edges of the platform are determined automatically by stepping the_
_motors and monitoring the microswitches._
_• The platform will explore the edge boundaries_
_• The edge boundaries will be displayed on LCD at the end of the search._
_• Stepping resolution should be at least 16 distinct positions per X/Yaxis._

Progress:


## A3
'_Manual Move Mode,' : the user should be able to use the keypad or another_
_input device to move all three axes back and forth, whilst the position of each axis_
_is displayed on the LCD panel._
_• The user can move the x-y position using suitable inputs_
_• The Z-axis can be controlled to at least two positions (Up/Down)_
_• Response times should be fast enough for reasonable user interaction.OPTICAL SCANNING [20% OF GROUP PART]_

Progress:


**_________________________________________________**


# OPTICAL SCANNING [20% OF GROUP PART]

B1
A_ second manual move mode (Manual Scan Mode) will be implemented, which_
_displays the RGB values instead of XYZ positions during manual movements._
_• Operates as per A3 but readout shows RGB values on LCD._

Progress:


## B2
_Raster Scan Mode: your platform will scan the X-Y grid using a raster scan_
_pattern, and display the RGB data._
_• RGB data will be displayed on LCD during scanning_
_• RGB data will be sent to PC via USB (this needs to be able to be turned on_
_or off by the user)._
_• Note that you only have to show here that data is being sent. D1 deals with_
_what happens to the data later._

Progress:


## B3
_Color Search: Allows a point in an image of a certain colour specification to be_
_located._
_• A raster scan will be performed,_
_• The highest reading for R, G or B (as selected by user) will be located._
_• The head will move to that final position once it has been identified._
_For the demonstration you can scan a smaller region than the whole bed, a minimum_
_of 2x2 inches, if a full scan may take an inconveniently long time._

Progress:


**_________________________________________________**



# IMAGE RECOGNITION [40% OF GROUP PART]

## C1
_FLAGS OF THE WORLD:_
_Your solution must be capable of scanning a set of color flag cards and_
_recognising the identity of the relevant country to which that flag pertains._
_• Recognise at least 5 flags out of a set of 10_
_• Displays the country identity on LCD_
_• recognises a flag within 30 seconds._
_• There are many options here to gain extra marks. Fast detection algorithms_
_for instance, the range of flags detectable, the ability to deal with scale, and_
_so-on._

Progress:


**_________________________________________________**


# EXTERNAL PC FUNCTIONALITY [20% OF GROUP PART]

## D1
_PC DATA LOGGER_
_The PC will be able to receive RGB data from the mbed board, along withtracking of coordinate data._
_The way coordinates are tracked may vary, you can send X,Y for every_
_pixel, or use tags to indicate new line and number of pixels per line, for_
_example._
_You may choose not to transmit coordinates but track them on the PC._

Progress:


## D2
_PC Move and Measure:_
_The PC will be able to send commands to MBED to move axes, and then receive_
_a color data measurement from the new location._
_Minimum requirement is for a 16x16 grid resolution._
_Color data should be displayed as RGB values on the PC._

Progress:


## D3
_PC Imager_
_The PC will display an image of the scanned item on the screen._
_Data is read from the mbed board in whatever way you wish_
_Data is displayed by your PC code in a suitable visual format*._
_*If data is only viewable by creating a file (e.g. bmp) and then the user opening it_
_manually with a standard utility then some partial marks will still be available._

Progress:
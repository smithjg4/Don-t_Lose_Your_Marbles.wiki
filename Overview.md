# Don't Lose Your Marbles!! (DLYM)
Ryan Covington and Joshua Smith

5/8/2016

## What is DLYM?

DLYM is an interactive game which tests the users balancing act. The game drops a marble in a maze and challenges the user to tilt a gyroscope and therefore the maze to guide the marble to the end before the time runs out. A friendly buzzer audibly reminds you that the clock is running and will not stop for anyone.

![](https://github.com/smithjg4/Don-t_Lose_Your_Marbles/blob/master/Joshua_Smith/Dont_Lose_Your_Marbles.jpg)

## What does DLYM do?

The DLYM consists of a plastic maze suspended in a wooden box with a controller attached. When the right push button is pressed, a continuous servo motor spins to drop a marble into the maze and the timer begins. A buzzer plays music that intensifies when time is running low to urge the user to speed run the maze. LEDs blink in rhythm to add visual effects.

The maze is tilted by a standard servo. The gyroscope on a GY-80 module reads in tilt input from the user and translates it to the servo. Once the timer has run out, the servo flips the maze over and dumps out the marble if the user has not yet finished the maze. If the user does make it to the end of the maze, the marble will safely arrive at the front of the box before the maze flips over.

## How does DLYM work?

DLYM uses an Arduino Uno micro-controller to read the inputs and control outputs. The main input comes from a GY-80 module which includes a 3-axis accelerometer, 3-axis gyroscope, 3-axis magnetometer, thermometer, and barometer. Only the x-axis of the gyroscope was used in this project. Calibration occurs when the device first turns on and an initial x-axis value is read and stored. The values read in from the x-axis are then continuously compared to this initial value to calculate the appropriate tilt value. This tilt value is fed into the standard servo motor which has a 180 degree range of motion.

The push button is wired between ground and digital input pin 4. The pull-up resistor is engaged for this pin so that when the button is open, the pin will always read a HIGH signal. When the button is pressed, the pin instead reads a digital LOW and begins the game.

The potentiometer is wired in series with a 1k Ohm resistor between ground and 3.3 V. Analog input pin A0 is attached to the connection between the resistor and potentiometer , allowing it to read the voltage drop across the potentiometer. This voltage is read as an integer between 0 and 1024 which is scaled to control the amount of time used by the game.

The buzzer is wired in series with another potentiometer between ground and digital output pin 6. The potentiometer allows for volume control by varying its resistance and therefore the current that is allowed to flow through the buzzer. The buzzer is driven by a square wave from the Arduino that plays the song Crazy Train by cycling through frequencies in an integer array.

Four LEDs are included for visual effects. Each LED is wired in series with a 1k Ohm resistor between ground and a digital output pin from 7 to 10. The LEDs are played in a pattern found an integer array in time with the music.

A clock is implemented in the code to keep the songs and LED blinks in time. The clock pulses every ten milliseconds using the Arduino Uno's internal oscillator. The tone of the buzzer can then be changed by counting clock HIGH pulses and outputting new values at the appropriate time.

## What is in DLYM?
The components of DLYM are listed below:
* 1 Continuous Servo Motor - $7.50 [2]
* 1 Standard Servo Motor - $8.25 [3]
* 4 1000 Ohm Resistors - $0.40 [4]
* 2 Tactile Push Buttons - $1.63 [5]
* 2 Potentiometers -$1.78 [6]
* 1 Arduino Uno - $5.97 [7]
* Wires - $0.46 [8]
* 1 Breadboard - $4.00 [9]
* 4 LEDs - $0.84 [10]
* 1 Buzzer - $0.99 [11]
* 1 GY-80 3-Axis Gyroscope - $19.34 [12]
* 1 HDPE Plastic - $34.31 [13]
* 1 Wood Frame - $23.00

### Total Price - $108.47

## References
1.	"L3G4200D Tripple Axis Gyroscope + Arduino." Bildr.org. Bildr, 15 June 2011. Web. 02 May 2016. <http://bildr.org/2011/06/l3g4200d-arduino/>.

2.	"Continuous Rotation Micro Servo." Adafruit.com. Adafruit, 2016. Web. 08 May 2016. <https://www.adafruit.com/products/2442>.

3.	"Parallax Standard Servo 180 Degree Rotation." Amazon.com. Amazon, 2016. Web. 08 May 2016. <http://www.amazon.com/Parallax-Standard-Servo-Degree-Rotation/dp/B005T7BMZG?ie=UTF8&psc=1&redirect=true&ref_=oh_aui_detailpage_o00_s00>.

4.	"1/4W 1K OHM Resistor." Opentip.com. Opentip, 2016. Web. 01 May. 2016. <http://www.opentip.com/product_info.php?products_id=1886114>.

5.	"100pcs Tactile Push Button Switch Momentary Tact 6x6x5mm DIP Through Hole 4pin | EBay." EBay. EBay, 2016. Web. 03 Mar. 2016. <http://www.ebay.com/itm/like/261851293559?ul_noapp=true&chn=ps&lpid=82>.

6.	"Arduino UNO R3 Development Board Microcontroller." Newegg.com. New Egg, 2016. Web. 03 Mar. 2016. <http://www.newegg.com/Product/Product.aspx?Item=9SIA7BF2K19064&nm_mc=KNC-GoogleMKP-PC&cm_mmc=KNC-GoogleMKP-PC-_-pla-_-Gadgets-_-9SIA7BF2K19064&gclid=CLyhidmIpcsCFZNZhgoddX8OIg&gclsrc=aw.ds>.

7.	"920-0008-01 (per Piece) SchmartBoard | Mouser." Mouser.com. Mouser Electronics, 2016. Web. 03 Mar. 2016. <http://www.mouser.com/ProductDetail/SchmartBoard/920-0008-01-per-piece/?qs=A6MsUmktA0ybBJjOmChibA%3D%3D&gclid=CN-4qr6JpcsCFcNehgodr_YLqQ>.

8.	"Tiny Breadboard." Adafruit.com. Adafruit, n.d. Web. 03 Mar. 2016. <https://www.adafruit.com/products/65?gclid=CIiWnYeKpcsCFQ9Zhgod5dMJKw>.

9.	"B10K Linear Potentiometer (Breadboard Friendly)." OddWires.com. OddWires, 2016. Web. 01 May 2016. <http://www.oddwires.com/b10k-linear-potentiometer-breadboard-friendly/?gclid=CLLB7NzPucwCFQUFaQodoscNbg>.

10.	"Standard LEDs - Through Hole Blue Round LED." Mouser.com. Mouser Electronics, 2016. Web. 01 May 2016. <http://www.mouser.com/ProductDetail/Cree-Inc/C503B-BCS-CV0Z0461/?qs=UHyCXFkX5Ex3pZZMTHReQQ%3D%3D&gclid=CLLK673QucwCFQgxaQod6hoOGg>.

11.	"Piezo Transducer 85dB 5Vp-p." Jameco.com. Jameco Electronics, 2016. Web. 01 May 2016. <http://www.jameco.com/webapp/wcs/stores/servlet/ProductDisplay?storeId=10001&productId=2210968&catalogId=10001&langId=-1&CID=GOOG&gclid=CPidwabbucwCFYM2aQodck8NRA>.


12.	"GY-80 - Multi Sensor Board." Selfbuilt.net. Selfbuilt, n.d. Web. 01 May 2016. <http://selfbuilt.net/shop/gy-80-inertial-management-unit>.

13.	"Rigid HDPE Polyethylene." Mcmaster.com. McMaster-Carr, 2016. Web. 08 May 2016. <http://www.mcmaster.com/#8619k482/=12bvfps>.
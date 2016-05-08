# Don't Lose Your Marbles!! (DLYM)
Ryan Covington and Joshua Smith

5/8/2016

## What is DLYM?

DLYM is an interactive game which tests the users balancing act. The game drops a marble in a maze and challenges the user to tilt a gyroscope and therefore the maze to guide the marble to the end before the time runs out. A friendly buzzer audibly reminds you that the clock is running and will not stop for anyone.

## What does DLYM do?

The DLYM consists of a plastic maze suspended in a wooden box with a controller attached. When the right push button is pressed, a continuous servo motor spins to drop a marble into the maze and the timer begins. A buzzer plays music that intensifies when time is running low to urge the user to speed run the maze. LEDs blink in rhythm to add visual effects.

The maze is tilted by a standard servo. The gyroscope on a GY-80 module reads in tilt input from the user and translates it to the servo. Once the timer has run out, the servo flips the maze over and dumps out the marble if the user has not yet finished the maze. If the user does make it to the end of the maze, the marble will safely arrive at the front of the box before the maze flips over.

## How does DLYM work?

DLYM uses an Arduino Uno micro-controller to read the inputs and control outputs. The main input comes from a GY-80 module which includes a 3-axis accelerometer, 3-axis gyroscope, 3-axis magnetometer, thermometer, and barometer. Only the x-axis of the gyroscope was used in this project. Calibration occurs when the device first turns on and an initial x-axis value is read and stored. The values read in from the x-axis are then continuously compared to this initial value to calculate the appropriate tilt value. This tilt value is fed into the standard servo motor which has a 180 degree range of motion.

## What is in the DLYM?

## References

1.	"L3G4200D Tripple Axis Gyroscope + Arduino." Bildr.org. Bildr, 15 June 2011. Web. 02 May 2016. <http://bildr.org/2011/06/l3g4200d-arduino/>.
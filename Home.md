## Welcome to the Quadruped Project wiki!

![Client Photo](https://github.com/bonnette/Quadruped-Project/blob/master/photos/IMG_0948.jpg)<br/>

The project is a Bluetooth connected iPhone controlling an ESP32 12 DOF Quadruped robot.

Arduino (ESP32) code is modified from https://www.thingiverse.com/thing:3119066 "12 DOF Quad Robot"

The 3D printed body is a modification of this project https://www.thingiverse.com/thing:1009659 <br/><br/>
The iPhone "Controller" code is original (learned from a LinkedIn tutorial)<br/>

The 3D printed body was too small for the electronics. So I enlarged the body.
![Client Photo](https://github.com/bonnette/Quadruped-Project/blob/master/photos/IMG_0942.jpg)

Now the NodeMCU (ESP32) and the Buck converter and the 16 channel I2C servo driver all fit nicely inside the body.
I glued all of the components in with hot glue.
![Client Photo](https://github.com/bonnette/Quadruped-Project/blob/master/photos/IMG_0944.jpg)
The extra connector floating in mid air above the electronics, is used to disconnect the power from the
I2C servo driver so that I can program the ESP32.

Other modifications of the 3D printed items are the addition of servo horn capture squares and a cutout for the mini USB port on the ESP32.

![Client Photo](https://github.com/bonnette/Quadruped-Project/blob/master/photos/IMG_0946.jpg)
1. What's in the Box?
2. Install Software
3. Connect the Tympan to Arduino IDE
4. Try Some Examples
5. Try More Examples

_<p>Note: If you have the older version of Tympan (Rev D or E) please visit the page: [Getting Started with Tympan](https://github.com/Tympan/Docs/wiki/Getting-Started-with-Tympan)</p>_

------------------------------

# What's in the Box?
![Rev F Kit Crop](https://github.com/Tympan/Docs/assets/6284057/bc555892-c175-4c30-9c9d-433df174426d)




### You should have received:
- A 3D printed case which encloses:
	- Tympan Audio Board 
	- Modified Teensy 4.1 add-on programmed with the [BasicGain](https://github.com/Tympan/Tympan_Library/blob/main/examples/01-Basic/BasicGain/BasicGain.ino) example from our Arduino library
- USB Cable 
- Optional Belt Clip
- Spudger
- 2000 mAh rechargeable Li-ion battery installed

### Additional items you will need:
- PC with USB port
- Software
	- Arduino IDE 
	- Teensyduino Add-On
- Headphones or earbuds
- External Microphone (optional)
- Github Account (optional)

# Install Software

Before being able to use the Typman it will need to be programmed utilizing the Arduino IDE software with Add-Ons. You will also have access to the Tympan Library, an open source platform in Github with example files for trying out different audio algorithms or features of the system.

Go through the following steps to ensure your PC has the correct software before plugging in your Tympan. 

### Arduinio IDE and Teensyduino Add-On

- Download and install the latest 2.x version of the [Arduino IDE](https://www.arduino.cc/en/software "Arduino IDE") software to your PC (don't use the web-based editor).

<img width="900" alt="ArduinoIDE2_scrnsht" src="https://github.com/Tympan/Docs/assets/6284057/0e143027-faa4-4bb7-b3c7-523a356d4555">


- Open the Arduino IDE, and you will see a blank Sketch window

<img width="676" alt="newSketch" src="https://github.com/Tympan/Docs/assets/6284057/d9a2db08-0e8c-4f88-a212-aa417d536e34">

- We need to install Teensy board files, to do this, go to: File > Preferences (on MacOS, click Arduino IDE > Preferences). In "Additional boards manager URLs", paste this link: `https://www.pjrc.com/teensy/package_teensy_index.json`

<img width="628" alt="ArduinoPreferences" src="https://github.com/Tympan/Docs/assets/6284057/fddadad1-7aeb-47cb-b8ef-a2063e5d4c29">

- Next, go to the main Arduino window and open the Boards Manager by clicking on the board icon. Then do a search for "Teensy". Install the latest version.

<img width="682" alt="BoardManager" src="https://github.com/Tympan/Docs/assets/6284057/79eb905d-be3c-4804-8830-bf3968911fb2">

(For information on the installation and alternative ways to perform the installation please visit the [Teensyduino](https://www.pjrc.com/teensy/td_download.html) download and installation page on the PJRC website)

### Install The Tympan Library


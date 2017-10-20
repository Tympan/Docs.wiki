# Getting started with Tympan

1. [What's in the Box](#what's-in-the-box)

2. [Install Software](#install-software)

3. [Connect the Tympan to Arduino IDE](#connect-the-typman-to-arduino-ide)

4. [Try Some Examples](#try-some-examples)

------------------------------
------------------------------
# What's in the Box?

![Tympan](https://github.com/Tympan/Docs/blob/master/Images/Out-of-the-box2.jpg)

### You should have received:
- A 3D printed case (colors may vary) which encloses
	- Tympan Audio Board 
	- Modified Teensy 3.6 programmed with the WDRC_8BandComp_wExp_wBT
- USB Cable 
- Rechargeable Li-ion battery included on board

![WITB](https://github.com/Tympan/Docs/blob/master/Images/WITB.png)

### Additional items you will need:
- PC with USB port
- Software
	- Arduino IDE 
	- Teensyduino Add-On
- Headphones or earbuds
- External Microphone (optional)
- Github account (optional)


# Install Software

Before being able to use the Typman it will need to be programmed utilizing the Arduino IDE software with Add-Ons. You will also have access to the Tympan Library, an open source platform in Github with example files for tying out different audio algorithms or features of the system.

Go through the following steps to ensure your PC has the correct software before plugging in your Tympan. 

### Arduinio IDE and Teensyduino Add-On


- Download and install the latest [Arduino IDE](https://www.arduino.cc/en/Main/Software "Arduino IDE") software to your PC (not the web-based editor). Make sure the PC has a USB port as you will need it to connect to the Tympan later.

![ArduinoDL](https://github.com/Tympan/Docs/blob/master/Images/ArduinoDL.png)
	- Open the Arduino after install to fully initialize then close it before the next step
	![Arduino](https://github.com/Tympan/Docs/blob/master/Images/Arduino.png)

- Download and install the [Teensyduino Add-On](https://www.pjrc.com/teensy/td_download.html "Teensyduino Add-On"). You will be asked if you want to install a bunch of libraries. You can say "yes" to all or be selective.

![TeensyDL](https://github.com/Tympan/Docs/blob/master/Images/TeensyDL.png)


### Tympan Library

- Go to the [Tympan Library](https://github.com/Tympan/Tympan_Library "Tympan Library") in Github. 
	- If you are familiar with Github, select *Clone or download* and clone  it directly to where the Arduino IDE looks for libraries. For example `C:\Users\amv\Documents\Arduino\libraries\Tympan_Library`
	- If you are not familiar with Github, select *Clone or download* and select *Download ZIP*. Extract the file directly to where the Arduino IDE looks for libraries. For example `C:\Users\amv\Documents\Arduino\libraries\Tympan_Library`
	
# Connect the Tympan to Arduino IDE

### Set up the Arduino IDE
- Re-open the Arduino IDE
- Under *Tools* menu, choose *Board* and select *Teensy 3.6*
- Under *Tools* menu, choose *USB Type* and select *Serial + MIDI + Audio*

### Connect Tympan to PC
- Using the micro USB cable, connect Tympan to PC, you will see orange LED lights
- Power the Tympan "on" using the white switch on the side, blue blinking LED light indicates power. You should also see the message that the device drivers are being installed

NOTE: if you already had the Tympan plugged in, prior to starting this section, you may need to power cycle the unit


# Try Some Examples

### Audio Pass-Thru

This program is a basic input (microphone) to output (headphones) program and does not apply any gain, so the blue volume (gain) knob will not function.

- Under *File* menu, select *Examples*
- Scroll down to the bottom of the list and you will see the *Tympan Library* previously downloaded. If you have not done this, return to the [Tympan Library](#install-software) section.
- Highlight the *Tympan Library* and select *Basic* then *AudioPassThru*
- **Compile** or **Upload** the program by select the right facing arrow
- Plug headphones into the *Black* headphone jack. If the program uploaded successfully, you should immediately hear the enhanced audio
- The program is now loaded on the the Tympan and you can unplug the USB and walk around, hearing things in your environment differently than before


### Basic Gain

This is also a basic input and output program, but one that does apply gain.

**WARNING NOTE: Before putting on headphones with this program make sure the *Gain* is turned all the way down, by turning the *Blue Knob* all the way to the left. Slowly increase the gain with headphones on to a comfortable setting.**

- Under *File* menu, select *Examples*, *Tympan Library*, *Basic*, *BasicGain*
- **Compile** or **Upload** the program by select the right facing arrow


### Open the Serial Monitor

- Make sure Tympan is connected by USB to your PC
- Under *Tools* menu, select *Port* and select the *Com* port paired with the *Teensy*
- Under *Tools* menu, select *Serial Monitor*. A new pop up window will appear
- Start slowly turn the Blue Knob and observe the volume level changes in the Serial Monitor window.




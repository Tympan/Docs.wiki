
1. [What's in the Box?](#whats-in-the-box)

2. [Install Software](#install-software)

3. [Connect the Tympan to Arduino IDE](#connect-the-tympan-to-arduino-ide)

4. [Try Some Examples](#try-some-examples)

5. [Try More Examples](#try-more-examples)

_<p>Note: If you have the older version of Tympan (Rev D) please visit the page: [Getting Started with Tympan Rev D](https://github.com/Tympan/Docs/wiki/Getting-Started-with-Tympan-Rev-D)</p>_

------------------------------

# What's in the Box?
<div align="middle" ><img src="https://github.com/Tympan/Docs/blob/4480a9e0c3fe42c4a87ff4d5a7d3376497fc67dd/Images/Rev_E_WhatsintheBox.jpg" width="60%"/></div>


### You should have received:
- A 3D printed case which encloses:
	- Tympan Audio Board 
	- Modified Teensy 4.1 add-on programmed with the WDRC_8BandFIR_wBT
- USB Cable 
- Rechargeable Li-ion battery included with Audio Board


<div align="middle"><img src="https://github.com/Tympan/Docs/blob/f90c09536705b310b4215396ea98d8bee09fc79e/Images/Rev_E_casing_board-01.png" width="60%"/></div>


### Additional items you will need:
- PC with USB port
- Software
	- Arduino IDE 
	- Teensyduino Add-On
- Headphones or earbuds
- External Microphone (optional)
- Github account (optional)


# Install Software

Before being able to use the Typman it will need to be programmed utilizing the Arduino IDE software with Add-Ons. You will also have access to the Tympan Library, an open source platform in Github with example files for trying out different audio algorithms or features of the system.

Go through the following steps to ensure your PC has the correct software before plugging in your Tympan. 

### Arduinio IDE and Teensyduino Add-On

- Download and install the latest 1.8.x version of the [Arduino IDE](https://www.arduino.cc/en/Main/Software "Arduino IDE") software to your PC (not the web-based editor). **Do _not_ use any of the newer 2.x versions of the Arduino IDE.**

<b>![ArduinoDL](https://github.com/Tympan/Docs/blob/master/Images/Arduino_1.8.15DL.PNG)</b>

- Open the Arduino after install to fully initialize then close it before the next step

<p align="center">
    <img src="https://github.com/Tympan/Docs/blob/master/Images/Arduino_7_2021.PNG" alt="Arduino-DownLoad">
</p>

<b><b>
- Download and install the [Teensyduino Add-On](https://www.pjrc.com/teensy/td_download.html "Teensyduino Add-On"). It is fine to select all the default options.
(For information on the installation on Macintosch and Linux and alternative ways to perform the installation please visit the [Teensyduino download and installation page on the PJRC website ](https://www.pjrc.com/teensy/td_download.html).)


<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/Teensyduino_1.54_7_2021.PNG" width="50%"/></div></b>

- You will be asked to choose libraries to install and can select them "All", "None" or choose individually. 

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/Teensyduino_libraries_7_2021.PNG" width="50%"/></div></b>


- If you prefer not to install all the libraries, it is recommended you start with at least **Audio, Bounce2, FreqCount, FreqMeasure, i2c_t3, SerialFlash, Snooze, and SPIFlash.**

### Tympan Library

- Go to the [Tympan Library](https://github.com/Tympan/Tympan_Library "Tympan Library") in Github. 
- If you are familiar with Github, select *Code* and clone  it directly to where the Arduino IDE looks for libraries. For example `C:\Users\HGeithner\Documents\Arduino\libraries\Tympan_Library`.  Once cloned, be sure you are using the `main` branch and not some side branch.

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/Github1.png" width="80%"/></div></b>

- If you are not familiar with Github, select *Code* and select *Download ZIP*. Extract the file directly to where the Arduino IDE looks for libraries. For example `C:\Users\HGeithner\Documents\Arduino\libraries`

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/Extract-Library.png" width="80%"/></div></b>

- Under Windows, Arduino stores all the add-on libraries within the My Documents folder.
- Github changes the name of the file by appending the word "main". Rename the file by deleting "-main" as shown below. 

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/Main.PNG" width="80%"/></div></b>


[Click this link if you would like more information on Installing an Arduino Library](https://learn.sparkfun.com/tutorials/installing-an-arduino-library "Installing Arduino Library")

	
# Connect the Tympan to Arduino IDE

### Set up the Arduino IDE
- Re-open the Arduino IDE
- Under *Tools* menu, choose *Board* and select *Teensy 4.1* (select *Teensy 3.6* for RevD)

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/Teensy_4.1_7_2021.PNG" width="70%"/></div></b>

### Connect Tympan to PC
- Using the micro USB cable, connect Tympan to PC, you will see a red LED light on the side of the Tympan indicating that the device is charging.

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/ab8065ceff1a4ea8275fd607398fc4d2f2465708/Images/Rev_E_power-01.png" width="50%"/></div></b>

- Power the Tympan "On" using the white switch on the side, green blinking LED light indicates power. You should also see the message that the device drivers are being installed

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/4b5a8080183ad00693f403941ef13d91b0d93579/Images/Rev_E_dial_and_switch_02-01.jpg" width="50%"/></div></b>

### Select COM port
- Under *Tools* menu, select *Port* and select the *Com* port paired with the *Teensy*

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/ComPort_9-2021.PNG" width="70%"/></div></b>

NOTE: if you already had the Tympan plugged in, prior to starting this section, you may need to power cycle the unit


# Try Some Examples

### Audio Pass-Thru

This program is a basic input (microphone) to output (headphones) program and does not apply any gain, so the black volume (gain) knob will not function.

- Under *File* menu, select *Examples*
- Scroll down to the bottom of the list and you will see the *Tympan Library* previously downloaded. If you have not done this, return to the [Tympan Library](#tympan-library) section.
- Highlight the *Tympan Library* and select *Basic* then *AudioPassThru*
- **Compile** or **Upload** the program by select the right facing arrow

<div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/Compile.PNG" width="70%"/></div>


<b>- Plug headphones into the *Black* headphone jack. If the program uploaded successfully, you should immediately hear the  audio as it passes through from microphone to earphone.</b>

<div align="middle"><img src="https://github.com/Tympan/Docs/blob/92cb48f6cc959a333f9d2b68d5a7c713fac6d7ff/Images/Rev_E_In_out-01.jpg" width="50%"/></div>


- The program is now loaded on the the Tympan and you can unplug the USB and walk around, hearing things in your environment differently than before


### Basic Gain

This is also a basic input and output program, but one that does apply gain.

**WARNING NOTE: Before putting on headphones with this program make sure the *Gain* is turned all the way down, by turning the *Black Knob* all the way to the left, then slowly increase the Gain to a comfortable setting.**

<div align="middle"><img src="https://github.com/Tympan/Docs/blob/03e111027513718baf9837be7788150d9f4b2431/Images/Rev_E_dial_and_switch_volume%20down-01.jpg" width="60%"/></div>


- Under *File* menu, select *Examples*, *Tympan Library*, *Basic*, *BasicGain*
- **Compile** or **Upload** the program by select the right facing arrow


### Open the Serial Monitor

- Make sure Tympan is connected by USB to your PC
- Under *Tools* menu, select *Port* and select the *Com* port paired with the *Teensy*

- Under *Tools* menu, select *Serial Monitor*. A new pop up window will appear
- Start to slowly turn the Black Knob and observe the volume level changes in the Serial Monitor window.

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/SerialMonitor.png" width="70%"/></div></b>

After playing with these first two programs, go forth and try out many more examples from the Library! 

# Compile Time

In trying these two examples, you probably noticed that it can take several minutes to compile and upload a sketch to the Tympan.  Several minutes can feel like a long time.  Sorry!  Do be aware, though, that it only takes this long to compile a program the **first** time that you compile it.  If you make changes to the program and re-compile, it re-compiles much faster.  Phew.

Some people (people like me), can tolerate that long compile time as long as they are sure that the computer is doing something.  The Arduino IDE, however, hides all compilation activity.  It's actually working really hard, but as long as everything is going OK, it doesn't print anything to the screen while it's compiling.  Would you like to see some of that activity?  If that's something that you would enjoy (it is absolutely not required), you can tell the Arduino IDE to be more verbose while it is compiling.  Go under the Arduino IDE's "File" menu, select "Preferences", and then check the little box next to "Show verbose output during:" and choose the one for "compilation".  This is totally optional! 

![verbose](https://github.com/Tympan/Docs/assets/1806494/2c8229ae-a136-434c-8c20-5c6da9011df3)

# Try More Examples!

Below is a table with a brief synopsis of the functionality of some available programs. All should have been added with the [Tympan Library](#tympan-library) plus more!

<div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/ExampleTable_1.PNG" width="90%"/></div>

<div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/ExampleTable_2_2.PNG" width="90%"/></div>

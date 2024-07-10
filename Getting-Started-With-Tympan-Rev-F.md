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

### Connect Tympan to PC
- Using the micro USB cable, connect Tympan to PC, you will see a red LED light on the side of the Tympan indicating that the device is charging.

![chargeLED](https://github.com/Tympan/Docs/assets/6284057/3d3b75c5-3d8f-4687-86cf-13316d3e9718)

- Power the Tympan "On" using the white switch on the side, blue fading LED light indicates BLE status, and the Red and Green LEDs will toggle back and forth. You may also see a message that device drivers are being installed.

![StartupBehavior](https://github.com/Tympan/Docs/assets/6284057/01751cb2-ed52-451b-8a38-2b2b1cb9ec9b)

### Select Board and COM
If you give the Arduino IDE and your computer e bit of time, you can then select the board drop-down to find the Teensy 4.1 listed as connected to a viable serial port.

<img width="679" alt="SelectTeensy" src="https://github.com/Tympan/Docs/assets/6284057/633ed9b7-597a-4cca-9747-a93f6571925f">

If you don't see the Teensy 4.1 listed, you may need to unplug and re-plug your Tympan.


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

Some people (people like me), can tolerate that long compile time as long as they are sure that the computer is doing something.  The Arduino IDE, however, does not give you many messages as long as everything is compiling OK.  While it is nice to be protected from useless text, I would actually prefer to see that the computer is doing something.  

If you would be comforted by seeing more messages during the compilation process, you can configure the Arduino IDE to be more verbose.  Simply go under the Arduino IDE's "File" menu, select "Preferences", find the text "Show verbose output during:" and check the box for "compilation".  Remember, this is totally optional! 

![verbose](https://github.com/Tympan/Docs/assets/1806494/2c8229ae-a136-434c-8c20-5c6da9011df3)

# Try More Examples!

Below is a table with a brief synopsis of the functionality of some available programs. All should have been added with the [Tympan Library](#tympan-library) plus more!

<div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/ExampleTable_1.PNG" width="90%"/></div>

<div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/ExampleTable_2_2.PNG" width="90%"/></div>

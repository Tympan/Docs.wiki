### What does a Hex file do?
When you program the Tympan using the Arduino IDE, it compiles the code into a hex file, then uploads it using the Teensy Loader app. That same hex file can be shared with others who can program their Tympan without installing the Arduino IDE or worrying whether they have the correct libraries installed.  All that is required is the Teensy Loader app.

<img src="https://github.com/Tympan/Docs/blob/master/Images/Hex_ProgrammingWorkflow.png" width="85%"/>

* ### [Uploading a Hex File to the Tympan](#Uploading-a-Hex-File-to-the-Tympan)
* ### [Exporting a Hex File from the Arduino IDE](#Exporting-a-Hex-File-from-the-Arduino-IDE)


------------------------------
------------------------------

## Uploading a Hex File to the Tympan
1. Locate a hex file that you want to upload, such as the example: [AudioPassThru.ino.TEENSY36.hex](https://raw.githubusercontent.com/Tympan/Tympan_Library/master/examples/01-Basic/AudioPassThru/AudioPassThru.ino.TEENSY36.hex)
* **NOTE**: The hex file must match the Teensy version that your Tympan uses.  Remember that when downloading individual files from the GitHub Website, you'll need to click the "Raw" button first, then right-click and "Save as..."

2. Download and install [Teensyduino](https://www.pjrc.com/teensy/td_download.html).  If you've programmed the Tympan before, then it should be already installed.  There are options for Windows, Mac, and Linux.  It is fine to select all the default options.

3. Locate the two applications we will use: **_teensy.exe_** and **_teensy_reboot.exe_**.
- On Windows, open `C:\Program Files (x86)\Arduino\hardware\tools\`

     <img src="https://github.com/Tympan/Docs/blob/master/Images/Hex_TeensyFolder_Win10.png" width="70%"/>
   <br><br>

- On Mac, open Applications and control-click the Arduino icon.  Then select Show Package Contents.

    <img src="https://github.com/Tympan/Docs/blob/master/Images/Hex_TeensyFolder_Mac-01.png" width="50%"/> <br><br>

    Under `Java/hardware/tools/`, locate the two executables: `teensy.exe` and `teensy_reboot.exe`.
 
    <img src="https://github.com/Tympan/Docs/blob/master/Images/Hex_TeensyFolder_Mac-02.png" width="70%"/> <br><br>

4. Connect the Tympan's USB port to your computer and turn it on.  
5. Start the teensy.exe app.  Click the "Auto" button, if it is not enabled.

    <img src="https://github.com/Tympan/Docs/blob/master/Images/Hex_TeensyLoader.png" width="20%"/>


6. Open the hex file you want to upload: Select _File_->_Open HEX File_.  You should see the file listed as the bottom of the _Teensy Loader_.

    <img src="https://github.com/Tympan/Docs/blob/master/Images/Hex_TeensyLoader_SelectHexFile.png" width="20%"/>

7. Run _teensy_reboot.exe_. 
You should see the following sequence appear in quick succession.

    <img src="https://github.com/Tympan/Docs/blob/master/Images/Hex_TeensyLoader_InProcess.png" width="60%"/>


8. If you don’t see the teensy window change, then you’ll need to open up the enclosure.  Reattach the USB cable, turn the Tympan back on, then press the white Program Button.

    <img src="https://github.com/Tympan/Docs/blob/master/Images/Hex_ProgramButton.png" width="50%"/>

<br><br>


## Exporting a Hex File from the Arduino IDE
1. Open the Arduino IDE.  (If it is not installed, then follow the instructions from [Getting Started with Tympan](https://github.com/Tympan/Docs/wiki/Getting-Starting-with-Tympan)).

2. Open the Arduino sketch you want to compile (_File_->_Open_).  (If the sketch is a read-only example, then you will need to save it to a different folder.)

3. If you are using a Tympan, Rev-D, select the Teensy 3.6 Board: 

    <img src="https://github.com/Tympan/Docs/blob/master/Images/Hex_Select_Teensy.PNG" width="60%"/>

4. Export a hex file by selecting _Sketch_->_Export compiled Binary_

    <img src="https://github.com/Tympan/Docs/blob/master/Images/Hex_ExportCompiledBinary.png" width="30%"/>

5. The hex file will be saved inside your sketch folder.  To open your sketch folder, select _Sketch_->_Show Sketch Folder_:

    <img src="https://github.com/Tympan/Docs/blob/master/Images/Hex_ShowSketchFolder.png" width="55%"/>

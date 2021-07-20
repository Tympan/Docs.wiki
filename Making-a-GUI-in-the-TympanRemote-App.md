The TympanRemote App allows you to control your Tympan from your mobile device.  The TympanRemote App is unique because it allows you, the programmer of the Tympan, to create a graphical interface on the mobile device.  You program the Tympan and your code on the Tympan tells the mobile device what to display.  You do not need to know how to program for Android or iOS, you just need to know how to program for the Tympan (ie, Arduino).  Magic!

The TympanRemote app is available for free on the [Android Play Store](https://play.google.com/store/apps/details?id=com.creare.tympanRemote&hl=en) or the Apple App Store (not yet available).

# Getting Started with the TympanRemote App

* Before you can use the TympanRemote App, you first need to download the app from the [Android Play Store](https://play.google.com/store/apps/details?id=com.creare.tympanRemote&hl=en).

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/TympanRemote_App_Play_Store.jpg" width="40%"/></div></b>

* After the app is installed, launch the app.

* Your Tympan needs to be loaded with a sketch that creates a BLE connection in order to show up in the TympanRemote App. We will be using the [BasicGain_wApp](https://github.com/Tympan/Tympan_Library/tree/master/examples/06-AppTutorial/01-BasicGain_wApp) example from the Tympan library. Compile the BasicGain_wApp sketch on to your Tymapn. For more information on how to load a sketch, please visit our [Getting Started](https://github.com/Tympan/Docs/wiki/Getting-Starting-with-Tympan#getting-started-with-tympan) docs. 

* In the TympanRemote App, you will see the following under the Settings tab:

    * **Scan for Devices button** - allows the app to look for available BLE connections
    * **Show serial monitor toggle** - allows the user to toggle on and off the serial monitor as a page in the GUI
    * **Show logs in footer toggle** - allows the user to toggle on and off the logs that appear on the bottom part of the screen

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/TympanRemote_App_Settings.jpg" width="40%"/></div></b>

* Select **Scan for Devices** and select your Tympan's serial number.

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/TympanRemote_App_BLE_devices.jpg" width="40%"/></div></b>

* The app will communicate if the Tympan was paired successfully.

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/TympanRemote_App_BLE_Connected.jpg" width="40%"/></div></b>

* Open the GUI by selecting the up and down arrows on the bottom of the page. On this page you should see the following:

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/TympanRemote_App_BasicGain_wApp_GUI.jpg" width="40%"/></div></b>

* The current gain applied on your Tympan is shown in the white box. You can control the gain on your Tympan by selecting the increase or decrease buttons. Try it out!


# Making a GUI in the TympanRemote App

## User-Defined Pages

The primary way to generate your own buttons and text on the mobile device is to create user-defined pages.  You can create as many or as few pages as you would like.  Each page can have groups of text or buttons.  Within each group are the individual text or buttons.  Once the buttons are defined by your program running on the Tympan, the buttons can send commands back to the Tympan.  Furthermore, even after you've created the buttons and text elements, your program on the Tympan can also update the state of the buttons and text elements.  

When the TympanRemote App first connects over Bluetooth to the Tympan, it sends the letter "J" as a command to the Tympan.  Upon receiving this "J", our Tympan program should reply with a JSON object that defines the graphical user interface (GUI) that the TympanRemote App should display.  Here is an example:

```
char jsonConfig[] = "JSON={"
    "'pages':["
       "{'title':'Audio Processing','cards':["
        "{'name':'Highpass Cutoff (Hz)','buttons':[{'label': 'Lower', 'width':'4', 'cmd': 'F'},{'label': '', 'width':'4', 'id':'hp_Hz'},{'label': 'Higher', 'width':'4', 'cmd': 'f'}]},"
        "{'name':'Linear Gain (dB)',     'buttons':[{'label': 'Lower', 'cmd' :'A', 'width':'4'},{'label': '', 'width':'4', 'id':'V_linGain'},{'label': 'Higher', 'cmd': 'a', 'width':'4'}]},"
        "{'name':'Compressor Settings','buttons':[{'label':'Screen To the Right'}]}"  //don't have a trailing comma on this last one
      "]},"      
      "{'title':'WDRC Settings','cards':["
        "{'name':'Comp Knee (dB SPL)',    'buttons':[{'label': 'Lower', 'cmd' :'Z', 'width':'4'},{'label': '', 'width':'4', 'id':'V_compKnee'},{'label': 'Higher', 'cmd': 'z', 'width':'4'}]},"
        "{'name':'Compression Ratio',     'buttons':[{'label': 'Lower', 'cmd' :'V', 'width':'4'},{'label': '', 'width':'4', 'id':'V_compRatio'},{'label': 'Higher', 'cmd': 'v', 'width':'4'}]},"
        "{'name':'Limiter Knee (dB SPL)', 'buttons':[{'label': 'Lower', 'cmd' :'L', 'width':'4'},{'label': '', 'width':'4', 'id':'V_limKnee'},{'label': 'Higher', 'cmd': 'l', 'width':'4'}]},"//no trailing comma on last one
        "{'name':'System Settings','buttons':[{'label':'Screen To the Right'}]}"  //don't have a trailing comma on this last one
      "]},"      
      "{'title':'System Settings','cards':["
        "{'name':'Record to SD Card','buttons':[{'label':'Start', 'cmd':'r', 'id':'recordStart'},{'label':'Stop', 'cmd':'s'}]},"
        "{'name':'CPU Reporting',    'buttons':[{'label':'Start', 'cmd':'c', 'id':'cpuStart'}   ,{'label':'Stop', 'cmd':'C'}]}" //don't have a trailing comma on this last one
      "]}"   //don't have a trailing comma on this last one.                         
    "]"
  "}";
  myTympan.println(jsonConfig);
```


## Built-In Pages

The TympanRemote App has a number of pre-defined pages can that can be invoked with a line such as: 

```
"'prescription':{'type':'BoysTown','pages':['serialMonitor','multiband','broadband','afc','plot']}"
```

as in the full code below:

```
char jsonConfig[] = "JSON={"
    "'pages':["
       "{'title':'Audio Processing','cards':["
        "{'name':'Highpass Cutoff (Hz)','buttons':[{'label': 'Lower', 'width':'4', 'cmd': 'F'},{'label': '', 'width':'4', 'id':'hp_Hz'},{'label': 'Higher', 'width':'4', 'cmd': 'f'}]},"
        "{'name':'Linear Gain (dB)',     'buttons':[{'label': 'Lower', 'cmd' :'A', 'width':'4'},{'label': '', 'width':'4', 'id':'V_linGain'},{'label': 'Higher', 'cmd': 'a', 'width':'4'}]},"
        "{'name':'Compressor Settings','buttons':[{'label':'Screen To the Right'}]}"  //don't have a trailing comma on this last one
      "]},"      
      "{'title':'WDRC Settings','cards':["
        "{'name':'Comp Knee (dB SPL)',    'buttons':[{'label': 'Lower', 'cmd' :'Z', 'width':'4'},{'label': '', 'width':'4', 'id':'V_compKnee'},{'label': 'Higher', 'cmd': 'z', 'width':'4'}]},"
        "{'name':'Compression Ratio',     'buttons':[{'label': 'Lower', 'cmd' :'V', 'width':'4'},{'label': '', 'width':'4', 'id':'V_compRatio'},{'label': 'Higher', 'cmd': 'v', 'width':'4'}]},"
        "{'name':'Limiter Knee (dB SPL)', 'buttons':[{'label': 'Lower', 'cmd' :'L', 'width':'4'},{'label': '', 'width':'4', 'id':'V_limKnee'},{'label': 'Higher', 'cmd': 'l', 'width':'4'}]},"//no trailing comma on last one
        "{'name':'System Settings','buttons':[{'label':'Screen To the Right'}]}"  //don't have a trailing comma on this last one
      "]},"      
      "{'title':'System Settings','cards':["
        "{'name':'Record to SD Card','buttons':[{'label':'Start', 'cmd':'r', 'id':'recordStart'},{'label':'Stop', 'cmd':'s'}]},"
        "{'name':'CPU Reporting',    'buttons':[{'label':'Start', 'cmd':'c', 'id':'cpuStart'}   ,{'label':'Stop', 'cmd':'C'}]}" //don't have a trailing comma on this last one
      "]}"   //don't have a trailing comma on this last one.                         
    "],"  //added a comma because it is no longer the last item in the JSON
    "'prescription':{'type':'BoysTown','pages':['serialMonitor','multiband','broadband','afc','plot']}" //added this
  "}";
  myTympan.println(jsonConfig);
```

The different built-in pages that can be invoked are:

* multiband: Predefined table input and table display for BTNRH multiband WDRC
* broadband: Predefined table input and table display for BTNRH broadband WDRC
* afc: Predefined table input and table display for BTNRH adaptive feedback cancellation
* serialMonitor: Display all text being received by the TympanRemote App
* serialPlotter: Graphical display for plotting comma-delimited values, like the Arduino IDE's SerialPlotter
    * The TympanRemote App will send a ']' to the Tympan to ask for data to start
    * All data should start with 'P', have comma separated values, and end in a new line (?) character (such as via println())
    * The TympanRemote App will send a '}' to the Tympan to ask for data to stop

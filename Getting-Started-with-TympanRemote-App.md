The TympanRemote App allows you to control your Tympan from your mobile device!

## Connect Tympan to your Android Device

* Before the Tympan can connect with the App, it must be first connected to your Android or iOS device. 

* Go to the *Bluetooth Settings* on your device and make sure BT is turned on.

* Then, still within your phone's *Bluetooth Settings* page, you need to connect to the Tympan. If you have never connected to your Tympan, you may need to hit a button in your phone's Bluetooth page called "Scan" or "Pair New Device".

* The Tympan should show up under *available devices* as an 8 digit serial. All serials will most likely begin with "BC" for a Tympan RevE ("RNBT" for Tympan RevD). The Tympan might show up as two entries (both as a bluetooth headset and as a bluetooth device).  You can choose to pair with either entry for the Tympan.

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/BT-menu.jpg" width="70%"/></div><b/>

* After pairing, your device may give you the option to rename this pairing. This is your choice, however when connecting to the App, the device will still show up as the serial number.

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/Rename-Tympan.jpg" width="70%"/></div></b>

* After this instance of pairing the Tympan to your phone, your phone should remember the Tympan so that you should not have to manually pair to your phone again.

## Getting the TympanRemote App

* Before you can use the TympanRemote App, you first need to download the app from the [Android Play Store](https://play.google.com/store/apps/details?id=com.creare.tympanRemote&hl=en) or the [Apple App Store](https://apps.apple.com/us/app/tympan-remote/id1476570878#?platform=ipad).

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/TympanRemote_App_Play_Store.jpg" width="40%"/></div></b>

* After the app is installed, launch the app.  The first time that you launch the App it'll ask you for permission to access different properties of the phone, like its location.  Sorry.  This is all because of the Bluetooth (we do not want your location) so you need to say "yes".

## Connect From the App to your Tympan

* Prior to connecting to your Tympan, your Tympan needs to be loaded with a sketch that creates a BLE connection in order to show up in the TympanRemote App. We will be using the [BasicGain_wApp](https://github.com/Tympan/Tympan_Library/blob/main/examples/06-AppTutorial/BasicGain_wApp/BasicGain_wApp.ino) example from the Tympan library. Compile the BasicGain_wApp sketch on to your Tympan. For more information on how to load a sketch, please visit our [Getting Started](https://github.com/Tympan/Docs/wiki/Getting-Started-with-Tympan#getting-started-with-tympan) docs. 

* In the TympanRemote App, you will see the following under the Settings tab:

    * **Scan for Devices button** - allows the app to look for available BLE connections
    * **Show serial monitor toggle** - allows the user to toggle on and off the serial monitor as a page in the GUI
    * **Show logs in footer toggle** - allows the user to toggle on and off the logs that appear on the bottom part of the screen

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/TympanRemote_App_Settings.jpg" width="40%"/></div></b>

* Select **Scan for Devices** and select your Tympan's serial number once "Scanning BLE..." disappears.

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/TympanRemote_App_BLE_devices.jpg" width="40%"/></div></b>

* If the Tympan app shows no devices after completing its scan, it's time for trouble shooting:
1. On your phone, is your Bluetooth on?
2. Have you paired your Tympan to your phone before?
3. If both of the above are true, turn off your phone's bluetooth, turn it back on, restart the Tympan app, rescan.

* After finding your Tympan in the Devices list and tapping on it to connect, the App will display "Connecting...".  Once it has makes initla contact with your Tympan, the App will display "Receiving...", which indicates that the App is receiving information from the Tympan to create the pages and buttons (the GUI) that'll be displayed in the App.  Wait until after "Receiving..." disappears to begin using the App.

<p align="center"><img src="https://github.com/Tympan/Docs/blob/master/Images/TympanRemote_App_BLE_Connecting.jpg" width="40%"/><align="right"></div><align="center"><img  src="https://github.com/Tympan/Docs/blob/master/Images/TympanRemote_App_BLE_Receiving.jpg" width="40%"/><div>

* Once it has finished Receiving, the App will indicate that the Tympan is connected. Now you can switch over to the GUI!

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/TympanRemote_App_BLE_Connected.jpg" width="40%"/></div></b>

* Switch to the GUI by selecting the up/down-arrow icon on the bottom of the page. 

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/TapForGUI.png" width="40%"/></div></b>

* Once you switch to the GUI, you should see the following very basic page:

<b><div align="middle"><img src="https://github.com/Tympan/Docs/blob/master/Images/TympanRemote_App_BasicGain_wApp_GUI.jpg" width="40%"/></div></b>

* The current gain applied on your Tympan is shown in the white box. You can control the gain on your Tympan by selecting the increase or decrease buttons. Try it out!


The Tympan Remote App has buttons.  You define those buttons.  As a result, you also get to define what "command" each button sends back to the Tympan.  A "command" is simply one or more characters.  You have total control over what that command looks like.

Since this much freedom can be paralyzing, this page discusses how we have chosen to define our commands. It will help you understand the example programs that we wrote.  It is a good place for you to start, if you need to add your own commands. 

## Single-Character Commands

The simplest choice is to have a "command" be just a single letter.  See the example, [06-AppTutorial/BasicGain_wApp](https://github.com/Tympan/Tympan_Library/blob/main/examples/06-AppTutorial/BasicGain_wApp/BasicGain_wApp.ino).  In this example, one button sends a lower-case `'k'` while another button sends an upper-case `'K'`.  When the Tympan receives a `'k'`, you can see that the Tympan code changes the overall gain by 3.0 dB.  When the Tympan receives a `'K'`, you can see that the TYmpan code changes the overall gain by -3.0 dB.  Easy!

A more detailed breakdown of this example is described in the ["Following the Commands Through the System"](https://github.com/Tympan/Docs/wiki/Format-for-Commands-from-the-Tympan-Remote-App#following-the-commands-through-the-system) section down below.

## Four-Character Commands

For complex programs, it can be very cumbersome to write your own set of buttons to control all of the different functions.  A single WDRC compressor, for example, has about 10 settings that you might wish to adjust.  And, you might want an 8-band system such that you have 8 of these WDRC compressors.  Will you really want to write an App GUI that has 10x8 = 80 different sets of buttons?!?  Instead, you might choose to invoke the pre-written App GUI that is included with the WDRC audio class.  An example that uses the pre-written App GUI for a single WDRC compressor is  [06-AppTutorial/TrebleBoost_wComp_wApp](https://github.com/Tympan/Tympan_Library/tree/main/examples/06-AppTutorial/TrebleBoost_wComp_wApp).

Knowing that a more complex program could have many compressors, we know that there are not enough single letters and single numbers to fit within the number of single-character commands that are available.  So, the Tympan Library has a second command convention.  In this convention, each App button is told that its "command" is actually four characters.  An example of a four-character command that might be intended for a WDRC compressor is `'_2xa'`.

Let's interpret this four-character command:

  * **First Character**: The first character is always an underscore `'_'`.  The underscore is our convention is a four-character command and not simply a bunch of single-character commands strung together.  If you are intending this to be a four-character command, start with the underscore!

  * **Second Character**: In this case, the second character is a `'2'`.  In our convention, the second character is an ID character associated with the specific audio processing class.  In this case, the Tympan doesn't know that the overall message is intended for a WRDC compressor.  But, because of this character, it knows that the message is intended for an instance of an audio class whose ID is "2".  Because of our behind-the-scenes code, the ID characters are automatically created for each instance of each audio class.  So, each instance gets its own unique ID character.  This instance-specific character is the key to ensuring that the command goes to the right place to be interpreted (such as the WDRC compressor code) and not to some other place (such as by the filterbank) that might misinterpret an otherwise-similar command string.

  * **Third Character**: This can be anything you want.  In fact, this character is often ignored.  In this case, the character is `'x'`, which is a generic placeholder generally indicating that this character is to be ignored.  In other cases, such as for the filterbank or compressor bank, this character is used to specify the channel that we'd like to change.  So, if this command were being sent to a filterbank, and the third character had been a `'0'`, the command would be applied to the first filter.  If the character had been a `'7'`, the command would be applied to the 8th filter.

  * **Fourth Character**: This is typically the main character representing the command that you want to be executed.  In the case of the single-channel [WDRC Compressor](https://github.com/Tympan/Tympan_Library/blob/main/src/AudioEffectCompWDRC_F32.cpp), scroll down to `processCharacterTriple()` and we see that receiving an `'a'` will increase the compressor's attack time.  Alternatively, if this character had been an `'r'`, it would increase the release time.

If you are not using any of the built-in, pre-written App GUIs, you are unlikely to ever run across the four-character commands.


## Following the Commands Through the System

Want more detail of how the system actually generates, receives, and interprets the commands?  Want to see the actual lines of code that matter?  This section is for you!

As described earlier, you get to decide what characters are used as commands.  This happens when you define the buttons that you want to appear in the App.  When you create the button, you specify what character(s) the button will send to back to the Tympan when the button is pressed.  As an example, open [06-AppTutorial/BasicGain_wApp](https://github.com/Tympan/Tympan_Library/blob/main/examples/06-AppTutorial/BasicGain_wApp/BasicGain_wApp.ino) and scroll down to function `createTympanRemoteLayout()`.  The buttons for the App are defined in this section of code:

```
  //Add first page to GUI
  page_h = myGUI.addPage("Basic Gain Demo");
      //Add a card under the first page
      card_h = page_h->addCard("Change Loudness");
          //Add a "-" digital gain button with the Label("-"); Command("K"); Internal ID ("minusButton"); and width (4)
          card_h->addButton("-","K","minusButton",4);  //displayed string, command, button ID, button width (out of 12)

          //Add an indicator that's a button with no command:  Label (value of the digital gain); Command (""); Internal ID ("gain indicator"); width (4).
          card_h->addButton("","","gainIndicator",4);  //displayed string (blank for now), command (blank), button ID, button width (out of 12)
  
          //Add a "+" digital gain button with the Label("+"); Command("K"); Internal ID ("minusButton"); and width (4)
          card_h->addButton("+","k","plusButton",4);   //displayed string, command, button ID, button width (out of 12)
```

Note that it creates three buttons.  One button is created with the command simply being a lower-case `'k'`.  Another button is created with command simply being an upper-case `'K'`.  

When the human user taps on that first button, the phone sends the letter `'k'` to the Tympan over the Bluetooth connection.  The Tympan's Bluetooth module receives the message and tells the Tympan's central processor that it received a message.  In the Tympan code, look in the `loop()` function for the line that has `ble.available()`.  

```
  if (ble.available() > 0) {
    String msgFromBle; int msgLen = ble.recvBLE(&msgFromBle);
    for (int i=0; i < msgLen; i++) respondToByte(msgFromBle[i]);
  }
```

This is the part of your code that receives the messages from the Bluetooth module (`ble`).  The message might have more than one character, so the code above loops over each character in the received message.  In this simple example, there will be just one character: `'k'`.  To see what the system will do with the `'k'`, scroll down to look at the `respondToByte()` function.

```
//respond to serial commands
void respondToByte(char c) {
  Serial.print("Received character "); Serial.println(c);
  
  switch (c) {
    case 'J': case 'j':           //The TympanRemote app sends a 'J' to the Tympan when it connects
      printTympanRemoteLayout();  //in resonse, the Tympan sends the definition of the GUI that we'd like
      break;
    case 'k':
      changeGain(3.0);
      printGainLevels();
      setButtonText("gainIndicator", String(digital_gain_dB));
      break;
    case 'K':
      changeGain(-3.0);
      printGainLevels();
      setButtonText("gainIndicator", String(digital_gain_dB));
      break;
  }
}
```
Looking at this code, you see a switch yard.  This is where we define the Tympan's response to whatever character might get received.  In this case, you can see that a lower-case `'k'` results in the Tympan changing its gain by 3.0 dB.  Similarly, you see that receiving an upper-case `'K'` results in changing the gain by -3.0 dB.

For a more complex example, look at the example: [06-AppTutorial/TrebleBoost_wApp](https://github.com/Tympan/Tympan_Library/blob/main/examples/06-AppTutorial/TrebleBoost_wApp/TrebleBoost_wApp.ino).  It adds more buttons and more single-character commands.  A lower-case `'t'` will raise the corner frequency of the treble boost.  An upper-case `'T'` will lower the corner frequency of the treble boost.  Similiarly, `'c'` will enable reporting of the CPU usage and a `'C'` will stop the reporting. 

## Following Four-Character Commands

_TBD_
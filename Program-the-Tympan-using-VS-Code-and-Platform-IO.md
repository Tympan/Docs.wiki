## Program the Tympan Using VS Code + Platform IO
Here is how to program the Tympan using VS code, as an alternate to using Arduino as your coding environment.  

The benefits of VS Code include:
- **Easily jump to the source code**:  Let's say you want to use a function from a library you found. Rather than dig through a bunch of files to find out how to use that function, you can simply write out the function, then CTRL+Click on the name to go to straight to its definition in the source code.
- **Directly manage external libraries**: When bringing in external libraries, rather than dumping them all in an Arduino folder, you can specify exactly which ones each project uses, and if you like, keep them updated or lock them into a specific version.

### Install VS Code with Platform IO
- [Download and Install VS Code](https://code.visualstudio.com/download)
- Open VS Code, then click on the extensions icon and search for PlatformIO IDE<br>

    <img src="https://github.com/Tympan/Docs/blob/master/Images/Install_PlatformIO.png" height=200/>

### Create a Platform IO Project
(For reference, see Platform IO's [QuickStart Guide](https://docs.platformio.org/en/latest//integration/ide/vscode.html#quick-start))
- Click on the Home button, then start a "New Project".  Or alternatively, you can "Import an Arduino Project" or "Open Project" that already exists.<br>

    <img src = "https://github.com/Tympan/Docs/blob/master/Images/platformio-ide-vscode-welcome.png" height = 200/>

- Name your project and select the board you are using.  Choose "Teensy 4.1" for the Tympan Rev-E, or "Teensy 3.6" for the Tympan Rev-D.  You can also choose a custom file location, or let it default to saving the project in your Documents folder.  
    <img src="https://github.com/Tympan/Docs/blob/master/Images/PlatformIO_SelectBoard.PNG" height =200/> 

### Adding the Tympan Library
For this tutorial, we are going to add the Tympan library by editing the `platform.ino` file. This downloads the library to your specific project folder, and allows you to choose which version of the library to include in your project.  You could add the library globally so that all your projects can access it (by clicking the PlatformIO "home" button, then "libraries").  But I find that locking down which version you use prevents future updates from breaking your project.

- The `platformio.ini` file describes how your project will be built: What platform, board, and framework you are using.  When you selected the Teensy, this is all filled out for you.  It's just missing one thing... the Tympan library.

    <img src="https://github.com/Tympan/Docs/blob/master/Images/PlatformIO_INI_File.PNG" height=200/>

- Open `platformio.ini` and add the following library dependencies that include the Tympan library, as well as Teensy libraries that it depends on.  When you later build your code, it will pull these libraries into your project folder.
`
lib_deps =
    https://github.com/Tympan/Tympan_Library.git
    https://github.com/PaulStoffregen/Audio.git
    https://github.com/PaulStoffregen/Wire.git
    https://github.com/PaulStoffregen/SPI.git
    https://github.com/PaulStoffregen/SdFat.git
    https://github.com/PaulStoffregen/SD.git
`

<img src="https://github.com/Tympan/Docs/blob/master/Images/PlatformIO_INI_File2.PNG" height=300/>
<br><br>

- If you want to go a bit further, you can add a `#` to specify which "commit" version of the library to use: 
```
lib_deps = 
    https://github.com/Tympan/Tympan_Library.git#2d29cb8edbb281584668dd799f95eada11826b38
```

or which branch to use:
```
lib_deps = 
    https://github.com/Tympan/Tympan_Library.git#develop
```

### Building the Audio Pass-Thru Example
In the [AudioPassThru](https://github.com/Tympan/Tympan_Library/tree/main/examples/01-Basic/AudioPassThru) example, audio from the onboard microphones is sent to the Tympan processor, then passed back out to the headphone jack.

- Open the `main.cpp` file, which replaces the Arduino `.ino` file that you may be used to. (Note that if you are importing .ino files from another project, you'll need to change their extensions to ".cpp" (C++), as VS Code doesn't recognize `.ino`).
- Copy the code from the bottom of this guide and paste it into the `main.cpp` file, replacing all of its contents.  (Note that this code is the same as the Tympan example code, with one exception: `#include <arduino.h>`. If you were using the Arduino software, it would know to include the Arduino library.  But in VS Code, you need to add this to the top of your `main.cpp` file).  

- Time to upload your first sketch.  First, let's review a few PlatformIO buttons at the bottom of your screen:
    - Compile: This builds your code.  You can skip this and upload the code directly if you are ready to do so.
    - Upload: This builds your code, then uploads it to your hardware.
    - Clean: This cleans out your compiled files so that your build is fresh.  Choose this if you are running into issues.
    - Serial Monitor: This opens a serial terminal, which is useful for seeing "printf" statements during debugging, or for sending serial commands to control the Tympan.

<img src= "https://github.com/Tympan/Docs/blob/master/Images/PlatformIO_Toolbar.PNG" height=100/>

- Connect your Tympan, click the upload button, then check that it was successful. 


***


### AudioPassThru Example Code
- This includes one additional line: `#include <tympan.h>`

```
//here are the libraries that we need
#include <Tympan_Library.h>  //include the Tympan Library
#include <Arduino.h>

// define audio objects and connections
Tympan                        myTympan(TympanRev::E);  //do TympanRev::D or TympanRev::E
AudioInputI2S_F32         	  i2s_in;        //Digital audio *from* the Tympan AIC.
AudioOutputI2S_F32        	  i2s_out;       //Digital audio *to* the Tympan AIC.  Always list last to minimize latency

AudioConnection_F32           patchCord1(i2s_in, 0, i2s_out, 0); //connect left input to left output
AudioConnection_F32           patchCord2(i2s_in, 1, i2s_out, 1); //connect right input to right output

// define the setup() function, the function that is called once when the device is booting
const float input_gain_dB = 20.0f; //gain on the microphone
void setup(void)
{
  //begin the serial comms (for debugging)
  Serial.begin(115200);  delay(500);
  Serial.println("AudioPassThru: Starting setup()...");

  //allocate the dynamic memory for audio processing blocks
  AudioMemory_F32(10); 

  //Enable the Tympan to start the audio flowing!
  myTympan.enable(); // activate AIC

  //Choose the desired input
  myTympan.inputSelect(TYMPAN_INPUT_ON_BOARD_MIC);     // use the on board microphones
  //myTympan.inputSelect(TYMPAN_INPUT_JACK_AS_MIC);    // use the microphone jack - defaults to mic bias 2.5V
  //myTympan.inputSelect(TYMPAN_INPUT_JACK_AS_LINEIN); // use the microphone jack - defaults to mic bias OFF

  //Set the desired volume levels
  myTympan.volume_dB(0);                   // headphone amplifier.  -63.6 to +24 dB in 0.5dB steps.
  myTympan.setInputGain_dB(input_gain_dB); // set input volume, 0-47.5dB in 0.5dB setps

  Serial.println("Setup complete.");
}

void loop(void)
{
  Serial.println("Running...");
  
  // Let's blink the LED!
  myTympan.setRedLED(true);   // turn on the Tympan's red LED
  delay(1000);                // wait for a second
  myTympan.setRedLED(false);  // turn off the Tympan's red LED
  delay(1000);                // wait for a second 
}
```

### Notes
- In simple projects, you can write all your code in `main.cpp`.  However, as projects get more complex, you may want to separate the code into several files.  To do this, you'll put the source code in the `src` folder, then expose parts of that code in a header file `.h`.

- For a tutorial on setting up VS Code and Platform IO for Arduino hardware, check out this [YouTube video](https://www.youtube.com/watch?v=dany7ae_0ks)
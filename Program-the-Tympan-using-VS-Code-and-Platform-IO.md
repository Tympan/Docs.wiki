# WORK IN PROGRESS !!!!!
## Why VS Code?
Here is how to program the Tympan using VS code, as an alternate to using Arduino as your coding environment.  
The benefits of VS Code are
- **Easily jump to the source code**:  Let's say you want to use a class from a library you found. Rather than have to dig through a bunch of files to find out how to use that class, you can simply CTRL+Click on the class to go to straight to its definition in the source code.
- **Directly manage external libraries**: When bringing in external libraries, rather than dumping them all in an Arduino folder, you can specify exactly which ones each project uses, and if you like, keep them updated or lock them into a specific version.
- If you are familiar with checking code into a repo like Github, you can easily do this in VSCode.  

## Getting Setup
### Install VS Code with Platform IO
- [Download and Install VS Code](https://code.visualstudio.com/download)
- Open VS Code, then click on the extensions icon and search for PlatformIO IDE<br>

    <img src="https://github.com/Tympan/Docs/blob/master/Images/Install_PlatformIO.png" height=200/>

### Create a Project
- Convert .ino files to .cpp
- #include <Arduino.h>
(For reference, see Platform IO's [QuickStart Guide](https://docs.platformio.org/en/latest//integration/ide/vscode.html#quick-start))
- Click on the Home button, then choose to start a "New Project".  Or alternatively, you can "Import an Arduino Project" or "Open Project" that already exists.<br>

    <img src = "https://github.com/Tympan/Docs/blob/master/Images/platformio-ide-vscode-welcome.png" height = 200/>

- Name your project and select the board you are using.  For a Tympan Rev-E, choose "Teensy 4.1", or for a Tympan Rev-D, choose "Teensy 3.6".  You can also choose a custom location, otherwise it defaults to using your Documents folder.  
    <img src="https://github.com/Tympan/Docs/blob/master/Images/PlatformIO_SelectBoard.PNG" height =200/> 

- After selecting the Teensy, a `platformio.ini` file is created. This sets the Teensy platform, the Teensy 4.1 board, and the Arduino framework.

    <img src="https://github.com/Tympan/Docs/blob/master/Images/PlatformIO_INI_File.PNG" height=200/>

- To add Tympan library, click on the Platform "Home" icon at the bottom of the screen, then select Libraries.  Search for "Tympan", then click on the title of the library, "Tympan".  Then select "Add to Project".
    
    <img src="https://github.com/Tympan/Docs/blob/master/Images/PlatformIO_Import_Tympan_Library.PNG" height =200/>
    <img src="https://github.com/Tympan/Docs/blob/master/Images/PlatformIO_Import_Tympan_Library2.PNG" height =200/>

### Programming for Arduino in VSCode + PlatformIO

### Other References
- https://www.youtube.com/watch?v=dany7ae_0ks
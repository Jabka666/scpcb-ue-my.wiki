Note: These tutorials are made only for the Ultimate Edition mod and only explain how to add a stuff! These tutorials don't explain programming on the Blitz3D.

Description of the functions, variables, and codes you can find here: http://chipmunkplayer.free.fr/help/command_list_2d_cat_2.htm

## Download the Blitz3D TSS

1. First, download the _Blitz3D TSS_ itself.
   
   Download link: https://github.com/ZiYueCommentary/Blitz3D/releases/tag/v1.131-hotfix 

2. Run the installer, or extract the zip file in any folder.

3. When the Blitz3D TSS was installed, go to the folder where you installed it.

4. After, copy all `.decls` from the game directory to `userlibs` folder in your Blitz3D TSS folder.

## Compile the source code

1. Run the `Blitz3D TSS.exe`.

2. Find the **Program** tab:

    ![image](https://github.com/Jabka666/scpcb-ue-my/assets/63241389/34fb60ee-87a9-499c-afc4-bdee85cad6d2)

    1. **Run program** - Compiles the code and runs the program.
    1. **Run program again** - Compiles the code and runs the latest program.
    1. **Check for errors** - Check the code for errors.
    1. **Create Executable** - Creates an exe file for running the program.
    1. **Program Command Line** - Specify a program-readable startup parameter.
    1. **Debug Enabled?** - Turns on the debug panel. The debug panel is used to find any errors while the program is running.
    1. **Not Address Large Aware?** - Allows the program to use 4GB instead of 2GB RAM. This should be useful for 64-bit OS. **Note that this config does not work fine, please instead with [4GB Patch](https://ntcore.com/?page_id=371).**

3. Download the Ultimate Edition mod assets in Github. `UET_DEV` is the latest dev branch.

4. Unzip to any folder.

5. Open the `Game.bb` file. This file is the main file for compiling the game. **You should compile only this file!**

   The Blitz3D TSS opens `.bb` files only, and `.bb` file is a file containing a source code. 

6. Try to compile and run the program.
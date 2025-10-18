Note: These tutorials are made only for the Ultimate Edition mod and only explain how to add a stuff! These tutorials don't explain programming on the Blitz3D.

Description of the functions, variables, and codes you can find here: http://chipmunkplayer.free.fr/help/command_list_2d_cat_2.htm

## Download the Blitz3D TSS

1. First, download the _Blitz3D TSS_ itself (see the required version in the repository).
   
   Download link: https://github.com/ZiYueCommentary/Blitz3D/releases

   *Note: If there is no ``Blitz3D.exe`` in the folder, download any other version with this file and just replace `bin` folder with the newest one.*

2. Run the installer, or extract the zip file in any folder.

3. When the Blitz3D TSS was installed, go to the folder where you installed it.

4. After, copy all `.decls` from `Source Code` folder and all `.dlls`` from the game directory to `userlibs` folder in your Blitz3D TSS folder.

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

## Use the debug mode

1. Find the "**Program**" tab. Check if the "**Debug Enabled?**" is turned on.

2. Compile and run the program. You should see the debug window.

   ![image](https://github.com/Jabka666/scpcb-ue-my/assets/63241389/14d2dc89-0549-4d98-963b-eedc6ece316c)

3. If you get an error, the debug window will show you a line where this error is located. It should be like this:

   ![image](https://github.com/Jabka666/scpcb-ue-my/assets/63241389/88fabfb3-8fd8-4813-a238-d90d5878e650)

## Add a new room

Note: This lesson doesn't explain how to use the mapping applications!

1. Download the mapping applications.

    1. **[3D World Studio](https://3d-world-studio.software.informer.com/5.6/)** - can be used only on Windows 7 and lower.
    2. **[CBRE-EX](https://github.com/AnalogFeelings/cbre-ex)** - program designed specifically for SCP - Containment Breach.

2. Put `Entities` folder from [this repository](https://github.com/Jabka666/scpcb-ue-rooms) into your CBRE-EX folder.

3. Select `Props` and `Textures` folder in settings.

4. Create the room and export it as `.rmesh` file into the `GFX\map\` folder. The lightmap files will be created automatically.

5. Go to `Data` folder, find and open the `rooms.ini` file.

6. Let's look at the following example:

   ```ini
   [cont2_409]
   Descr = SCP-409's containment chamber.
   Mesh Path = cont2_409.rmesh
   Shape = 2
   Commonness = 0
   DisableDecals = 1
   Large = 1
   Zone1 = 2
   ```

   1. **cont2_409** - the room name.
   2. **Descr** - description of the room. Used in Map Creator.
   3. **Mesh Path** - path to the room file. Use the file name only.
   4. **Shape** - the room has 5 different shapes:
      1. **1** - the room has one door leading to the room.
      2. **2** - the room has two doors leading to the room.
      3. **2C** - the room has two doors leading to the room, but looks like a corner.
      4. **3** - the room has three doors leading to the room.
      5. **4** - the room has four doors leading to the room.
   5. **Commonness** - room spawns chance. `0` is a minimum value, and it is used for spawning the room only one time. `100` is a maximum value.
   6. **DisabledDecals** - disable the random decals inside the room and prevent SCP-106 from spawning in the room.
      1. **1** - the appearance timer increase.
      2. **2** - the appearance timer stops on 1200.0 (17.1 sec).
      3. **3** - the appearance timer does not increase.
   7. **Large** - marks the room as a large room. Used for map generation algorithm.
   8. **Zone1** - a zone where the rooms can be spawned. The game has three zones:
      1. **1** - the room will be spawned inside the Light Containment Zone.
      2. **2** - the room will be spawned inside the Heavy containment Zone.
      3. **3** - the room will be spawned inside the Entrance Zone.

      The rooms spawned outside the map don't have "**Zone1**" parameter. Also you can use "**Zone2**" parameter. This parameter allows the room to spawn inside two zones at the same time.
   9. **DisableOverlapCheck** - turns off the overlap checking. Used for map generation algorithm.
   
   ----
   ```ini
   [room ambience]
   Ambience0 = SFX\Ambient\Room ambience\rumble.ogg
   Ambience1 = SFX\Ambient\Room ambience\lowdrone.ogg
   Ambience2 = SFX\Ambient\Room ambience\pulsing.ogg
   Ambience3 = SFX\Ambient\Room ambience\ventilation.ogg
   Ambience4 = SFX\Ambient\Room ambience\drip.ogg
   Ambience5 = SFX\Alarm\Alarm1.ogg
   Ambience6 = SFX\Ambient\Room ambience\895.ogg
   Ambience7 = SFX\Ambient\Room ambience\fuelpump.ogg
   Ambience8 = SFX\Ambient\Room ambience\Fan.ogg
   Ambience9 = SFX\Ambient\Room ambience\servers1.ogg
   ```

   **[room ambience]** parameter is used for adding an ambience sound for the room.

7. For spawning assets inside the room, go to the `Source Code` folder and find the `Rooms_Core.bb` file. This file contains all the necessary functions and variables for the map.

8. Find the `FillRoom()` function. This function spawns assets inside the room. Example for adding assets:
   
   ```blitzbasic
   Case r_cont2_860_1
   	;[Block]
   	; ~ Doors to observation room
   	d.Doors = CreateDoor(r, r\x + 928.0 * RoomScale, r\y, r\z + 640.0 * RoomScale, 0.0, False, DEFAULT_DOOR, KEY_MISC, Str(Rand(1000, 9999)))
   
   	d.Doors = CreateDoor(r, r\x + 928.0 * RoomScale, r\y, r\z - 640.0 * RoomScale, 0.0, True, DEFAULT_DOOR, KEY_MISC, Str(Rand(1000, 9999)))
   	d\MTFClose = False
   
   	; ~ Doors to SCP-860-1's door itself
   	d.Doors = CreateDoor(r, r\x + 416.0 * RoomScale, r\y, r\z - 640.0 * RoomScale, 0.0, False, DEFAULT_DOOR, KEY_CARD_3)
   
   	d.Doors = CreateDoor(r, r\x + 416.0 * RoomScale, r\y, r\z + 640.0 * RoomScale, 0.0, False, DEFAULT_DOOR, KEY_CARD_3)
   
   	; ~ SCP-860-1's door
   	d.Doors = CreateDoor(r, r\x + 184.0 * RoomScale, r\y, r\z, 0.0, False, WOODEN_DOOR, KEY_860)
   	d\Locked = 1 : d\DisableWaypoint = True
   	r\RoomDoors.Doors[0] = d
   
   	; ~ The forest
   	If (Not I_Zone\HasCustomForest)
   		fr.Forest = New Forest
   		r\fr = fr
   		GenForestGrid(fr)
   		PlaceForest(fr, r\x, r\y + 30.0, r\z, r)
   	EndIf
   
   	it.Items = CreateItem("Document SCP-860-1", "paper", r\x + 1158.0 * RoomScale, r\y + 250.0 * RoomScale, r\z - 17.0 * RoomScale)
   	RotateEntity(it\Collider, 0.0, r\Angle, 0.0)
   	EntityParent(it\Collider, r\OBJ)
   
   	CreateCustomCenter(r, r\x + 927.0 * RoomScale, r\z)
   	;[End Block]
   ```

9. If the room has `Commonness = 0`, then you should find the `CreateMap()` function. Find these lines and make something similar respecting the zone,  shape of the room and position. Don't use the same positions.

   ```blitzbasic
        ; ~ [LIGHT CONTAINMENT ZONE]
	;[Block]
	SetRoom(0, ROOM1, "cont1_173", 0.0)
	SetRoom(0, ROOM1, "cont1_005", 0.15)
	SetRoom(0, ROOM1, "room1_storage", 0.35)
	SetRoom(0, ROOM1, "cont1_914", 0.5)
	SetRoom(0, ROOM1, "cont1_205", 0.65)
	
	SetRoom(0, ROOM2, "room2_closets", 0.0)
	SetRoom(0, ROOM2, "room2_test_lcz", 0.1)
	SetRoom(0, ROOM2, "cont2_427_714_860_1025", 0.2)
	SetRoom(0, ROOM2, "room2_storage", 0.3)
	SetRoom(0, ROOM2, "room2_gw_2", 0.4)
	SetRoom(0, ROOM2, "cont2_012", 0.5)
	SetRoom(0, ROOM2, "room2_sl", 0.55)
	SetRoom(0, ROOM2, "cont2_500_1499", 0.6)
	SetRoom(0, ROOM2, "room2_closets_2", 0.675)
	SetRoom(0, ROOM2, "cont2_1123", 0.75)
	SetRoom(0, ROOM2, "room2_js", 0.85)
	SetRoom(0, ROOM2, "room2_elevator", 0.9)
	
	SetRoom(0, ROOM2C, "cont2c_066_1162_arc", 0.0)
	SetRoom(0, ROOM2C, "room2c_gw_lcz", 0.5)
	
	Select Rand(3)
		Case 1
			;[Block]
			SetRoom(0, ROOM3, "room3_storage", 0.2)
			SetRoom(0, ROOM3, "cont3_513", 0.5)
			SetRoom(0, ROOM3, "cont3_372", 0.8)
			;[End Block]
		Case 2
			;[Block]
			SetRoom(0, ROOM3, "cont3_372", 0.2)
			SetRoom(0, ROOM3, "cont3_513", 0.5)
			SetRoom(0, ROOM3, "room3_storage", 0.8)
			;[End Block]
		Case 3
			;[Block]
			SetRoom(0, ROOM3, "cont3_372", 0.2)
			SetRoom(0, ROOM3, "room3_storage", 0.5)
			SetRoom(0, ROOM3, "cont3_513", 0.8)
			;[End Block]
	End Select
	
	SetRoom(0, ROOM4, "room4_ic", 0.3)
	;[End Block]
	
	; ~ [HEAVY CONTAINMENT ZONE]
	;[Block]
	SetRoom(1, ROOM1, "cont1_079", 0.15)
	SetRoom(1, ROOM1, "cont1_106", 0.3)
	SetRoom(1, ROOM1, "cont1_035", 0.45)
	SetRoom(1, ROOM1, "cont1_895", 0.7)
	
	SetRoom(1, ROOM2, "room2_nuke", 0.1)
	SetRoom(1, ROOM2, "cont2_409", 0.15)
	SetRoom(1, ROOM2, "room2_mt", 0.25)
	SetRoom(1, ROOM2, "cont2_008", 0.35)
	SetRoom(1, ROOM2, "room2_tesla_2_hcz", 0.45)
	SetRoom(1, ROOM2, "room2_shaft", 0.5)
	SetRoom(1, ROOM2, "cont2_049", 0.6)
	SetRoom(1, ROOM2, "room2_test_hcz", 0.7)
	SetRoom(1, ROOM2, "room2_servers_hcz", 0.9)
	
	SetRoom(1, ROOM2C, "cont2c_096", 0.5)
	
	SetRoom(1, ROOM3, "cont3_009", 0.2)
	SetRoom(1, ROOM3, "cont3_966", 0.8)
	
	SetRoom(1, ROOM4, "room4_gw", 0.3)
	;[End Block]
	
	; ~ [ENTRANCE ZONE]
	;[Block]
	SetRoom(2, ROOM1, "gate_b_entrance", 1.0)
	SetRoom(2, ROOM1, "gate_a_entrance", 1.0)
	SetRoom(2, ROOM1, "room1_cmr", 1.0)
	SetRoom(2, ROOM1, "room1_lifts", 0.0)
	
	SetRoom(2, ROOM2, "room2_scientists", 0.1)
	SetRoom(2, ROOM2, "room2_cafeteria", 0.2)
	SetRoom(2, ROOM2, "room2_6_ez", 0.25)
	SetRoom(2, ROOM2, "room2_office_3", 0.3)
	SetRoom(2, ROOM2, "room2_servers_ez", 0.4)
	SetRoom(2, ROOM2, "room2_office", 0.5)
	SetRoom(2, ROOM2, "room2_office_2", 0.55)
	SetRoom(2, ROOM2, "cont2_860_1", 0.6)
	SetRoom(2, ROOM2, "room2_medibay", 0.7)
	SetRoom(2, ROOM2, "room2_scientists_2", 0.8)
	SetRoom(2, ROOM2, "room2_ic", 0.9)
	
	SetRoom(2, ROOM2C, "room2c_ec", 0.0)
	SetRoom(2, ROOM2C, "room2c_2_ez", 0.0)
	
	SetRoom(2, ROOM3, "room3_2_ez", 0.3)
	SetRoom(2, ROOM3, "room3_office", 0.5)
	SetRoom(2, ROOM3, "room3_3_ez", 0.7)
	;[End Block]
   ```
In this chapter you will find detailed information about the installation of this mod. Carefully read and follow these instructions for a quick installation.

## Requirements

Our mod is dependent on several other mods and they need to be installed prior installing our mod.

**1.** Download and install Script HookV: [Go to download page](http://dev-c.com/gtav/scripthookv/)    
Follow the instructions on that page to install Script HookV.

**2a.** Download and install LUA Plugin for Script HookV: [Go to download page](https://github.com/gallexme/LuaPlugin-GTAV)    
**2b.** Click on `Download Zip`   
    
![Download Zip](https://cloud.githubusercontent.com/assets/4426337/10828985/daa229d6-7e77-11e5-897d-b4abd4a24664.png).    
    
**2c.** Extract the .zip file to a location of your preference.   
**2d.** Open the extracted folder and delete `LUA_SDK.asi`.    
**2e.** Copy `scripts` folder and `LUA.asi` to your GTA V directory.

**3.** Download and install Visual C++: [Go to download page](https://www.microsoft.com/en-us/download/details.aspx?id=48145)   

**4.** Download and install Microsoft .NET Framework: [Go to download page](http://www.microsoft.com/en-us/download/details.aspx?id=42643)   

**5.** A program that allows editing of `.lua` files. Notepad can be used for this but we recommend [Notepad++](https://notepad-plus-plus.org/) or [Atom.io](https://atom.io) with `lua-language` plugin.    

## Creating `The Savehouse Mod` folder
This mod uses `persistence` system which means that it stores and retrieves data from your harddisk. Therefore it is essential not to skip this step as the mod will not work without it.   
**1a.** Go to a location of your choice where you would like to create the new folder.   
**1b.** Right click inside the folder and go to `new` followed by `Folder`.     
**1c.** Use any name that you like.
**1d.** Right click the newly created folder and click on `Properties`.    
**1e.** Uncheck `Read-only` and click `Apply` followed by `Ok`.    
**1f.** Remember the complete path to this folder.       
*For example. C:\Users\Johny\Documents\Rockstar Games\GTA V\Savehousemod\"*

![Uncheck Read Only](https://cloud.githubusercontent.com/assets/4426337/10829503/9f93d346-7e7a-11e5-9ee3-8aba3018dde4.png).    
     
## Installation
**1a.** [Download the mod here](https://github.com/prexis74/GTAV-SH-Mod)     
**1b.** Scroll down to the section `Download` and proceed with downloading the latest version.     
**1c.** Save to a location on your harddrive and extract the folder.    
**1d.** Open the folder and navigate to `scripts/addins/savehouse_mod.lua` and open it with Notepad or similar software.
**1e.** Change line 10 to reflect the path where you created the folder    
![Line 10](https://cloud.githubusercontent.com/assets/4426337/10830196/a7ad51b6-7e7e-11e5-97b0-20a0f05ffa63.png).     
**1f.** Now change:
```lua
local savepath = "C:/Users/.../Rockstar Games/GTA V/Savehousemod/"
```
To:
```lua
local savepath = "C:/Users/YOUR-USERNAME/Rockstar Games/GTA V/THE-FOLDER-NAME/"
```
Alternative:
```lua
local savepath = "YOUR-DRIVE:/YOUR/FOLDER/STRUCTURE/THE-FOLDER-NAME/"
```
**1g.** Save the document!    
**1h.** Now go back to the mod folder that you downloaded at `1c`.   
**1i.** Copy the `scripts` folder to your GTA V directory.    
**1j.** When this is the first time of installing this mod then you are now finished. If you are upgrading from a previous version then please read the below section!

## Upgrading from previous version
It is possible that because of our update your **Savehouse Mod Savefile** becomes corrupt. Do not worry your game save file won't! If you encounter bugs on first start after upgrading or just want to make sure you reduce the change of bugs then follow the below instructions.

**1a.** Navigate to your `The Savehouse Mod` folder on your harddrive.     
**1b.** Make a copy of the folder or the content to a location of your choice. This will be your `backup`.      
**1c.** Now remove all the files in the folder. This will result in you losing your house/hotel/apartment! But don't worry by doing a little bit of coding you can revert this change. It is possible that items are changed into the mod which could mean that houses/hotels/apartments are missing we are sorry for that but won't be reverting it back. Then again by using the instructions below you might be able to add those items back in yourself.      

### Editing your savefiles from `The Savehouse Mod`!
Before you can start editing the new files they need to be created first. You can do that by starting the game. Then proceed with buying a house, renting a room, creating of custom save house depending on what changes you want to revert. After that close the game.

**Custom** Open your original `custom` file and the new `custom` file with any of the programs previously mentioned. See if there are any major changes in the strings between them. With changes we mean this:
````lua
-- Original Custom file
1,1,0,0,0,0,0,-1066.7385253906,-1152.8004150391,2.3458766937256,24.428289413452,1,0

-- New Custom file
1,1,0,0,0,0,0,-1066.7385253906,-1152.8004150391,2.3458766937256,24.428289413452,1,0,-1066.7385253906,-1152.8004150391,2.3458766937256,24.428289413452,1,0
```
And not:
```lua
-- Original Custom file
1,1,0,0,0,0,0,-1066.7385253906,-1152.8004150391,2.3458766937256,24.428289413452,1,0
2,1,0,0,0,0,0,-1066.7385253906,-1152.8004150391,2.3458766937256,24.428289413452,1,0
3,1,0,0,0,0,0,-1066.7385253906,-1152.8004150391,2.3458766937256,24.428289413452,1,0
4,1,0,0,0,0,0,-1066.7385253906,-1152.8004150391,2.3458766937256,24.428289413452,1,0
5,1,0,0,0,0,0,-1066.7385253906,-1152.8004150391,2.3458766937256,24.428289413452,1,0
6,1,0,0,0,0,0,-1066.7385253906,-1152.8004150391,2.3458766937256,24.428289413452,1,0

-- New Custom file
1,1,0,0,0,0,0,-1066.7385253906,-1152.8004150391,2.3458766937256,24.428289413452,1,0
```

# More details for savehouses / hotels will be coming soon...


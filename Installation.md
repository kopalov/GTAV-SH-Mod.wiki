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
**1d.** Navigate to `scripts/addins/savehouse_mod.lua` and open it with Notepad or similar software.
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

**1a.** 

If you decide to edit our mod file, follow these simple instructions to achieve what you want.<br/>

1) Introduction.
LUA script is basicly a text file with .lua extension. You don't need to compile and build it after you change something, and can edit mod file with any text editor (I recommend Notepad++ or Atom).
Everything related to houses and interiors is written down in "h" and "interior" locals:

![Locals](https://cloud.githubusercontent.com/assets/15130745/11078434/f07b96ea-8816-11e5-9a79-7f8ad8bf4b75.png)

2) Remove interior from specific house.
To do this, you need to know house and interior numbers. To achieve this, do the following

Go to line 655(839 in v0.8.8) and change it like this:
![debug](https://cloud.githubusercontent.com/assets/15130745/11078908/b92a87ca-8819-11e5-92eb-9d700dfd2d27.png)
![debug2](https://cloud.githubusercontent.com/assets/15130745/11078913/bed9afac-8819-11e5-9f23-e44995132f71.png)

Launch GTA V and go to realtor office. Choose house class. Now for each house you see text description on screen: House number, Interior number, Camera heading. Write down house and camera numbers for house you want to change interior in.

Now go to local h = {...
Line 238(279 in v0.8.8):
![debug3](https://cloud.githubusercontent.com/assets/15130745/11078746/e8ba6eca-8818-11e5-9d3e-d901bd9e23d0.png)

14th number in array is interior number (selected in screenshot). Change it to desired interior (their numbers can be found in local interior = {... together with their description)
![debug31](https://cloud.githubusercontent.com/assets/15130745/11078759/fd2bdeb6-8818-11e5-9ea0-c6c0e464b2ce.png)

3) Adding new interior.
First, get 3 sets of coordinates and heading: for door, save spot and realtor view camera. Form an array following example of already added interiors.
Second, add this array to local interior = {...
Don't forget to change interior number (1st digit in array). Also, don't forget a comma in the end of previous line!

![debug4](https://cloud.githubusercontent.com/assets/15130745/11078855/66ce91ce-8819-11e5-9d53-ab8428fc248e.png)

![debug5](https://cloud.githubusercontent.com/assets/15130745/11078835/477aefe8-8819-11e5-94a1-a738dcb9e263.png)

![debug6](https://cloud.githubusercontent.com/assets/15130745/11078839/4b358440-8819-11e5-8833-1f1a788df283.png)

Last step. Assign some savehouse that interior number. See 2) for this.

### Line numbers are different in my version.
Yes there is a real good change that the line numbers are no longer the same as in the example's above. We do our best to keep everything up to date but for some instances it is a bit of a hassle.

### Can I still edit the savehouse_mod.lua
Yes you can. Instead of searching for the line you can use the search command from Notepad++(or equivalent) and search the names of the functions:       
`local h = {{`       
`local interior = {{`      
`function sh.rcamera_outside()`      
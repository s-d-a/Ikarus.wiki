## Table of Contents

1. [Instruction](#Instruction)
2. [Download and setup](#Download_and_setup)
3. [Ikarus over view](#Ikarus_overview)
  * *[Instruments](#Instruments)*
  * *[Instrumentfunctions](#Instrumentfunctions)*
  * *[Switch](#Switch)*
  * *[Lamps](#Lamps)*
  * *[Accessories](#Accessories)*
  * *[Configuration](#Configuration)*
  * *[Log](#Log)*
4. [Description of editor mode](#Description_of_editor_mode)  
5. [Create a new Ikarus profile](#Create_a_new_Ikarus_profile)
  * *[To prepare](#To_prepare)*
  * *[Instruments](#Instruments)*
  * *[Functions of instrument](#Functions_of_instrument)*
  * *[Switch](#Switch)*
  * *[Lamps](#Lamps)*
  * *[Accessoires](#Accessoires)*
6. [Editing an existing Ikarus profile](#Editing_an_existing_Icarus_profile)
7. [Provisions for the graphics used](#Provisions_for_the_graphics_used)
8. [Windows screen settings and icarus configuration](#Windows_screen_settings_and_icarus_configuration)

<a name="Instruction" />

## Instruction

Ikarus is a software to create and use Virtual Cockpits for the flight simulator DCS World.
For more than 200 instruments of various aircraft and helicopters are provided.
In addition, there are different types of switches to communicate with the simulator via the Virtual Cockpit. 

<a name="Download_and_setup" />

## Download and setup

The latest version of Ikarus can be found on our GitHub page at https://github.com/sda/Ikarus/archive/master.zip Marked as Stable Versions of Ikarus can be found on our GitHub page at Release ( https: // github. com / sda / icarus / releases ).

Download the appropriate version and extract the zip file to a location of your choice, eg "This PC → Documents".

Ikarus does not need to be reinstalled, you can do it right after unzipping.

For the displays and monitor displays Ikarus needs some special fonts. These are located in the subfolder Font and must be installed in Windows. Double-click on the font and then click on "Install".

To start Ikarus switch to the subfolder Ikarus and double-click the program Ikarus.
If Windows prevents you from running the program, you must explicitly allow it.

[[images/Sicherheitswarnung.png]]

To do this 1. remove the hook and 2. click on "Run".

When you first start, Windows Firewall asks if you want to allow Ikarus to communicate on your network. You should allow this, otherwise Ikarus can not receive data from DCS and send it to DCS.

>**Attention**:
For the operation of Ikarus a suitable export script is needed so that Icarus can get data from DCS. The best way to use our DCS ExportScript, which you can find on our GitHub page. https://github.com/sda/DCS-ExportScripts 

<a name="Ikarus_overview" />

## Ikarus overview
The Ikarus main window is roughly divided into three parts.

At the top is the tab area, for switching between the individual areas. There are the tabs "Instruments", "Intrumentfunction", "Switches", "Lamps", "Accessories", "Configuration" and "Log". 
[[images/Ikarus-Main-Menu.png]]

Underneath is the actual configuration area of ​​the respective tab.

At the bottom is the area for the buttons. There are the buttons "Add Record", "Delete Record", "Capture", "Exit", "Show / Close Cockpit", "Load" and "Save". 

[[images/Ikarus-Main-Buttons.png]]

The "Add Record" and "Delete Record" buttons are used to create and remove new entries (for instruments, instrument functions, switches, lamps and accessories) in the displayed tab area.

The button "Capture" creates a screenshot of Ikarus.

Icarus is terminated with the button "Exit".

The "Show Cockpit" button displays the cockpit panel of the loaded profile, changing the name of the button to "Close Cockpit". If you click on the "Close Cockpit" button, the cockpit panel is closed again.

The button "Load" opens a dialog for loading Ikarus profiles.

To save Ikarus profiles the button "Save" has to be used. 
## The individual tabs and their functions

<a name="Instruments" />

### Instruments
Under the tab "Instruments" all existing instruments of the profile are listed. Here you can also create a new instrument via the button "Add Record" and delete it after marking an entry by clicking the button "Delete Record".

The list of instruments includes the following columns. 

*Without name:* For the button "Detail" for defining the instrument.

*ID:* Unique ID of the created instruments.

*Panel:* ID of the panel on which the instrument is to be displayed.

*Name:* Name of the instrument.

*Class:* Internal name of the instruments class.

*Pos. X:* Horizontal position of the instrument on the respective panel, in pixels.

*Pos. Y:* Vertical position of the instrument on the respective panel, in pixels.

*Size px:* size (width) of the instrument in pixels, the height is scaled to fit.

*Rotate:* The indication in degrees rotates the instrument clockwise.

*Image of Frame:* Name of the image file to be drawn as a frame around the instrument.

*Image of Glass:* Name of the image file to be used for the illumination effect of the instrument.

The values ​​in the columns can all be edited later, but this is only possible for the columns "Pos. X "," Pos.Y "," Size px "and" Rotate "for exact positioning of the instrument makes sense.

Click on the button "Detail" to open a small subwindow for easy definition of the instrument. Here you can make his settings under the following points.

*Panel:* Selection of the panel on which the instrument is to be displayed. (Panels must first be created under the tab "Configuration".)

*Class:* List of all instruments and displays Ikarus supports. Here only the suitable instrument must be selected.

*Name:* For the naming of the instrument.

*Pos. X / Pos. Y:* Vertical and horizontal position of the instrument on the panel, the coordinates describe the upper left corner of the instrument.

*Size:* The size, in pixels, in which the instrument should be displayed.

*Rotate:* The rotation, in degrees, of the instrument.

*Image for Frame / Image for Glass:* Name of the respective image file.

After clicking on the folder icon, a file dialog opens for selecting the image file. Button Transfer: To apply the settings to the overview.

###### Special instruments

There are three special "instruments". These are the display, the monitor and the Kneeboard.

Displays show the transferred data and are especially suitable for frequencies or other numerical values.

There are three different types of displays that differ in the font shown.

*Display* Standard Windows Font "New Courier".

*Display7Segment* Font in the design of a 7-segment display.

*DisplayDotMatrix* Font in the design of a dot-matrix display. 

[[images/Display.PNG]]

Monitors display the transferred data and are suitable for multi-line editions, such as the CDU of the A-10C or the Ekran of the Ka-50.

*Monitor* Standard Windows Font "New Courier".

*Monitor7Segment* Font in the design of a 7-segment display.

*MonitorDotMatrix* Font in the design of a dot-matrix display. 

>**Attention: ** 
Due to the limitation of the fonts there can be problems with special characters and NOT latin writing system (eg Cyrillic).

The Kneeboard Instrument is something very special, it is Ikarus own implementation of a knee board for the flight plan and other useful information.

The Kneeboard draws its contents not from DCS World, but from a folder structure in the Ikarus folder ...\Ikarus\Kneeboards . Among them is the folder 'AirportCharts' with the subfolders for the individual maps and some airport charts as examples. The other folder is called 'Mods' and contains further subfolders with documents of the individual modules. The subfolders under Mods are named as well as the corresponding folders in the DCS World installation.

The corresponding subfolders can be supplemented by their own content.
For this purpose, it is useful to save the individual pages of the Kneeboard as graphics in PNG or JPEG format. The ideal aspect ratio would be A4 portrait format.

The Kneeboard displays the contents sorted by alphanumeric because if the file name is preceded by a number, the graphics are also displayed in order.

The Kneeboard itself has the following functions:

*Forwards:* Click on the right area of ​​the Kneeboard.

*Scroll back:* Click on the left area of ​​the Kneeboard.

*Zoom in:* Click in the upper right corner.

*Zoom out*: Click in the top left corner.

*Turn clockwise:* Click in the lower right corner.

*Turn left:* Click in the lower left corner. 

<a name="Instrumentfunctions" />

### Instrumentfunctions

<a name="Switch" />

### Switch

<a name="Lamps" />

### Lamps

<a name="Accessories" />

### Accessories

<a name="Configuration" />

### Configuration

<a name="Log" />

### Log

<a name="Description_of_editor_mode" />

## Description of editor mode

<a name="Create_a_new_Ikarus_profile" />

## Create a new Ikarus profile

<a name="To_prepare" />

### To prepare

<a name="Instruments" />

### Instruments

<a name="Functions_of_instrument" />

### Functions of instrument

<a name="Switch" />

### Switch

<a name="Lamps" />

### Lamps

<a name="Accessoires" />

### Accessoires

<a name="Editing_an_existing_Icarus_profile" />

## Editing an existing Ikarus profile

<a name="Provisions_for_the_graphics_used" />

## Provisions for the graphics used

[[images/Switches.png]]

<a name="Windows_screen_settings_and_icarus_configuration" />

## Windows screen settings and Ikarus configuration

[[images/Monitoroptions-H-1.PNG]] [[images/Monitoroptions-H-2.PNG]]

[[images/Ikarus-Optionen-H.PNG]]


[[images/Monitoroptions-V-1.PNG]] [[images/Monitoroptions-V-2.PNG]]

[[images/Ikarus-Optionen-V.PNG]]
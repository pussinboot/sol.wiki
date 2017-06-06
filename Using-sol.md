# views

this page describes the different views available in the main sol gui

## full view

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/views/full_1.PNG)

here is what the main view in sol looks like.

at the very top is the menu bar, from which you can edit settings, save/load your library, import clips, change views, etc.

### clip controls

at the top you have 2 (however many layers you want) clip controls. 

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/views/full_clip_control.png)

at the top of each clip control is the clip name, double click to rename. 

below are the main controls, the playback buttons are self explanatory, the `X` clears the corresponding layer. the `spd` and `sens` sliders allow you to control playback speed or the sensitivity of midi seek control.

the `loop on` button toggles whether or not looping is enabled, `dflt` is a dropdown for loop-type, either `dflt` - default, or `bnce` - bounce, also called ping pong (plays forwards to end of loop selection, then plays backwards till beginning, plays forwards etc.). the dropdown immediately to the right from `select` selects which loop selection you want -1 for none.

the big black bar is the progress bar with a medium gray line showing where in playback the clip is at, drag along the black area to seek. dotted gray lines represent cue points, which correspond to the numbers 0-7 below (8 total = no cue points). clicking on the dotted line or its label will snap the seek to that cue point, right clicking and dragging lets you change the point. click on one of the numbers to set the current time as a cue point, right click to clear.

below that is a large blank area with 8 rows (no of loop ranges), clicking on a row will select that loop range and activate it if looping is enabled. when a loop range is selected and enabled, the area outside of the range will be grayed out on the progress bar. right clicking on any row that isn't currently selected will clear that loop range. the `loop in` and `loop out` buttons set the beginning and ends of the loop ranges to current playback position, respectively. the `/\` and `\/` buttons let you switch between loop ranges quickly. the area labeled `click to set thumbnail` lets you set a thumbnail of the current playback position for the selected loop range so that on mouse over its corresponding row the thumbnail will display.

### clip browsers

on the bottom right are the three browsers: **search**, **tags**, and **browse**. click the tab name to switch between these.

**search** lists all clips or lets you search for any clip by name

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/views/full_2.PNG)

**tags** lets you search or browse through clips by tag

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/views/full_3.PNG)

**browse** lets you browse through clips based off of their file location

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/views/full_4.PNG)

drag a clip from any of these views onto the clip collection area to add it to the collection, double left- or right-click to activate from within the clip browser

### clip collections

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/views/full_clip_collection.png)

on the left, underneath the clip controls are your clip collections. each clip collection stores 8 clips ( = no cue points). to create a new clip collection hit the `+` by the scrollbar. click a clip collection label along the bottom to bring it forward, double click a clip collection label to rename it, middle click (or double-right click) to delete it.

for each clip within the clip collection, mouse over to play through the 5 thumbnails (# of thumbs to generate), right click and drag to move to another spot, middle click to clear or double-click to activate. a double left-click activates to the 1st layer, a double right-click activates to the 2nd layer (this is why i recommend 2 layers :v) ).


## clip organization view

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/views/clip_org.PNG)

## library organization view

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/views/lib_org.PNG)
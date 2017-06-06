# views

this section describes the different views available in the main sol gui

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

the point of this view is to quickly create clip collections.

when you enter the clip org view, the main window will shrink to just one clip control. 

the clip org window that pops up populates with every clip from your library in a file-hierarchical order, there is a search bar at the top for finding clips by name. double click on a clip to activate it to the 1st layer, or right-click and drag to a clip collection.

## library organization view

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/views/lib_org.PNG)

the point of this view is to quickly organize your clips or add new ones to your library.

the lib org view also will shrink the main window to just one clip control.

the main lib org window displays the same clip file hierarchy as the **browse** clip browser.

the import wizard option lets you import clips by folder and perform the same operations as within the main lib org.

you can use the arrow keys to move around, pressing enter or double-clicking will open a clip in your external video player. multiple selection (with shift or ctrl-clicking) is supported for deletion & tagging. the shortcuts at the bottom of the screen are as follows

- **DEL**ete : the delete key will remove clips from your library or import queue, not actually deleting them from your hard drive
- **R**ename : opens up a dialog to rename the file
- **T**ag : opens a dialog that lets you quickly tag clips with any of the tags already in your library or create new ones
- **M**ove : opens a dialog that lets you move a clip to any other folder where you already have clips or a new one.

# midi

in order to use a midi controller with sol you need a way to translate midi messages to osc. see [midi2osc.v4p](https://github.com/pussinboot/sol/raw/master/docs/templates/midi2osc.v4p) for an example implementation in vvvv

sol expects midi messages at osc address `/midi` and for them to be formatted as `[channel,key,n]`

## configuration

once you have midi input working, hit `file - config midi` to open the midi configuration window.

play the note (whether that means wiggling a knob or hitting a button, etc.) you want to set to a certain action and then click on the action you want to bind it to. right click to clear, middle click to copy the note from the `test input` field. sol will try to identify the type of control itself, the types are as follows:

- `togl` : for piano keys activate on hit down
- `knob` : for relative controls `+/- n`
- `sldr` : for absolute controls set to `n/127` (maps to float)

alternatively edit the `midi.xml` file found in your sol savedata folder (you need to run the midi config at least once for it to appear)

each line within the outermost `<midi>` tags should look like the following

`<midi_key key="[channel, key]" osc_msg="/magi/layer0/cue 0" type="togl"/>`

where `channel, key` come from your midi control, the `osc_msg` is replaced with the desired osc address and message, and `type` is one of the aforementioned midi control types.

# sol_mt

`sol_mt` is a secondary gui that can run on the same device as sol or on another device on the same network.

to use `sol_mt`, enable it in the options and set the correct ip address for the client. make sure port `6666` isn't blocked by your firewall.

a sample multitouch client implemented in vvvv can be found in my [modjlrr](https://github.com/pussinboot/modjlrr/tree/master/vvvv) repo under `sol_mt.v4p`

if you wish to make your own, see [extending sol / gui / sol_mt](https://github.com/pussinboot/sol/wiki/Extending-sol#sol_mt)
# Resolume

download the [template](https://github.com/pussinboot/sol/raw/master/docs/templates/sol_resolume_template_windows.avc) to get started.

## proper configuration

- just 1 deck (switching decks is not instantaneous, you want to be able to trigger any clip)
- have spoutsenders (or syphon on osx) on layers 1.. however many layers you want (2)

syphon should be built into resolume on osx. 

to install spout, download it from [here](http://spout.zeal.co/) and include it as a video plugin

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/resolume/spout.PNG)

- Composition Settings
  - Beat Snap - None
  - Clip Target - Active Layer (!!!)
  - Clip Trigger Style - Normal

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/resolume/composition_settings_2.PNG)

- General Preferences
  - OSC Preferences
    - Input Port 7000 
    - Output Port matches what is in sol's network config for osc port (default: 7001)

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/resolume/osc.PNG)

## usage

to use a pre-existing composition with sol, make sure all of your clips are on a single deck and the composition settings match the proper configuration. it's easier to start with the template and import every single clip you may want to use. then in sol `file - load resolume comp`, this will import all the clips into sol. once that's done you can hit `file - generate thumbs` in order to generate thumbnails.

if you want a light-weight composition using only the clips you have organized into clip collections `file - export resolume comp`

# Memepv

`memepv` is unreleased, it uses mpv to play videos and integrates with sol. if you'd like to help out get in touch.

# Isadora

mostly here just as an example of how easy it is to configure sol to use something you made yourself. isadora is a visual programming environment. 

if you want to try it out select `ISADORA` under *vj software* on the *video player* config page and download [the template](https://github.com/pussinboot/sol/raw/master/docs/templates/isadoraBL.izz). 

Configure isadora to use the proper osc port and select `file - add folder (isadora)` from the sol menu to import the same folder of clips as used in isadora, everything should work out of the box for 2 layers.
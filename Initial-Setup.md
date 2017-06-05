sol was built to be used with Resolume, but it includes models in order to use it with other video players (you can even write your own!)

## installation

you will need to have `ffmpeg` and `ffprobe` installed

you can find binaries for Windows [here](http://ffmpeg.zeranoe.com/builds/)

on OSX, assuming you have homebrew installed just type `brew install ffmpeg` or you can find binaries [here](https://evermeet.cx/ffmpeg/)

sol was written for python 3, so make sure you have that installed, then either clone this repository (recommended if you want to use the templates included) and run `python setup.py install` or install from pypi with `pip install sol_vj`

## running sol for the first time

sol has several entry points.

- `sol` : the primary gui client for sol
- `sol_cl` : command line interface
- `sol_mt` : command line interface running the multitouch server, use this if you want to control sol exclusively from a separate device or with the `-g` flag to generate thumbnails for said separate device

type `sol` into your preferred cli and you will be greeted with the initial setup screen. you can get to this screen any time by selecting file - edit options.

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/setup/1.PNG)

by default, sol creates a directory for itself in your home directory, you can change where it stores its savefiles and screenshots in the *default folders* section

the *sol parameters* section is mostly self-explanatory, *default sensitivity* is a multiplication constant for midi seek control should you choose to use a controller. *ignored directories* are directories you don't want shown in the file-tree within the browse clip subsection of the main interface. for example, my clip organization structure has clips i've already converted to dxv within a dxv subdirectory so a clip `example_clip.mov` within a `category` folder would actually be at `/category/dxv/example_clip.mov`, but it shows up in the gui as `/category/example_clip.mov`

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/setup/2.PNG)

on the *network config* page, you can change the *osc port* that sol receives messages on, set this to whatever port Resolume has as its **Outgoing Port** (default: 7001). if you want to use a multitouch client, enable it and set the ip address under *receiving ip*

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/setup/3.PNG)

on the *video player* page, you can choose your video players. if your vj software is Resolume, the *composition directory* is where Resolume saves compositions by default, if you're not using Arena version 5 you'll want to change this. *supported filetypes* are the file extensions you want to be included when adding folders in the library organization view.

*external player* refers to an external video player program used in the import wizard. `memepv` is still unreleased, for an *external player* you'll want to supply the command that should preface a video clip filename. for example, since i have `mpv` in my path, i can open any video file with the command `mpv /path/to/any_video_file`

*ffmpeg options* if you downloaded `ffmpeg` and don't want to include it in your path, set the *ffmpeg directory* to wherever the binaries are. the *# of thumbnails to generate* option refers to how many frames you want for the hover preview. *thumbnail width* determines the size of thumbnail to generate.

![](https://github.com/pussinboot/sol/raw/master/docs/wiki/screens/setup/4.PNG)

on the *gui config* page, you can set sol to always be on top (in performance mode only). the *thumbnail options* affect how the thumbnails are displayed, the *hover refresh interval* determines the time between frames when hovering over a clip in milliseconds.
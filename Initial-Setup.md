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

type `sol` into your preferred cli and you will be greeted with the initial setup screen.

see the [options overview](https://github.com/pussinboot/sol/wiki/Setup-Options) for a detailed explanation of all options

once that's done see [supported external software](https://github.com/pussinboot/sol/wiki/VJ-Software) to get started with your VJ software of choice

## using sol

for an overview of the different views see [here](https://github.com/pussinboot/sol/wiki/Using-sol#views)

to configure midi see [here](https://github.com/pussinboot/sol/wiki/Using-sol#midi)

## developing with sol

[osc maps](https://github.com/pussinboot/sol/wiki/Extending-sol#magi)

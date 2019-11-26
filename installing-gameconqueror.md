# Installing scanmem/gameconqueror

**scanmem** is the commandline utility which let you search from the commandline for values in memory<br> **gameconqueror** is a shiny gui(graphical user interface) which uses scanmem to help you cheating.

You may try to install scanmem/gameconqueror using your distributions package system.<br>
This would be the easiest way to install **gameconqueror**.<br>
The downside of this way of installation is getting an "outdated" version which may lacks some improvement.<br>
For debian the following steps are necessary:
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install gameconqueror
```
As gameconqueror is depending on scanmem the commands above will also install scanmem.

## Documentation of build process
Although the process of compiling scanmem/gameconqueror is already briefly explained in the [documentation](https://github.com/scanmem/scanmem#build-requirements) I copied parts of the original documentation and added some steps which may need additional attention.

To read documentation:
* man scanmem
* man gameconqueror
* scanmem --help
* enter help at the scanmem prompt
* use the interactive help of GameConqueror

## Build Requirements

The build requires autotools-dev, libtool, libreadline-dev, intltool, and python.<br>
This dependencies would be installed automatically if you install gameconqueror as described above.

If you did not want to install scanmem/gameconqueror using your distributions package system you must install the requirements manually.<br>
For debian the following steps are necessary:
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install autotools-dev libtool libreadline-dev intltool python
```

(work in progress, not finished yet, sorry)


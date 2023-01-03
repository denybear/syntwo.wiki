Welcome to the syntwo wiki!

## Install syntwo
Do the following steps in order to install syntwo

1. Install fluidsynth library

		sudo apt install fluidsynth


After install, it may be that fluidsynth is not the right version (< 2.2.0). This is bad as syntwo requires fluidsynth > 2.2.0
If this is the case, get the latest stable version of fluidsynth from [Github](https://github.com/FluidSynth/fluidsynth).
Then, follow [instructions](https://github.com/FluidSynth/fluidsynth/wiki/BuildingWithCMake#common-tips-for-compiling-from-source) to compile from source. Basically it is:

		cd fluidsynth-x.y.z/
		mkdir build
		cd build
		cmake .. -Denable-alsa=1
		make install

While doing cmake .. you may get an error saying that glib-2.0 and gthread-2.0 are not intalled. In this case, you need to do an extra step before cmake .. :

		sudo apt install libgtk2.0-dev
		cmake ..

If you get an error because you don't have sufficient priviledges to do make install then use sudo:

		sudo make install


Note that `cmake .. -Denable-alsa=1` allows to install alsa driver for Fluidsynth. However, you should make sure you have the alsa development libraries installed first (`libasound2-dev`), otherwise alsa driver may not be installed.

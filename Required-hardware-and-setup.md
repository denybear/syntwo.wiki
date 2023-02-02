# Hardware
My own hardware is the following:

* Raspberry PI : 3B headless
* Korg nanoKontrol 2 connected to raspi via USB (USB MIDI)
* (optional) soundcard connected to audio IN and OUT: mine is an Alesis IO2
Of course, any model of Raspberry greater or equal to 3B should work. Similarly, any USB soundcard will work. No USB soundcard will work either, as raspberry pi also has built-in audio outputs, via Headphones and HDMI.
Actually, the only must-have piece of hardware for this project is the Korg nanoKontrol 2. 

# Setup
## Install OS
irst, you need to setup a "headless" Raspi. You can refer to [raspberry pi official website](https://www.raspberrypi.org/) for this.   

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

2. Create a songs directory as well as soudfonts and save under /home/pi  

		mkdir songs
		mkdir soundfonts
		mkdir save

**songs** directory will hold your midi songs. **soundfonts** directory will hold your soundfonts. **save** directory will hold your saves.    
In order for syntwo to work, you need AT LEAST to have 1 midi file in songs directory, called 00*, and 1 sf2 file in soundfonts directory, called 00*. 
   
save directory shall be empty.    

3. Copy the files to your /home/pi folder (sorry, I was too lazy to create a syntwo directory)
* syntwo.sh
* syntwo.a

Basically syntwo.sh checks whether you have a Korg nanoKontrol 2 attached to your raspi. If yes, then syntwo.a is launched.


4. Define crontab to automatically run synthiboocli.sh at each boot  

		crontab -e

then add the following line at the end of the crontab table:  

	@reboot sh /home/pi/syntwo.sh  

remember to save (ctrl-O) and exit (ctrl-X).  

5. Just to make sure you did not mess with crontab, check what you have done  

		crontab -l

your line should be there.  
Once this is done, you can reboot your headless PI, everything should work fine...
  
	sudo reboot now
   
    
In case you want to have a system running both syntwo and synthiboocli altogether, you can use the `synthiboocli.sh` batch in the [synthi git](https://github.com/denybear/synthi).


## Changing syntwo.sh parameters to match your soundcard
Have a look at the following (which is part of syntwo):
basically it searches whether you have a midi device called nanokontrol, a device call launchpad, a sound card called io2 and a soundcard called headphones (always present in raspi 3!). If the device is not there, then the corresponding variable is empty.    
We use this to determine which soundcard should be used with syntwo.    
We also use this to check that Korg nanoKontrol 2 is actually plugged before launching syntwo.a    


	nanokontrol=$( amidi -l | grep nanoKONTROL2 | awk -F ' ' '{print $2}')
	launchpad=$( amidi -l | grep Launchpad | awk -F ' ' '{print $2}')
	headphones=$( aplay -L | grep plughw:CARD=Headphones | awk -F ',' '{print $1}')
	io2=$( aplay -L | grep plughw:CARD=io2 | awk -F ',' '{print $1}')
	
	echo "nanokontrol : $nanokontrol"
	echo "launchpad: $launchpad"
	echo "headphones: $headphones"
	echo "io2: $io2"
	
	if [ -z "$io2" ];
	then
		soundcard=$headphones
		device="hw:Headphones"
	else
		soundcard=$io2
		device="hw:io2"
	fi

	if [ -n "$nanokontrol" ];
	then
	# launch syntwo
		echo "OK"
		/home/pi/syntwo.a $soundcard $nanokontrol
	else
		echo "NOK";
	fi

# Korg nanoKontrol 2 hardware setup
You also need to setup nanoKontrol hardware the proper way for syntwo to work fine.    

Basically, settings that are used are factory settings, then use KORG Kontrol Editor software to make the following changes:    

These keys should be in TOGGLE MODE:    
* each channels' (M)ute key
* each channels' (S)olo key
* each channels' (R)ec key
* CYCLE key

The other keys should be set in MOMENTARY MODE.    
I have put the my own nanoKontrol 2 settings file (under Korg's Kontrol Editor software format) in the repository so you can use it.   


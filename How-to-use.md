# Selecting a song, a save, a soundfont
## Naming of songs and soundfonts
Songs (.mid) and Soundfonts (.sf2) shall be present respectively in the ./songs and ./soundfonts directories.

Songs and soundfonts are numbered using an hexadecimal number between 00 and FF; ([here](https://en.wikipedia.org/wiki/Hexadecimal) to learn more about hex).    
That is, syntwo will load the midi file whose filename starts with the specified hexadecimal number. 8-bit number allow to support upto 255 different midi files (from 00 to FF). By default, midi number 00* is loaded at syntwo's startup.    
Same with soundfonts, you can have upto 255 different soundfonts, and by default soundfont number 00* is loaded at syntwo's startup.    

## Adding more midi files and soundfont files
### Midi files
Midi files can be added to ./songs directory.    
Midi files shall be named with a unique file number as the 2 first letter of the filename; this file number is in hexadecimal, from 00 to FF. As an example:
* 00_defaultsong.mid
* 01-othersong.mid
* fd othersong.mid
* FEanothersong.mid
* ff_lastsong.mid    

Note that caps in the filenumber don't matter; Only the first 2 letters are taken into account; so filenumber can be followed by space ( ), hyphen (-), underscore (_) or anything you like to properly separate the filenumber from actual name.

### Soundfont files
SF2 files can be added to ./soundfonts directory.    
SF2 files shall be named with a unique file number as the 2 first letter of the filename; this file number is in hexadecimal, from 00 to 0F. As an example:
* 00_defaultsoundfont.sf2
* 01-othersoundfont.sf2
* 0a othersoundfont.sf2
* 3Eanothersoundfont.sf2
* ff_lastsoundfont.sf2    

Note that caps in the filenumber don't matter; Only the first 2 letters are taken into account; so filenumber can be followed by space ( ), hyphen (-), underscore (_) or anything you like to properly separate the filenumber from actual name.    

## user interface
![](https://github.com/denybear/syntwo/blob/main/pic/Picture5.png)

### shift key
CYCLE key is used as a shift key.
Pressing CYCLE once enables shift. Pressing CYCLE another time disables shift.    
You don't need to hold CYCLE key to enable shift; just press once to enable, a second time to disable, a third time to enable again, etc.    

### track keys
By default, song 00* and soundfont 00* are selected at startup.
* When shift key is disabled (ie. no shift), another song number can be selected by pressing by pressing > to increment song number, < to decrement song number.
* When shift key is enabled, another soundfont (SF2 file) number can be selected by pressing by pressing > to increment soundfont number, < to decrement soundfont number.
* for both types of files, you cannot go above FF or below 00 (reminder: file numbering is done in hexadecimal).
* if some settings have been previously saved for a song (by pressing RECORD key), these are automatically loaded with the song. Saves are in the ./save directory, and each save as the same number as its related song.    

# Loading / playing, stopping, saving
## user interface
![](https://github.com/denybear/syntwo/blob/main/pic/Picture3.png)
### play key
Pressing this key will do the following:
* load song number XX, in case it is not in memory already
* load save number XX, in case it is not in memory already
* load soundfont number YY, in case it is not in memory already    
* play the song using the soundfont, and with the settings defined in the save

Note that XX and YY (song number and soundfont number) are modified using track keys, see above.
### stop key
Pressing this key stops the song.    
Pressing play key will play the song again, from the beginning.    
### record key (save key)
Pressing this key saves the settings for the current song.    
Suppose you have tweaked the volume and panning of the different midi channels, and you are happy with the result. Pressing save key (ie. record key) saves the volume and panning settings for the song. It also saves the markers for the songs, as well as BPM and overall volume (fluidsynth gain).

# Midi channel controls
## user interface
Each midi song is divided in 16 channels (1 to 16).    
Each channel corresponds a an instrument, or a set of instruments.    
Each channel can have its own panning and volume setting, independently from the other channels. This is very useful if you feel a channel is too loud/soft compared to others. Channels can also be solo-ed or muted.
![](https://github.com/denybear/syntwo/blob/main/pic/Picture1.png)
### knob
Knob controls panning (right-left) for the corresponding channel
### slider
Slider controls volume (from 0 to max) for the corresponding channel
### mute key
Pressing this key will mute the corresponding channel
### solo key
Pressing this key will solo the corresponding channel, ie. mute all the other channels
### rec key
This key acts as a SHIFT key. Pressing once enables shift, pressing a 2nd time disables shift, a 3rd time enables shift, etc. You should not hold this key while pressing other keys.    
When shift is disabled, controls address channels from 1 to 8.    
When shift is enabled, controls address channels from 9 to 16.




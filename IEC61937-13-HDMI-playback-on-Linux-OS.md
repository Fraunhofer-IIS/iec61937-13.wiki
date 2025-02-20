The scope of this page is to show how to play an IEC61937-13 data bursts file on Linux OS in HDMI passthrough mode to a connected HDMI sink device supporting the MPEG-H decoding.

![iec61937-13_linux_playback](img_iec61937-13_linux_playback.png)

## Requirements
- _aplay_ command-line tool
   - if not installed on your Linux OS, _aplay_ can be usually found as part of the _alsa-utils_ package
- Nvidia graphic card with HDMI output 
   - please note that the following instructions may also work with other graphic cards than Nvidia
- MPEG-H capable HDMI sink devices
   - please find the available devices supporting MPEG-H [here][trademark]

## Test PCM playback

Before playing an IEC61937-13 data bursts file in HDMI passthrough mode verify the PCM playback.

First find the right device to be used:
```sh
$ aplay -L
``` 
The output could look like:
```
...
surround71:CARD=PCH,DEV=0
    HDA Intel PCH, ALC1220 Analog
    7.1 Surround output to Front, Center, Side, Rear and Woofer speakers
iec958:CARD=PCH,DEV=0
    HDA Intel PCH, ALC1220 Digital
    IEC958 (S/PDIF) Digital Audio Output
hdmi:CARD=NVidia,DEV=0
    HDA NVidia, HDMI 0
    HDMI Audio Output
hdmi:CARD=NVidia,DEV=1
    HDA NVidia, HDMI 1
    HDMI Audio Output
hdmi:CARD=NVidia,DEV=2
    HDA NVidia, HDMI 2
    HDMI Audio Output
...
```

In our case we use _hdmi:CARD=NVidia,DEV=1_ device to verify that the PCM playback to a connected HDMI sink device works:
```sh
$ aplay -D hdmi:CARD=NVidia,DEV=1 some_2ch_48000Hz_test_file.wav
```

If the connected HDMI sink device can produce audio output then the selected device is correct. If there is no audio output, please select another device prefixed with  _hdmi:_ and try again.
> Depending on the used sound system configuration on your Linux OS the desired audio output device maybe be blocked by a system process. Try to reconfigure your sound system to use a different audio output device to make the desired audio output device available for our IEC61937-13 playback test.   

## IEC61937-13 passthrough playback

After we found the right audio output device, we can play an IEC61937-13 data burst file (e.g. generated with [IEC61937-13 encoder program](IEC61937-13-encoder-example)):
```sh
$ aplay -D hdmi:CARD=NVidia,DEV=1,AES0=06 -f S16_LE -c2 -r192000 out.raw
```
> Note the **AES=06** parameter. This parameter configures the ALSA output to run in bitstream mode.

> _-f S16_LE_ defines the byte order format of the _out.raw_ file. In our case it's little endian.

> _-c2 -r192000_ defines the used IEC61937-13 sampling rate factor in the _out.raw_ file. In our case it's 4x. If you want to play the IEC61937-13 data bursts file generated in 16x sampling rate mode, you will need to use _-c8 -r192000_ instead.


[trademark]: https://mpegh.com/trademark/

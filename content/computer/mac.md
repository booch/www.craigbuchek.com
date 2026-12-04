---
title: Mac mini
---

This is the setup for my Mac mini, running through my TV. I have the original Mac mini, using a 1.42 GHz PowerPC G4 CPU. I bought it the day they announced the mini.

## Video Output

I had to use [SwitchResX](http://www.madrau.com/index.html) to get the Mac to output 1080p, so that it would display in the native resolution of my Samsung LN40A530 TV. I couldn't get the TV to accept 1080p on the HDMI input that allows computer connections, so I had to settle for using the VGA connection.

The picture looks pretty good, and the TV doesn't have to do any interpolation -- each pixel output from the Mac is shown exactly as the Mac intended, and the picture covers the entire display.

## Audio Output

The original Mac mini only has stereo output. So I pipe that out to the TV via 1/8" mini plug to the RCA input.

I'd like to upgrade the mini to a newer model that supports 5.1 digital output. Not sure if/how I could get that to work with the TV, but I've got a couple 5.1 receivers in the basement I could use.

## HDTV Input

I've got an EyeTV 500 and an EyeTV Hybrid. Both support over-the-air digital TV reception. I've got the EyeTV 2.3 program -- I've not yet decided to spend the money on version 3.0 of the program. The program does a good job, but the recordings take up a lot of space. With only an 80 GB hard drive, there's not much space available. I need to set things up to store the videos on my server.

I need to look into [this info on scripting of EyeTV](http://bbs.applescript.net/viewtopic.php?id=19232) to allow compressing and moving files.

## DVD Ripping

I need to get [Handbrake](http://handbrake.m0k.org/) to pull DVD files onto the hard drive and convert them to H.264 encoding, and [MacTheRipper](http://www.mactheripper.org/) to decrypt the files.

## TiVo Integration

I'm using [TivoDecode Manager](http://tdm.sourceforge.net/) to download shows from my TiVo. It can record them directly as MPEG2, or convert them to MPEG4. The latter takes quite a bit of time, but saves on space.

When saving as MPEG2, the files display in the resolution they were recorded. This is usually something like 320x480, which means that the pixels are not square. The playback program (VLC) assumes that they are, so I have to manually stretch the video output window. This means that I can't do full-screen.

When saving as MPEG4, the files are set with a given resolution. This is probably OK, since all the recordings are from analog signals.

## MythTV

I need to see if I can use the Mac mini as a MythTV front end.

## Front Row

My Mac did not come with Front Row. I'd like to see if I can get it to run anyway.

## Ogg Support

Need to install [XiphQT](http://xiph.org/quicktime/) to allow iTunes, QuickTime, and iMovie to support Ogg Vorbis and Theora formats. Follow [these instructions](http://en.wikibooks.org/wiki/Using_iTunes/Ogg_in_iTunes) to associate OGG files with iTunes.

Follow [this procedure](http://www.simplehelp.net/2008/06/12/how-to-play-flac-files-in-itunes/) to add FLAC support.

Need to install [Perian](http://perian.org/#detail) to allow iTunes and QuickTime to play more formats, such as Ogg, WMA, AVI, and FLV.

Also install [Flip4Mac](http://www.microsoft.com/windows/windowsmedia/player/wmcomponents.mspx) to get WMV support.

## Mac OS X 10.5

I need to upgrade the Mac mini to Leopard.

## Software To Install

- [Coda](http://www.panic.com/coda/) HTML + CSS editor
- [MultiClutch](http://wcrawford.org/2008/02/28/everytime-i-think-about-you-i-touch-my-cell/) - enables multi-touch gestures to perform shortcuts
- [XBMC](http://xbmc.org/) media center
- [Plex](http://plexapp.com/) media center
- [Boxee](http://boxee.tv/) "social" media center (based on XBMC) - downloads content from web sites
- [iStat menus](http://islayer.com/apps/istatmenus/) - CPU, RAM, network, temps, etc.
- [Temperature Monitor](http://www.bresink.de/osx/TemperatureMonitor.html) - monitor all sensors (other monitoring tools available from same company)

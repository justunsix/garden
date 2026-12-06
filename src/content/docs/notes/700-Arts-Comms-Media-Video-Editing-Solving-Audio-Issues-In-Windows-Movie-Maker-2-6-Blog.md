---
date: 2010-12-17
filetags: ":creative:digital-information-technology:audio:microsoft:microsoft-windows:movie:moviemaker:operating-system:quality:troubleshooting:windows:windows-movie-maker:windows-xp:epubnote:blog:"
id: b4eb39bb-b8fe-45de-af7e-e108e308a8ad
title: Fix Audio Quality Issues in Windows Movie Maker 2.6
---

​# Fix Audio Quality Issues in Windows Movie Maker 2.6 If you are
experiencing low, degraded, or bad audio quality in the movies you
created in Windows Movie Maker 2.6 (MM 2.6), check out possible
solutions below. The solutions are aimed at when you are adding audio to
a movie such as adding soundtracks with wav and mp3 files. The quality
of these input audio files may be high, but for some reason the output
file (movie file you save) and the movie preview (storyboard or
timeline) in MM has worse audio quality than the audio files you used
for the soundtrack of the movie.

## Check existing codecs

Playback issues for movies are often related to codecs installed on your
machine. Codecs are likely the cause of most sound input issues since MM
may use different codecs for playback when the audio files are in your
collections as supposed to when the audio file is now part of your
soundtrack. Solving issues with codecs is difficult since everyone
computer will have different ones installed and being used during the MM
preview and playback. Possible solutions are:

1.  Observe if codec icons show up during movie playback or preview.
    Check the options for these codec icons.
2.  Change audio codecs: you could uninstall audio codecs being used and
    use the Window defaults or install new audio codecs.
3.  For advanced users, use a tool like
    [G-Spot](http://www.headbands.com/gspot/) and check if you have the
    required codecs for an audio file installed.

## Check Windows Movie Maker filters

In Windows Movie Maker, try going to "Tools \> Options \> Compatibility"
and unchecking all the filters ending in .ax. It is possible these .ax
filters are causing low audio quality in the movie preview and saving.
This solution is common if you have installed a bunch of new codecs and
filters. Also, if audio quality was fine before and now is low, it may
be due to installation of new filters.

## When saving the movie…

### Check audio export settings during saving of movie

After you have completed your editing in MM and are ready to save your
movie, look in "other settings" and select the appropriate audio
settings. Note configuration of settings may work best with WMV output
and may not solve problems with people saving to DV formats.

### Convert soundtrack files to stereo or use alternative profiles when saving

Use alternative output file profiles (either the Windows Movie Maker
defaults or custom profiles) within MM when saving the movie. Sometimes
your audio may be configured to be mono only or stereo only which
affects the soundtrack in the saved movie. WMV formats may allow more
customization.

## Audio file tuning

Here are possible solutions to common audio problems. They may not be
useful if you really have codec issues, but can work if there are
problems with the audio files used for your movie soundtrack.

- If using MP3s, convert MP3s to wav. Use
  [Audacity](http://audacity.source.mde.net/)/[TMPGEnc](http://www.tmpgenc.net/)
  if you need to convert audio channels on sound files (e.g. mp3, wav)
  used in your soundtrack.
- Play around with MP3 bitrate: e.g. if MP3 is at 256Khz, reduce it to
  192Kbps @ 44.1kHz.

## References

- Post about audio channels at [Audacity
  forums](http://forum.audacityteam.md/viewtopic.php?f=26&t=24508)
- Low [audio volume from live windows movie
  maker](http://social.answers.microsoft.com/Forums/en-US/wlmedia/thread/7f6984aa-b105-4a70-84fd-23bb52e8ff0a%20http:/social.answers.microsoft.com/Forums/en-US/wlmedia/thread/7f6984aa-b105-4a70-84fd-23bb52e8ff0a)
  at Microsoft Social Answers
- [Checking
  codecs](http://www.windowsmoviemakers.net/Forums/ShowPost.aspx?PostID=73136)
  at Windows Movie Makers.net
- [http://www.papajohn.org/](http://www.papajohn.md/) Check the Problem
  Solving \> Audio Issues page

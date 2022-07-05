<img src="/EnvelopSound/EnvelopForLive/wiki/media/E4L-Stem-Export.png" alt="E4L Stem Export" height="188" />

**E4L Stem Export** is a utility device that can be used to facilitate exporting the output of the decoder section on the [[E4L Master Bus]] device via Ableton's native *Export Audio/Video* workflow.

This is just a utility device, it performs no actual audio processing. It is recommended to place an instance of the **E4L Stem Export** on the track which contains your [[E4L Master Bus]]. Make sure that it is added after the master bus.

Use the **Stem Channels** dropdown to choose how many stems you wish to export. This is typically a function of what decoder you are using in the [[E4L Master Bus]]. For instance, if you're using a *Quad* decoder you would want to export 4 stem channels, the *Octo* decoder would export 8, and the full *AmbiX* decoder would export 16. **Stem Channels** are always a multiple of two, as Ableton exports the stems in stereo pairs. If you have an odd number of decoder channels, round up.

### Export Procedure

1. Click **Create Tracks** to automatically create a set of Ableton dummy tracks for stem export. These tracks will be automatically configured to receive the output from the [[E4L Master Bus]] decoder channels. No changes to channel settings or routing should be necessary. The Ableton tracks will be named *E4L Stem 1-2*, *E4L Stem 3-4*, etc.

   <img src="/EnvelopSound/EnvelopForLive/wiki/media/E4L-Stem-Export-Dummies.png" alt="E4L Stem Export Dummy Tracks" height="201" />

2. Select all the dummy stem tracks that you wish to export, using shift-click.

   <img src="/EnvelopSound/EnvelopForLive/wiki/media/E4L-Stem-Export-Select-Tracks.png" alt="E4L Stem Export Select Tracks" height="40" />

3. Now, select *Export Audio/Video* from the Ableton *File* menu, and use the *Selected Tracks Only* option in the **Rendered Track** dropdown.

   <img src="/EnvelopSound/EnvelopForLive/wiki/media/E4L-Stem-Export-Settings.png" alt="E4L Stem Export Select Tracks" height="642" />

4. Your stems will now be rendered to your file system with the name you selected and the suffixes *E4L Stem 1-2*, ...

   <img src="/EnvelopSound/EnvelopForLive/wiki/media/E4L-Stem-Export-Finder.png" alt="E4L Stem Export Output Files" height="315" />

### Merging Output Stems

One typical workflow is to use the *AmbiX* decoder setting with 16 stem channels to create a full 3rd-order Ambisonics render of your project.  The 8 separate stems may be merged using the following Terminal command with `ffmpeg` from the folder where your stems were exported.

```
% NAME="<file name prefix>"; ffmpeg \
  -i "$NAME E4L Stem 1-2.wav" \
  -i "$NAME E4L Stem 3-4.wav" \
  -i "$NAME E4L Stem 5-6.wav" \
  -i "$NAME E4L Stem 7-8.wav" \
  -i "$NAME E4L Stem 9-10.wav" \
  -i "$NAME E4L Stem 11-12.wav" \
  -i "$NAME E4L Stem 13-14.wav" \
  -i "$NAME E4L Stem 15-16.wav" \
  -filter_complex "[0:a][1:a][2:a][3:a][4:a][5:a][6:a][7:a] amerge=inputs=8[a]" \
  -map "[a]" output.wav
```

The resulting `output.wav` is a single 16-channel 3rd-order Ambisonics file.

### Cleanup

When you are done with your export, if you wish to clean up your project you may optionally click **Delete Tracks** to remove the auto-generated dummy tracks. It is also perfectly fine to delete or rename the stem tracks manually. Note that if you have renamed the stem tracks, the output filenames will be different from what is shown above.
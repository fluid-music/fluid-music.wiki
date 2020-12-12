DAWs have small but consequential differences in how they implement features. Sometimes I have to reverse engineer these details in an effort to make sure that the different fluid-music output formats are as close to each other as possible. 

## Volume and Panning

Panning automation works in reaper:
- The automation value and the knob values are effectively added together, (but limited to the [-1,1] range, obviously)
- If the pan knob is %100 left, and the automation value is %100 right, the result is center.

Volume Automation in reaper:
- Track volume and volume automation each have their own value. The two gain/voltage/multipliers are multiplied together
- If the fader is set to -infdb (voltage = 0), and the automation is set to +6 db (voltage ~= 2)  the output will be 0.
- This is the same as multiplying by one then the other, which is how `sessionoFluidMessage` is currently implemented

Width Automation in reaper:
- Behaves as if the "Stereo Pan" width knob and the width automation happen in parallel. 
  - Could be implemented as two bipolar control signals that are multiplied by each other before configuring the width parameter
  - Could also be implemented as two width parameters in parallel (I think the order is arbitrary because `x*y==y*x`)
- When deserializing to a `.tracktionEdit`, this is emulated in C++ via a custom rack that is added to each track

## VSTs

I have a dedicated repo that I used to reverse engineer how Reaper stores VST state [CharlesHolbrow/vst-chunk-inspector](https://github.comCharlesHolbrow/vst-chunk-inspector).

## Sends and Receives

Reaper: RPP send/receive format is described in the [rppp code](https://github.com/CharlesHolbrow/rppp/blob/d677b9b858188b71ecf6417c6aaf36055f573847/src/reaper-objects.js#L61-L85). 

## Buses, Track Folders, and Submixes

Reaper:
- Reaper's `ISBUS` struct controlls track grouping behavior
- The results of my reverse engineering the `ISBUS` struct are documented in this [rppp issue](https://github.com/CharlesHolbrow/rppp/issues/7)

Tracktion:
- `te::FolderTrack` (derives from `te::Track`) 
    - Created with `FolderTrack::Ptr Edit::insertNewFolderTrack (TrackInsertPoint insertPoint, SelectionManager* sm, bool asSubmix)`
    - Can be created in one of two different modes - a standard FolderTrack, and a Submix
    - Children of a non-submix `FolderTrack`s effectively have VCAs. Non-submix folder tracks are not buses, and cannot contain effects or plugins. 
    - Submix Folder tracks are similar to Reaper Buses. Unlike Reaper's bus tracks, Submix folder tracks cannot contain clip content like audio or midi clips. 
- `te::AudioTrack` (derives from `te::ClipTrack`) 
    - `AudioTrack`s are the basic track type, and they supports both audio and midi clips.
    - Unlike reaper tracks, tracktion `AudioTrack` instances cannot have children/sub-tracks.

## Cross-Platform file references
Reaper: 
- On MacOS, I tried replacing a (relative, not absolute) `SOURCE` `FILE` filepath with a Windows style path. Reaper was still able to find the file correctly

Tracktion:
- Requires testing
# Main Objectives and Ideas

1. Make it trivially easy to render and publish music videos combining **DAW style timeline** (Edit decision list, with VSTs etc) and **procedural content**.
1. Rendering should work for both music (Tracktion Engine) and video (OpenFrameworks). 
1. others?

Ideally, the toolkit would be flexible to allow new forms of production, for example
- the 800,000 year piece
- Cybernetic Production (feedback loops with AB testing and evolving content)

## Embedding control info in a `.tracktionedit` file

Tools to consider:
- MIDI sysex
  - PRO: Simple, guaranteed to work with Waveform and tracktion engine unmodified
  - Could potentially 
- SDIF - Sound Data Interchange Format
  - This seems to be pretty much what we want 
- Spotify's Native Format
  - [NFParam](https://github.com/spotify/NFParam) is worth looking at
- Nikhil's suggestion was to subclass `te::WaveAudioClip`, `te::MidiClip` or `te::AudioTrack`
  - PRO: Could be combined with SDIF of similar
  - Our software can use the sub class, but Tracktion Waveform will use its own base class. Need to test that when Waveform saves a .tracktionedit it does not overwrite the data. For example, if the structure looks like this, will Waveform remove `<CUSTOM_THINGY/>` when saving? This does not happen at the root level of the XML structure, but things could get complicated at the clip level. 
```
<AUDIOCLIP>
<CUSTOM_THINGY/>
</AUDIOCLIP>
```
## Other Stuff

Add me...
Some things to think about
- How to embed control information?
- Render many derivative versions or variations of a piece
  - Other fun procedural content stuff
- Timeline for rendering content with OpenFrameworks kind of like ofTimeline 
- Use as a source for open frameworks stuff
- ...others?


##

# Main Objectives and Ideas

1. Make it trivially easy to render and publish music videos combining **DAW style timeline** (Edit decision list, with VSTs etc) and **procedural content**.
1. Rendering should work for both music (Tracktion Engine) and video (OpenFrameworks). 
1. others?

Ideally, the toolkit would be flexible to allow new forms of production, for example
- The 800,000 year piece
- Cybernetic Production (feedback loops with AB testing and evolving content)

## Embedding control info in a `.tracktionedit`

Tools to consider:
- MIDI sysex
  - PRO: Simple, guaranteed to work (and playback) with Waveform and with Tracktion Engine
  - Will this bloat the `.tracktionedit` file? 
- Overloading pitch bend messages.
  - PRO: can see the values in the editor,
  - CON: incoming messages may not arrive on exactly the same frame. Need to manage timing. 
- SDIF - Sound Data Interchange Format
  - This seems to be pretty much what we want, but we have to trick Waveform into playing it somehow. 
- Spotify's Native Format, for example [NFParam](https://github.com/spotify/NFParam) has some overlap with SDIF.
  - NFParam is clean and simple, but made primarily continuous parameters.
  - I want something that I can embed matrices or quaternions in for storing AR paths. 
- Nikhil's suggestion was to subclass `te::WaveAudioClip`, `te::MidiClip`, `te::AudioTrack`, or similar
  - PRO: Could be combined with SDIF of similar
  - Our software can use the sub class, but Tracktion Waveform will use its own base class. Need to test that when Waveform saves a .tracktionedit it does not overwrite the data. For example, if the structure looks like this, will Waveform remove `<CUSTOM_THINGY/>` when saving?

```xml
<AUDIOCLIP>
<CUSTOM_THINGY/>
</AUDIOCLIP>
```

At the root level of the XML structure, XML elements unknown to Waveform are preserved (on save, etc), but things could get complicated at the clip/track level. For example if we split the clip, and then save will the extra control parameters be preserved? Perhaps the extra control parameters could be embedded inside midi notes, which (by default) look like this:

```xml
<MIDICLIP name="Hello" start="0.0" length="6.0" offset="0.0" id="1016" sync="0" colour="ffff0000" currentTake="0" speed="1.0" groupID="1002">
...
<SEQUENCE ver="1" channelNumber="1">
        <NOTE p="40" b="0.0" l="2.0" v="127" c="0"/>
        <NOTE p="49" b="4.0" l="4.0" v="127" c="0"/>
        <NOTE p="53" b="2.0" l="2.0" v="127" c="0"/>
</SEQUENCE>
</MIDICLIP>
```

## Other Stuff

Add me...

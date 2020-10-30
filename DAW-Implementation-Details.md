DAWs have small but consequential differences in how they implement features. Sometimes I have to reverse engineer these details in an effort to make sure that the different fluid-music output formats are as close to each other as possible. 

## Volume and Panning

Panning automation works in reaper:
- The automation value and the knob values are effectively added together, (but limited to the [-1,1] range, obviously)
- If the pan knob is %100 left, and the automation value is %100 right, the result is center. This is NOT how `tracksToFluidMessage` is currently implemented.  In `tracksToFluidMessage` the two panning values are applied sequentially, and the example above the output would be muted.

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

## Sends/Receives

Reaper: RPP send/receive format is described in the [rppp code](https://github.com/CharlesHolbrow/rppp/blob/d677b9b858188b71ecf6417c6aaf36055f573847/src/reaper-objects.js#L61-L85). 
# Main Objectives and Ideas

1. Make it trivially easy to render and publish music videos combining **DAW style timeline** (Edit decision list, with VSTs etc) and **procedural content**.
1. Rendering should work for **music** (Tracktion Engine) 
1. Rendering should work for **video** (OpenFrameworks)
    - TODO: for offline video rendering, we want to fire a custom callback inside the render. This will be responsible for updating OpenFrameworks, and rendering a video frame. Where is the best place to insert this callback?
1. others?

Ideally, the toolkit would be flexible to allow new forms of production, for example
- The 800,000 year piece
- Cybernetic Production (feedback loops with AB testing and evolving content)

# Short Term Goals

- record and playback OSC
  - Currently the app structure assumes that we run one command, and then exit. We want to run this more like a daemon. Instead of calling quit() after all command line argument are handled, we have to handle the lifetime of the the application. Charles will do this on the `playback` branch. 
# Main Objectives and Ideas

1. Make it trivially easy to render and publish music videos combining **DAW style timeline** (Edit decision list, with VSTs etc) and **procedural content**.
1. Rendering should work for **music** (Tracktion Engine) 
1. Rendering should work for **video** (OpenFrameworks)
    - TODO: for offline video rendering, we want to fire a custom callback inside the render. This will be responsible for updating OpenFrameworks, and rendering a video frame. Where is the best place to insert this callback?
1. others?

Ideally, the toolkit would be flexible to allow new forms of production, for example
- The 800,000 year piece
- Cybernetic Production (feedback loops with AB testing and evolving content)

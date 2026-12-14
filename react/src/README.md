# Canvas Engine | WebGPU & WebGL
 
I believe the web is the next frontier for creative tooling. It offers fast, hands-on use with nothing to download.
Loops, videos, and stills are great for sharing work.
What designers often lack is a procedural tool where the work doesn't have to be a fixed loop, but can be an ever-evolving environment.
 
As someone who has relied on design tools for years, I want to add the features I wish other tools had.
The technology in this version isn't novel, but the way it's meant to enable designers might be!
 
My first attempt at this was a [Canvas 2.5D engine](https://github.com/EfeOzalpp/butterfly-effect/tree/main/app/src/scene-canvas), which runs [Butterfly Effect](https://butterflyeff3ct.online/) today. This folder is the next step: a WebGPU version, with WebGL2 as a fallback. Each signal and pass has its own lifecycle, because each depends on different things.
 
## Technical philosophy
 
- **Passes:** each declares its cache and the signals that invalidate it.
- **Stable signals:** per canvas (layout, allocation, projection), global (one shared window listener), and GPU lifetime (lost or restored, with no pass involved).
- **Pass signals:** state owned by a single pass.
- **Meta signals:** canvas visibility, z-index, size, and open/close, applied to the element with no GPU work.
- **Math caches:** keyed by their spec.
- **Notation and diffing:** the notation gives tool builders a format to work with, and diffing it would enable granular caching wherever that's cheaper than recalculating.
 
## In the future
 
I'd like to enable 3D graphics without losing the engine's painterly nature. I want assets defined by coordinates, closer to Rhino's NURBS modeling, where a few control points describe a smooth surface at any resolution.
The pipeline I'm aiming for: notation is written and parsed, the engine's calculations run in WebAssembly as one batch, and the result is rendered through WebGPU or WebGL.
None of these techniques is new on its own. What I think can be new is what they give people: living procedural worlds and the ability to make assets, all authored without code.
 
It's especially exciting to imagine how a VR version of this web program might be used, potentially placing users inside their worlds as creators.
It's still in its early phase, and not all features and capabilities exist yet.
 

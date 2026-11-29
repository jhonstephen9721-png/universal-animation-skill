# Decision Tree

Use the first matching branch to select an implementation path.

```text
User request
│
├─ “Claymation” / “clay” / “puppet” / “stop-motion"
│  ├─ Physical production: stop-motion capture, controlled lighting,
│  │  incremental frame changes, onion-skin, 12 fps or source-specified fps.
│  └─ Digital fallback: Blender proxy or frame-by-frame 3D look.
│
├─ “History documentary” / “history” / “chronicle”
│  ├─ Produce factual outline with verified dates and source notes.
│  ├─ Create cold-open to legacy beat sheet.
│  ├─ Select visual treatment: battle map, whiteboard, 2D reenactment,
│  │  archival reconstruction, motion graphics, or mixed animation.
│  ├─ Add uncertainty and source flags.
│  └─ If asked for references, point to youtube-channels.md.
│
├─ “YouTube cartoon” / “storytime” / “animated anecdote"
│  ├─ Route to personal-narrative / storytime 2D.
│  ├─ Choose quick, expressive 2D or illustrated reenactment.
│  ├─ Use channel directory only for aesthetic/pacing inspiration.
│  └─ Reject copied characters or exact proprietary style.
│
├─ “Horror animation” / “creepy” / “ghost story"
│  ├─ Use horror-storytelling.md beats.
│  ├─ Choose restrained reveal, negative space, and recurring visual motif.
│  ├─ Select 2D, 3D, WebGL, or live composite based on deliverable.
│  └─ Add warnings, reduced-motion behavior, and no unsafe strobing.
│
├─ “Data viz” / “chart animation” / “statistics"
│  ├─ Best: D3-style SVG or Plotly for interactive web data.
│  ├─ Mathematical or educational: Manim or Matplotlib.
│  ├─ React video: Remotion.
│  └─ Final video fallback: MoviePy or FFmpeg.
│
├─ “Logo” / “brand sting" / “splash"
│  ├─ 2–5 second loop: SVG/CSS or Lottie.
│  ├─ 3D sting: Blender or Three.js.
│  └─ React: Remotion or Framer Motion.
│
├─ “UI animation” / “micro-interaction"
│  ├─ React: Framer Motion.
│  ├─ DOM/CSS: CSS keyframes and transitions.
│  └─ Portable component: Lottie with timeline notes.
│
├─ “Math” / “science explainer"
│  ├─ Python-first: Manim.
│  ├─ Browser: SVG, Canvas, or Plotly.
│  └─ Recorded package: Remotion or MoviePy.
│
├─ “Pixel art” / “sprite" / “retro"
│  ├─ Generate frame sheet and limited palette.
│  ├─ Preview in Canvas or exported APNG/GIF/WebP.
│  └─ 3D fallback: voxel scene in Blender or Three.js.
│
├─ “Anime” / “chibi” / “cartoon"
│  ├─ Define production-safe original character language.
│  ├─ 2D rig: SVG/Lottie/Adobe Animate/Toon Boom.
│  └─ If asked for browser output: SVG/Canvas/CSS.
│
├─ “Isometric"
│  ├─ 3D: Blender or Three.js orthographic camera.
│  └─ 2D: layered SVG or Canvas in an isometric grid.
│
├─ “Lottie" / “JSON"
│  ├─ Confirm target runner and supported features.
│  ├─ Produce bodymovin-compatible JSON or exact vector source.
│  └─ Fallback to Animated SVG or CSS.
│
├─ “GIF" / “APNG” / “WebP" / “loop"
│  ├─ Choose dimensions and frame count.
│  ├─ Export or convert with FFmpeg/ImageMagick-compatible pipeline.
│  └─ Fallback: standalone HTML loop.
│
├─ “Blender” / “bpy” / “procedural 3D"
│  ├─ Produce complete Python script or scene setup.
│  ├─ Pin Blender version assumptions and external asset needs.
│  └─ Fallback: Three.js or rendered storyboard.
│
└─ “Unknown format"
   ├─ Ask one short clarification, only if needed.
   ├─ Default to 16:9, 60 seconds, and browser-native HTML/SVG/CSS.
   └─ Provide primary method and fallback.
```

## Exact route wording

- Claymation -> stop-motion/claymation toolchain; physical or Blender proxy.
- History documentary -> history mode; factual outline, beat sheet, visual style, source uncertainty, optional channel references.
- YouTube cartoon -> storytime 2D; channel-derived format and tone, no proprietary copying.
- Horror animation -> horror pacing; creepy visual treatment and accessibility checks.
- Data visualization -> motion graphics or Manim/matplotlib/Plotly pipeline.

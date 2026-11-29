# Animation Catalog

Use this master catalog to route any animation request to an appropriate technique and toolchain.

## Traditional and hand-made

- **Traditional / hand-drawn 2D (cel animation):** one of the original frame-by-frame families; use Toon Boom, TVPaint, or composited frame exports.
- **2D digital animation:** vector or raster frame-by-frame/tweened work in Toon Boom, TVPaint, Adobe Animate, or SVG/Canvas.
- **Rotoscoping:** trace or isolate real performance footage with compositing software and stylized raster/vector layers.
- **Stop-motion (puppet/object):** capture puppets or objects in incremental poses with a stop-motion capture tool, Dragonframe-style workflow, or Blender proxy.
- **Claymation / clay animation:** model expressive characters and move them incrementally under controlled lighting; capture in a stop-motion pipeline.
- **Cut-out animation:** animate jointed paper or flat digital pieces with Toon Boom, SVG, Adobe Animate, or a stop-motion camera.
- **Collage animation:** combine photos, prints, textures, and cut elements using compositing software or frame capture.
- **Pixilation:** frame live actors as moving still poses using a video camera and a high-quality stop-motion workflow.
- **Flipbook:** draw sequential physical pages and digitize them as an image sequence or video.
- **Puppetry (marionette/shadow):** perform physical puppets or shadows and capture them directly or composite in a 3D pipeline.
- **Sand animation:** manipulate sand under a light box and capture frames or live performance for video.
- **Paint-on-glass animation:** repaint a glass or digital plane for each frame, then export as an image sequence.
- **Erasure animation:** alter a drawing through erasing or redrawing and photograph every state; export as video.
- **Pinscreen animation:** displace screen pins and photograph a frame at a time, or simulate depth and highlights in 3D.
- **Drawn-on-film animation:** physically mark, scratch, or print directly onto film stock; scan or render a faithful digital simulation.

## 3D / CGI

- **3D CGI / computer animation:** build, rig, animate, light, and render assets in Blender or another 3D package.
- **Motion capture (mocap):** map human or facial performance data to a rig, clean and edit takes, then render in Blender or an engine.
- **Procedural/generative 3D:** generate geometry, motion, particles, or terrain through scripts and node graphs such as Blender `bpy` or geometry nodes.
- **Photorealistic rendering:** combine physically based modeling, lighting, cameras, and materials in Blender or a production renderer.
- **Low-poly/stylized 3D:** use simple geometry, flat shading, and bold outlines in Blender or Three.js.
- **Isometric 3D:** construct orthographic-style miniature worlds in Blender or Three.js and animate composition, reveals, or camera moves.

## Motion graphics and design

- **Motion graphics:** animate typography and graphic systems with After Effects, GSAP, Remotion, or Lottie.
- **Kinetic typography:** synchronize words and type layouts to voice and sound using After Effects, Remotion, CSS, or GSAP.
- **Infographic animation:** pair annotated data or facts with timed graphical reveals in SVG, After Effects, or Manim.
- **Whiteboard animation:** reveal hand-drawn diagrams and words sequentially using SVG, CSS, Canvas, or video drawing tools.
- **Vector animation:** animate Bézier paths and symbols in SVG, Adobe Animate, Lottie, or CSS.
- **UI micro-interaction:** express state change through restrained transitions in CSS, Framer Motion, or GSAP.
- **Logo sting / brand animation:** build a short reveal, morph, or 3D brand moment in SVG/CSS, Lottie, Blender, or After Effects.
- **Explainer animation:** combine story beats, diagrams, and narration using 2D vector, Manim, or motion graphics.
- **Data-visualization animation:** interpolate chart marks and transitions using D3-style SVG, Observable-style Canvas, Manim, Plotly, or Matplotlib.

## Genre and aesthetic styles

- **Anime:** use character-driven 2D layout, speed lines, impact frames, and controlled in-betweens in TVPaint, Toon Boom, or composited digital 2D.
- **Cartoon/Saturday-morning:** favor graphic shapes, snappy timing, clear silhouettes, and repeatable rigs in vector 2D or Lottie.
- **Chibi/super-deformed:** amplify proportions and expressive poses through vector character rigs or hand-drawn 2D.
- **Cutout/paper-cut style:** use jointed or layered flat shapes in SVG, Adobe Animate, or physical stop-motion capture.
- **Pixel art animation:** animate indexed-resolution sprites and limited palettes in Aseprite-style tools or Canvas.
- **Voxel animation:** build block-based models and animate transforms in Blender or a WebGL scene.
- **Minimalist/flat design:** simplify geometry, palette, and motion; implement in SVG, CSS, Lottie, or Manim.
- **Surreal/experimental:** combine discontinuous transitions and metaphorical imagery in mixed 2D, 3D, or WebGL.
- **Horror/creepy:** prioritize negative space, occlusion, unstable timing, silhouettes, and constrained reveal in 2D/3D/WebGL or video.
- **Documentary-style:** support claims with maps, period reconstructions, evidence inserts, and restrained motion graphics.
- **Educational/edutainment:** make concepts explicit with diagrams, repeated motifs, and a legible pedagogical sequence in 2D, Manim, or motion graphics.
- **Storytime/personal narrative:** center a speaker's arc with expressive reenactments in hand-drawn or vector 2D.
- **Adult/edgy:** use intentionally graphic caricature and mature themes only for suitable audiences in 2D, composited video, or 3D.

## Technical formats

- **GIF/APNG/WebP:** export short silent or audio-free loops from image sequences or browser capture at transparent or fixed dimensions.
- **Lottie/Bodymovin JSON:** package vector assets and a subset of keyframes for cross-platform JSON playback.
- **Animated SVG (SMIL/CSS):** animate SVG attributes or elements directly in a browser or vector-compatible renderer.
- **CSS keyframe animation:** animate DOM and SVG properties with named keyframes and declarative timing in HTML/CSS.
- **Canvas 2D:** draw and update pixels, sprites, particles, or lines on every frame with JavaScript.
- **WebGL/Three.js:** render interactive GPU scenes, cameras, particles, shaders, and 3D meshes in the browser.
- **GSAP timeline:** sequence precise DOM/SVG/Canvas transformations with an explicit timeline and easing system.
- **Framer Motion:** animate React components and state transitions using declarative variants and springs.
- **Remotion:** render React components as deterministic video frames with composition metadata.
- **Manim:** write Python scene classes for precise mathematical and educational motion.
- **Matplotlib/Plotly animation:** animate plots and scientific visualizations directly from Python or JavaScript data.
- **MoviePy programmatic video:** composite clips, titles, transitions, audio, and effects in Python.
- **Blender `bpy` procedural animation:** script models, rigs, materials, camera paths, and renders through Blender Python.
- **FFmpeg assembly pipeline:** encode, concatenate, resize, overlay, add audio, and package video or animated images.

## Fast routing

| Need | Recommended route |
|---|---|
| One browser page | HTML/CSS/SVG |
| Interactive 3D | Three.js or Blender render |
| Character acting | 2D rig or stop-motion |
| Documentary map | SVG/Blender timeline or motion graphics |
| Scientific concept | Manim or Plotly |
| Mobile app animation | Lottie or Framer Motion/CSS |
| Social short | Remotion, SVG/CSS, or Canvas |

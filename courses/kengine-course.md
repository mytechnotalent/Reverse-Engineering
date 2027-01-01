[⬅ Back to the main index](../README.md)

# kENGINE Course

## Lesson 828: kENGINE Course (Chapter 0x00: Hello, Window)
This lesson will teach how to get a window on screen, draw one line of text inside it, and understand the loop that every game in this book is built on.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x00-hello-window.md) to read the lesson and see the code.

## Lesson 829: kENGINE Course (Chapter 0x01: Shapes and Input)
This lesson will teach how to use raylib's 2D drawing primitives and read the keyboard and mouse, by moving a square around a window.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x01-shapes-and-input.md) to read the lesson and see the code.

## Lesson 830: kENGINE Course (Chapter 0x02: Time and Motion)
This lesson will teach how to understand why moving by "pixels per frame" is wrong, and fix it with `GetFrameTime()` so motion is measured in pixels per second.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x02-time-and-motion.md) to read the lesson and see the code.

## Lesson 831: kENGINE Course (Chapter 0x03: Data)
This lesson will teach how a computer stores *many* things instead of one - with structs, arrays, an index and a count - by turning a single square into a small army of them.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x03-data.md) to read the lesson and see the code.

## Lesson 832: kENGINE Course (Chapter 0x04: Modules and the Build)
This lesson will teach how to understand what actually happens when several `.c` and `.h` files become one executable, and what `static` means to the linker.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x04-modules-and-the-build.md) to read the lesson and see the code.

## Lesson 833: kENGINE Course (Chapter 0x05: Debugging with lldb)
This lesson will teach how to catch a crash, find out where it happened, inspect the program's memory and fix the bug, and then step through working code to watch it think.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x05-debugging-with-lldb.md) to read the lesson and see the code.

## Lesson 834: kENGINE Course (Chapter 0x06: Text and Fonts)
This lesson will teach what a string is in memory, how a font turns characters into pixels, and how to measure and draw text.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x06-text-and-fonts.md) to read the lesson and see the code.

## Lesson 835: kENGINE Course (Chapter 0x07: Textures and Images)
This lesson will teach how to understand the two kinds of picture in a game - an `Image` in CPU memory and a `Texture2D` on the GPU - by painting pixels by hand, uploading them, cropping them and sampling them.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x07-textures-and-images.md) to read the lesson and see the code.

## Lesson 836: kENGINE Course (Chapter 0x08: Sprite Animation)
This lesson will teach how to animate a 2D sprite from a sheet of frames, driven by time instead of frame rate, and learn the animation state that every actor in the game will carry.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x08-sprite-animation.md) to read the lesson and see the code.

## Lesson 837: kENGINE Course (Chapter 0x09: Audio Basics)
This lesson will teach how to understand what a sound is to a computer, generate one from math, play it through raylib's audio device, and tell the difference between a fully loaded sound and a streamed music track.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x09-audio-basics.md) to read the lesson and see the code.

## Lesson 838: kENGINE Course (Chapter 0x0A: Input Mapping)
This lesson will teach how to stop hardcoding keys. Turn raw keyboard input into named actions - `ACTION_UP`, `ACTION_LEFT` - stored in a table that can be rebound at run time, and keep the mapping logic pure enough to test without a window.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x0A-input-mapping.md) to read the lesson and see the code.

## Lesson 839: kENGINE Course (Chapter 0x0B: Fixed Timestep)
This lesson will teach how to separate simulation from rendering. Simulate in equal slices with an accumulator, render smoothly in between, and keep a slow frame from spiraling out of control.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x0B-fixed-timestep.md) to read the lesson and see the code.

## Lesson 840: kENGINE Course (Chapter 0x0C: Math: Vectors)
This lesson will teach the one piece of math every 2D game runs on - the vector - by moving a player, chasing it with seekers, and drawing a vision cone.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x0C-math-vectors.md) to read the lesson and see the code.

## Lesson 841: kENGINE Course (Chapter 0x0D: Math: Matrices)
This lesson will teach how a grid of numbers transforms points. Build translation, scaling and rotation as 3x3 matrices, multiply them to compose transforms, and see why the order matters.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x0D-math-matrices.md) to read the lesson and see the code.

## Lesson 842: kENGINE Course (Chapter 0x0E: Random and Noise)
This lesson will teach how computers produce random-looking numbers, why the same seed reproduces the same world, and how smooth noise turns those numbers into natural-looking terrain.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x0E-random-and-noise.md) to read the lesson and see the code.

## Lesson 843: kENGINE Course (Chapter 0x0F: Memory Arenas)
This lesson will teach the memory arena, the allocator game engines use instead of calling `malloc` every frame: one big block, a moving offset, and a reset that frees everything in constant time.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x0F-memory-arenas.md) to read the lesson and see the code.

## Lesson 844: kENGINE Course (Chapter 0x10: Dynamic Arrays)
This lesson will teach how to build a container that grows at run time. Track count and capacity, double when full, and learn why the average cost per push stays constant even though some pushes copy everything.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x10-dynamic-arrays.md) to read the lesson and see the code.

## Lesson 845: kENGINE Course (Chapter 0x11: Hash Maps)
This lesson will teach how to build a container that finds a value by key in O(1) average time. Hash a string into a slot index, handle collisions with linear probing, grow and rehash when the table fills, and count typed characters with it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x11-hash-maps.md) to read the lesson and see the code.

## Lesson 846: kENGINE Course (Chapter 0x12: Files and Strings)
This lesson will teach how to read real data from disk, parse it safely, and display it. You will learn what a file is, how C's standard I/O works, how strings are handled without overrunning buffers, and how to split text into lines in place.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x12-files-and-strings.md) to read the lesson and see the code.

## Lesson 847: kENGINE Course (Chapter 0x13: Logging and Asserts)
This lesson will teach how to build a small logging system with severities, filtering and a fixed-size ring buffer, and learn when to use `assert`, when it disappears, and when it is the wrong tool entirely.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x13-logging-and-asserts.md) to read the lesson and see the code.

## Lesson 848: kENGINE Course (Chapter 0x14: Config and Command Line)
This lesson will teach how to take settings from three places - built-in defaults, a config file and the command line - apply them in priority order, validate them, and use them to open a window with the chosen size, frame cap and speed.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x14-config-and-command-line.md) to read the lesson and see the code.

## Lesson 849: kENGINE Course (Chapter 0x15: Game States)
This lesson will teach how to structure a game as a stack of states - title, playing, paused, game over - where each state has its own update and draw behavior stored in a table of function pointers.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x15-game-states.md) to read the lesson and see the code.

## Lesson 850: kENGINE Course (Chapter 0x16: Scene Management)
This lesson will teach how to give the game more than one world. A scene owns the entities and resources of one screen or level, loads them on entry, frees them on exit, and switches only at a safe point in the frame.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x16-scene-management.md) to read the lesson and see the code.

## Lesson 851: kENGINE Course (Chapter 0x17: Save and Load)
This lesson will teach how to turn the game's state into bytes on disk and back again, with a format that can be validated, versioned and extended.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x17-save-and-load.md) to read the lesson and see the code.

## Lesson 852: kENGINE Course (Chapter 0x18: Profiling Basics)
This lesson will teach how to measure where the frame time goes instead of guessing. Time sections of the loop, keep a rolling window of samples, and read the average, the maximum and how often the frame budget was exceeded.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x18-profiling-basics.md) to read the lesson and see the code.

## Lesson 853: kENGINE Course (Chapter 0x19: Git and Asset Layout)
This lesson will teach how to put the project under version control and organize its assets so source and generated files never get mixed up.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x19-git-and-asset-layout.md) to read the lesson and see the code.

## Lesson 854: kENGINE Course (Chapter 0x1A: Aseprite Basics)
This lesson will teach Aseprite, the art tool that makes every visual in this game, and how to build the small C tool that reads its palette export.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x1A-aseprite-basics.md) to read the lesson and see the code.

## Lesson 855: kENGINE Course (Chapter 0x1B: Tiled Basics)
This lesson will teach Tiled, the level editor, and how to read its JSON export with a small JSON parser and a map loader of your own.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x1B-tiled-basics.md) to read the lesson and see the code.

## Lesson 856: kENGINE Course (Chapter 0x1C: LMMS Basics)
This lesson will teach LMMS, the audio tool, the WAV file it exports, and the C code that reads WAV bytes, plays them through raylib and draws the waveform.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x1C-lmms-basics.md) to read the lesson and see the code.

## Lesson 857: kENGINE Course (Chapter 0x1D: The 3D Camera)
This lesson will teach how to leave flatland. Represent an eye in 3D with a position, a yaw and a pitch, derive its forward and right directions, move it with `dt`, and hand it to raylib as a `Camera3D` to draw a real 3D scene.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x1D-3d-camera.md) to read the lesson and see the code.

## Lesson 858: kENGINE Course (Chapter 0x1E: First 3D Scene)
This lesson will teach how to build a real 3D room from a text map, walk through it with a first-person camera, and collide with the walls using axis-separated movement that slides along them.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x1E-first-3d-scene.md) to read the lesson and see the code.

## Lesson 859: kENGINE Course (Chapter 0x1F: First Billboard)
This lesson will teach how to put 2D sprites inside the room from `0x1E`, always facing the camera - the DOOM trick - and understand the quad math behind it, including how a sprite sheet picks a rotation frame.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x1F-first-billboard.md) to read the lesson and see the code.

## Lesson 860: kENGINE Course (Chapter 0x20: Engine Skeleton)
This lesson will teach how to start Part II by turning the scattered modules into one engine: a loop that owns the window and the frame, plus an ordered list of pluggable systems that the game registers into it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x20-engine-skeleton.md) to read the lesson and see the code.

## Lesson 861: kENGINE Course (Chapter 0x21: Asset Manager)
This lesson will teach how to load every asset once, share it by name, and unload it when the last user lets go. Reference counting, a generic cache driven by load/release callbacks, and a demo where actors share one texture.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x21-asset-manager.md) to read the lesson and see the code.

## Lesson 862: kENGINE Course (Chapter 0x22: Error Handling)
This lesson will teach how to make failure explicit. Return an error code from every fallible function, give each code a name and a human message, propagate the first failure, and never leave a caller guessing whether a result is valid.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x22-error-handling.md) to read the lesson and see the code.

## Lesson 863: kENGINE Course (Chapter 0x23: Palette)
This lesson will teach how to treat the shared color palette as a real engine resource. Load it from Aseprite's `.gpl` export, find the nearest color, swap entries, blend and tint it - and watch one tint recolor every piece of art at once.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x23-palette.md) to read the lesson and see the code.

## Lesson 864: kENGINE Course (Chapter 0x24: Math Extensions)
This lesson will teach how to grow the math toolkit the renderer will lean on - scalar interpolation and remapping, angle wrapping, safe vector normalization, reflection, and ray intersections with a plane and a sphere - all in a tested module.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x24-math-extensions.md) to read the lesson and see the code.

## Lesson 865: kENGINE Course (Chapter 0x25: Render Targets)
This lesson will teach how to draw into a texture instead of the screen, then draw that texture wherever and however you like.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x25-render-targets.md) to read the lesson and see the code.

## Lesson 866: kENGINE Course (Chapter 0x26: 2D Renderer)
This lesson will teach how to collect sprites for a frame, sort them by layer with a stable order, and draw them through a 2D camera that can pan and zoom.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x26-2d-renderer.md) to read the lesson and see the code.

## Lesson 867: kENGINE Course (Chapter 0x27: UI Widgets)
This lesson will teach how to build a button and a slider with immediate-mode UI - widgets as plain functions called every frame, with hot/active tracking, and the interaction logic kept pure enough to test with fake mouse input.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x27-ui-widgets.md) to read the lesson and see the code.

## Lesson 868: kENGINE Course (Chapter 0x28: Debug Draw)
This lesson will teach how to build a debug drawing layer - a queue of wireframe lines, boxes, spheres and labels that any system can push into and that draws in two passes, so 3D primitives go through the camera while labels stay in screen space.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x28-debug-draw.md) to read the lesson and see the code.

## Lesson 869: kENGINE Course (Chapter 0x29: Camera System)
This lesson will teach how to give the engine one camera abstraction with several behaviors - orbit around a target, follow behind it - plus smooth motion that looks the same at any frame rate.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x29-camera-system.md) to read the lesson and see the code.

## Lesson 870: kENGINE Course (Chapter 0x2A: Text Input)
This lesson will teach how to build an editable text buffer with a cursor - insert at the cursor, backspace and delete, home/end - and wire it to the keyboard in a live input field that keeps a history of submitted lines.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x2A-text-input.md) to read the lesson and see the code.

## Lesson 871: kENGINE Course (Chapter 0x2B: Event Queue)
This lesson will teach how to decouple the code that discovers something happened from the code that reacts. Producers push tagged events into a bounded ring; consumers pop and dispatch them through a handler table.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x2B-event-queue.md) to read the lesson and see the code.

## Lesson 872: kENGINE Course (Chapter 0x2C: Audio Mixer)
This lesson will teach how to sum several sound sources into one stereo stream with per-channel gain, constant-power pan, mute and a master fader - clamping to [-1, 1] and reporting the peak.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x2C-audio-mixer.md) to read the lesson and see the code.

## Lesson 873: kENGINE Course (Chapter 0x2D: Shaders)
This lesson will teach how to write a fragment shader that runs on the GPU for every pixel, feed it uniforms from the game, and apply it to a render target.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x2D-shaders.md) to read the lesson and see the code.

## Lesson 874: kENGINE Course (Chapter 0x2E: Font Packing)
This lesson will teach how to understand what happens between a font file and a glyph on screen, and build the two steps in the middle: a packer that fits many differently sized rectangles into one fixed atlas, and a glyph atlas that uses it to store 95 characters and draw text.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x2E-font-packing.md) to read the lesson and see the code.

## Lesson 875: kENGINE Course (Chapter 0x2F: Input Devices)
This lesson will teach how to turn keyboard, mouse and gamepad into one logical input state, with the tricky parts - deadzones, rescaling and button edges - in a tested module.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x2F-input-devices.md) to read the lesson and see the code.

## Lesson 876: kENGINE Course (Chapter 0x30: Text Renderer)
This lesson will teach how to lay out text before drawing it. Wrap a paragraph to a measured width, respecting spaces, newlines and over-long words, then draw each line with alignment.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x30-text-renderer.md) to read the lesson and see the code.

## Lesson 877: kENGINE Course (Chapter 0x31: Entity Component System)
This lesson will teach how to structure a game world as entities (ids), components (data) and systems (behavior). Spawn and destroy entities with reusable slots and generation-checked handles, attach components by bitmask, and run systems that iterate matching entities.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x31-entity-component-system.md) to read the lesson and see the code.

## Lesson 878: kENGINE Course (Chapter 0x32: Scene Graph)
This lesson will teach how to represent a hierarchy of objects where each node has a local transform and inherits its parent's.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x32-scene-graph.md) to read the lesson and see the code.

## Lesson 879: kENGINE Course (Chapter 0x33: Spatial Hash)
This lesson will teach how to find neighbors without comparing every pair. Insert points into a hashed grid of chained buckets, query only the cells that overlap a radius, and draw links between nearby dots.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x33-spatial-hash.md) to read the lesson and see the code.

## Lesson 880: kENGINE Course (Chapter 0x34: State Machine)
This lesson will teach how to model behavior as a finite state machine - states, events, transitions and guards - stored in a table instead of a `switch`, and drive an enemy AI that idles, chases, attacks and dies.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x34-state-machine.md) to read the lesson and see the code.

## Lesson 881: kENGINE Course (Chapter 0x35: Behavior Tree)
This lesson will teach how to build composable AI from a tree of nodes - sequences, selectors, inverters and leaves - where each tick returns success, failure or running, and a running child resumes where it left off.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x35-behavior-tree.md) to read the lesson and see the code.

## Lesson 882: kENGINE Course (Chapter 0x36: Pathfinding)
This lesson will teach how to flood a grid with distances from a start cell, then reconstruct the shortest path to any reachable goal by walking downhill from it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x36-pathfinding.md) to read the lesson and see the code.

## Lesson 883: kENGINE Course (Chapter 0x37: Particles)
This lesson will teach how to manage hundreds of short-lived effects in a fixed pool: spawn, age, apply gravity and drag, recycle dead slots, fade by remaining life.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x37-particles.md) to read the lesson and see the code.

## Lesson 884: kENGINE Course (Chapter 0x38: Animation System)
This lesson will teach how to turn `0x08`'s single animation into a system: a table of named clips, one player that selects and times them, loop/once modes, playback speed and a crossfade weight when switching.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x38-animation-system.md) to read the lesson and see the code.

## Lesson 885: kENGINE Course (Chapter 0x39: Hot Reload)
This lesson will teach how to change a file while the program runs and see the result immediately. A tested watcher detects modification-time changes; the game reloads its settings live.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x39-hot-reload.md) to read the lesson and see the code.

## Lesson 886: kENGINE Course (Chapter 0x3A: Unit Testing)
This lesson will teach how to build a tiny test framework - suites, named cases, counted checks - and use it to test a small module.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x3A-unit-testing.md) to read the lesson and see the code.

## Lesson 887: kENGINE Course (Chapter 0x3B: Small 2D Game)
This lesson will teach how to build a playable game on the engine you made: move, collect coins, dodge enemies that chase you, watch the difficulty ramp, die, restart.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x3B-small-2d-game.md) to read the lesson and see the code.

## Lesson 888: kENGINE Course (Chapter 0x3C: Engine Demo)
This lesson will teach how to prove the engine is reusable by building a second, different game on it: Pong. The engine, the systems list, the event queue, the state machine and the particles are the same files as in `0x3B`.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x3C-engine-demo.md) to read the lesson and see the code.

## Lesson 889: kENGINE Course (Chapter 0x3D: Performance Pass)
This lesson will teach how to measure before optimizing. Count all neighbour pairs two ways - the honest O(n²) double loop and the spatial hash from `0x33` - prove they agree with a differential test, and watch the cost diverge as the point count grows.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x3D-performance-pass.md) to read the lesson and see the code.

## Lesson 890: kENGINE Course (Chapter 0x3E: Packaging)
This lesson will teach how to turn a game executable into a double-clickable macOS `.app` bundle. Build a packaging tool that creates the bundle tree, writes a valid `Info.plist`, and copies the executable with the right permissions, and keep the plist generation and validation in a tested module.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x3E-packaging.md) to read the lesson and see the code.

## Lesson 891: kENGINE Course (Chapter 0x3F: Part II Review)
This lesson will teach how to close Part II with a capstone tour. The program switches between four panels - 2D primitives, matrix transforms, a particle fountain and text - each one a module from an earlier lesson working inside the same window and loop.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x3F-part-ii-review.md) to read the lesson and see the code.

## Lesson 892: kENGINE Course (Chapter 0x40: Mesh Basics)
This lesson will teach how to build our own 3D geometry on the CPU - vertices, indices, triangles, normals - upload it to the GPU and draw it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x40-mesh-basics.md) to read the lesson and see the code.

## Lesson 893: kENGINE Course (Chapter 0x41: 3D Quads)
This lesson will teach how to build a quad, the wall and floor primitive, from four corners and four texture coordinates, and assemble a textured room you can walk through.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x41-3d-quads.md) to read the lesson and see the code.

## Lesson 894: kENGINE Course (Chapter 0x42: UV Mapping)
This lesson will teach how to put textures on surfaces correctly. Compare per-face UVs with world-space planar projection, choose a projection by the dominant normal axis, remap tiling coordinates into an atlas cell, and reason about texel density.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x42-uv-mapping.md) to read the lesson and see the code.

## Lesson 895: kENGINE Course (Chapter 0x43: Texture Sampling)
This lesson will teach how to implement the sampler itself. Given an image and a UV, produce a color - nearest or bilinear - with repeat, clamp and mirror wrapping, and choose a mip level from the texel footprint.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x43-texture-sampling.md) to read the lesson and see the code.

## Lesson 896: kENGINE Course (Chapter 0x44: Sector Lighting)
This lesson will teach how to light a room the classic way - a base light level per sector, attenuated by distance, optionally quantized into colormap bands, and carried in vertex colors.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x44-sector-lighting.md) to read the lesson and see the code.

## Lesson 897: kENGINE Course (Chapter 0x45: Billboards and Sorting)
This lesson will teach how to draw many camera-facing sprites in a 3D scene and get the draw order right. Transparent billboards must paint far to near; the list computes distances, sorts stably, and culls what is behind the camera.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x45-billboards-and-sorting.md) to read the lesson and see the code.

## Lesson 898: kENGINE Course (Chapter 0x46: Frustum Culling)
This lesson will teach how to build the frustum, the visible region of a camera bounded by six planes, and reject any object fully outside it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x46-frustum-culling.md) to read the lesson and see the code.

## Lesson 899: kENGINE Course (Chapter 0x47: Fog)
This lesson will teach how to fade the world with distance. Implement linear and exponential fog factors, blend object colors toward the fog color, and watch a corridor of pillars dissolve into the background.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x47-fog.md) to read the lesson and see the code.

## Lesson 900: kENGINE Course (Chapter 0x48: 3D Collision)
This lesson will teach how to start block 10 with collision in three dimensions. Test box-vs-box overlap, sphere-vs-box contact (including corners), and ray-vs-box with the slab method, then drive a sphere through a field of boxes while a camera ray picks the nearest one.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x48-3d-collision.md) to read the lesson and see the code.

## Lesson 901: kENGINE Course (Chapter 0x49: Raycasts and Picking)
This lesson will teach how to turn a screen point into a world ray, hit-test it against spheres and the ground plane, and pick the nearest object.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x49-raycasts-and-picking.md) to read the lesson and see the code.

## Lesson 902: kENGINE Course (Chapter 0x4A: Materials)
This lesson will teach how to treat the state that travels with a draw - shader, texture, blend, culling, tint - as a material, sort draws by it, and measure how many state changes sorting saves.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x4A-materials.md) to read the lesson and see the code.

## Lesson 903: kENGINE Course (Chapter 0x4B: Blend Modes)
This lesson will teach the equation behind transparency, with alpha, additive and multiply blending on the CPU and then on the GPU.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x4B-blend-modes.md) to read the lesson and see the code.

## Lesson 904: kENGINE Course (Chapter 0x4C: Alpha Cutout)
This lesson will teach how to compare the three ways to handle transparency: blending, alpha cutout (discard) and ordered dithering.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x4C-alpha-cutout.md) to read the lesson and see the code.

## Lesson 905: kENGINE Course (Chapter 0x4D: Post-processing)
This lesson will teach how to treat the finished frame as an image and process it. Render the scene into a target, blur it with two separable passes, then present it through a grade shader with grayscale and vignette controls.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x4D-post-processing.md) to read the lesson and see the code.

## Lesson 906: kENGINE Course (Chapter 0x4E: Depth Buffer)
This lesson will teach how to understand the depth buffer - one depth per pixel that decides which fragment is visible - by drawing boxes in a deliberately bad order and toggling the depth test.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x4E-depth-buffer.md) to read the lesson and see the code.

## Lesson 907: kENGINE Course (Chapter 0x4F: Color Space)
This lesson will teach how to stop treating 8-bit color values as light. Convert between sRGB and linear light, interpolate in both, and see why mixing the raw bytes gives less light than it should.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x4F-color-space.md) to read the lesson and see the code.

## Lesson 908: kENGINE Course (Chapter 0x50: Rotation Frames)
This lesson will teach how to show a 2D actor from every angle. Compute the rotation frame from the eye's position, mirror the second half of the frames instead of storing them, and map frames to cells of a sprite sheet.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x50-rotation-frames.md) to read the lesson and see the code.

## Lesson 909: kENGINE Course (Chapter 0x51: Camera Collision)
This lesson will teach how to keep a third-person camera out of walls. A boom ("spring arm") extends behind the player, a ray from the player's head finds the nearest wall, and the arm shortens to stay in front of it - at once when pulling in, slowly when extending.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x51-camera-collision.md) to read the lesson and see the code.

## Lesson 910: kENGINE Course (Chapter 0x52: Render Scale)
This lesson will teach how to trade pixels for frame time. Render the scene into a target sized by a scale factor, present it stretched to the window, and let a controller adjust the scale from the measured frame time.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x52-render-scale.md) to read the lesson and see the code.

## Lesson 911: kENGINE Course (Chapter 0x53: Post FX Chain)
This lesson will teach how to run several post effects in sequence through two ping-pong targets, with a data-driven chain that decides which pass reads and writes where.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x53-post-fx-chain.md) to read the lesson and see the code.

## Lesson 912: kENGINE Course (Chapter 0x54: Vignette and Grain)
This lesson will teach how to add two cheap filmic touches on the CPU: a radial vignette and animated per-pixel grain from an integer hash.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x54-vignette-and-grain.md) to read the lesson and see the code.

## Lesson 913: kENGINE Course (Chapter 0x55: Debug 3D)
This lesson will teach how to see what the engine sees. Project 3D points into screen space with our own math, label objects with their names and distances, draw world axes, and add an x-ray wireframe mode that ignores depth.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x55-debug-3d.md) to read the lesson and see the code.

## Lesson 914: kENGINE Course (Chapter 0x56: Screen Shake)
This lesson will teach how to add impact feedback the good way. Events add *trauma*, the visible shake is trauma squared, and the offset comes from smooth noise rather than per-frame randomness - so it decays naturally instead of strobing.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x56-screen-shake.md) to read the lesson and see the code.

## Lesson 915: kENGINE Course (Chapter 0x57: Camera Transitions)
This lesson will teach how to blend smoothly between camera shots. Store shots as position, target and field of view, ease from one to the next over a duration, and sample an interpolated camera every frame.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x57-camera-transitions.md) to read the lesson and see the code.

## Lesson 916: kENGINE Course (Chapter 0x58: Raycasting Renderer)
This lesson will teach how to render a first-person view of a 2D grid the classic way - one ray per screen column, DDA traversal to the wall, perpendicular distance to size the column, and a shaded wall strip.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x58-raycasting-renderer.md) to read the lesson and see the code.

## Lesson 917: kENGINE Course (Chapter 0x59: Sprites in 3D)
This lesson will teach how to put billboard sprites into the raycaster's world. Keep a wall distance per screen column, project each sprite into the view, sort far to near, and clip each sprite column against the wall behind it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x59-sprites-in-3d.md) to read the lesson and see the code.

## Lesson 918: kENGINE Course (Chapter 0x5A: Door and Lift Animation)
This lesson will teach how to animate a moving height with a real state machine. A door or lift travels between two stops, waits when open, reverses on a new trigger, and answers gameplay questions - how far open, is it blocking.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x5A-door-and-lift-animation.md) to read the lesson and see the code.

## Lesson 919: kENGINE Course (Chapter 0x5B: Sector Elevation)
This lesson will teach the DOOM world model: cells belong to sectors, and each sector has a floor and ceiling height.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x5B-sector-elevation.md) to read the lesson and see the code.

## Lesson 920: kENGINE Course (Chapter 0x5C: Portal Rendering)
This lesson will teach how to model the openings that connect sectors and draw a room only where its doorways let you see it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x5C-portal-rendering.md) to read the lesson and see the code.

## Lesson 921: kENGINE Course (Chapter 0x5D: Sprite Lighting)
This lesson will teach how to shade a billboard by the light where it stands. Store light levels on a grid, sample them bilinearly at a continuous position, and tint the sprite color by the result.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x5D-sprite-lighting.md) to read the lesson and see the code.

## Lesson 922: kENGINE Course (Chapter 0x5E: Sky and Clouds)
This lesson will teach how to draw a sky with depth. All layers turn together with the view, but when you walk, near hills slide past far mountains.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x5E-sky-and-clouds.md) to read the lesson and see the code.

## Lesson 923: kENGINE Course (Chapter 0x5F: 3D Milestone)
This lesson will teach how to put the 3D lessons together. One small level uses the sectors of `0x5B`, the light of `0x44`, the collision boxes of `0x48`, the picking ray of `0x49` and the sorted sprites of `0x45`.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x5F-3d-milestone.md) to read the lesson and see the code.

## Lesson 924: kENGINE Course (Chapter 0x60: Tiled Pipeline)
This lesson will teach how to turn Tiled's tile data into pixels. Slice a tileset image into tiles, decode the GID flip flags, and draw a tile grid with per-tile flips and mirroring.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x60-tiled-pipeline.md) to read the lesson and see the code.

## Lesson 925: kENGINE Course (Chapter 0x61: Map Loader)
This lesson will teach how to load the full Tiled schema into engine data: the sector grid, sector definitions from an object layer's custom properties, the wall, floor and ceiling tiles, named things including the player spawn, and the linedefs - then check it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x61-map-loader.md) to read the lesson and see the code.

## Lesson 926: kENGINE Course (Chapter 0x62: Geometry from Map)
This lesson will teach how to connect the loaded Tiled map to the sector mesh builder. Adapt the map into the sector view the span functions expect, generate flats and walls for every cell, and walk the result.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x62-geometry-from-map.md) to read the lesson and see the code.

## Lesson 927: kENGINE Course (Chapter 0x63: Map Validation)
This lesson will teach how to check a map before the engine trusts it. A validator runs a set of rules over a loaded map - size, defined sectors, sane heights, a usable spawn, things in bounds, reachable space - and records every problem it finds with its kind and location.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x63-map-validation.md) to read the lesson and see the code.

## Lesson 928: kENGINE Course (Chapter 0x64: Entity Spawning)
This lesson will teach how to turn map objects into live entities. Classify a thing's type by prefix, give each kind a component mask, spawn it into the ECS at its cell, and fill its data.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x64-entity-spawning.md) to read the lesson and see the code.

## Lesson 929: kENGINE Course (Chapter 0x65: Tiled Objects as Entities)
This lesson will teach how to turn Tiled custom properties into component data. Parse each object's `type`, cell, `hp` and `speed` (with defaults), spawn ECS entities carrying them, and let the velocity component move them.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x65-tiled-objects-as-entities.md) to read the lesson and see the code.

## Lesson 930: kENGINE Course (Chapter 0x66: Asset Packing)
This lesson will teach how to bundle several assets into one blob with a name directory, then fetch them by name and use them as their real types.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x66-asset-packing.md) to read the lesson and see the code.

## Lesson 931: kENGINE Course (Chapter 0x67: Map Tests)
This lesson will teach how to build a data-driven test harness for the map pipeline that loads each test map, compares the outcome with the expected one, and counts pass and fail.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x67-map-tests.md) to read the lesson and see the code.

## Lesson 932: kENGINE Course (Chapter 0x68: Sector Floors and Ceilings)
This lesson will teach how to make sector heights physical. A body falls under gravity, lands on the floor, stops under the ceiling, and jumps when grounded.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x68-sector-floors-and-ceilings.md) to read the lesson and see the code.

## Lesson 933: kENGINE Course (Chapter 0x69: Sector UVs)
This lesson will teach how to texture sector surfaces without visible breaks. Compute wall UVs with U along the wall edge and V from the **absolute world height**, so a texture continues across floor and ceiling steps, and project flats from world xz.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x69-sector-uvs.md) to read the lesson and see the code.

## Lesson 934: kENGINE Course (Chapter 0x6A: Doors as Sectors)
This lesson will teach how to make doors real. A door is a sector column whose ceiling moves; the manager drives its mover, reports when anything moved (so geometry can be rebuilt), and answers whether a body fits through.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x6A-doors-as-sectors.md) to read the lesson and see the code.

## Lesson 935: kENGINE Course (Chapter 0x6B: Lifts and Stairs)
This lesson will teach how to move floors. A lift is a moving floor that **carries** whatever stands on it by reporting its height delta each frame; stairs are a sequence of floor heights.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x6B-lifts-and-stairs.md) to read the lesson and see the code.

## Lesson 936: kENGINE Course (Chapter 0x6C: Stairs and Steps)
This lesson will teach how to turn height differences into a climbable sequence. Build a run of steps from a count, a first height and a rise, index a height to its step, test climbability against a maximum rise, and block unclimbable upward moves.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x6C-stairs-and-steps.md) to read the lesson and see the code.

## Lesson 937: kENGINE Course (Chapter 0x6D: Sector Triggers)
This lesson will teach how to wire events to sector effects. A trigger table maps an event kind and a tag to action ids, honoring one-shot flags and a bounded action list.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x6D-sector-triggers.md) to read the lesson and see the code.

## Lesson 938: kENGINE Course (Chapter 0x6E: Trigger Chaining)
This lesson will teach how one event starts a sequence of effects, with a chain of actions and delays that advances by elapsed time.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x6E-trigger-chaining.md) to read the lesson and see the code.

## Lesson 939: kENGINE Course (Chapter 0x6F: Secret Areas)
This lesson will teach how to track hidden areas. Mark ids as secret, count each one the first time it is entered, and report a completion fraction.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x6F-secret-areas.md) to read the lesson and see the code.

## Lesson 940: kENGINE Course (Chapter 0x70: Palette Shader)
This lesson will teach indexed color on the GPU: store an image as indices, build a 256-entry shaded palette, and let a fragment shader look up the color of each index.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x70-palette-shader.md) to read the lesson and see the code.

## Lesson 941: kENGINE Course (Chapter 0x71: Dither Patterns)
This lesson will teach how to approximate colors a palette lacks by mixing the ones it has, with nearest-color quantization, ordered (Bayer) dithering and Floyd-Steinberg error diffusion.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x71-dither-patterns.md) to read the lesson and see the code.

## Lesson 942: kENGINE Course (Chapter 0x72: Pixel Perfect)
This lesson will teach how to keep pixel art crisp at any window size. Render the game at its art resolution, upscale by a whole number with nearest filtering, center the result, and snap positions to the art-pixel grid.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x72-pixel-perfect.md) to read the lesson and see the code.

## Lesson 943: kENGINE Course (Chapter 0x73: Sprite Sheets)
This lesson will teach how to give a sprite sheet its metadata. Describe the atlas (cell size, columns, count), add named tags with a frame range, rate and loop mode, and compute the frame showing at any time.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x73-sprite-sheets.md) to read the lesson and see the code.

## Lesson 944: kENGINE Course (Chapter 0x74: Palette Swap Sprites)
This lesson will teach how to recolor one piece of art into many variants. A remap table maps source indices to destination indices; applying it between the pixel and the palette gives every variant from the same image.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x74-palette-swap-sprites.md) to read the lesson and see the code.

## Lesson 945: kENGINE Course (Chapter 0x75: Aseprite Export)
This lesson will teach how to parse Aseprite's JSON export - frame rectangles, durations and tags - and animate a texture from it with accurate frame timing.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x75-aseprite-export.md) to read the lesson and see the code.

## Lesson 946: kENGINE Course (Chapter 0x76: Palette Cycling)
This lesson will teach how to animate art without touching its pixels. Rotate a range of palette entries over time and every pixel using that range appears to flow - an effect many 1990s games used for lava, water and waterfalls.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x76-palette-cycling.md) to read the lesson and see the code.

## Lesson 947: kENGINE Course (Chapter 0x77: Palette Limits)
This lesson will teach how to live with a small palette and know what it costs: match an image to a palette, measure the error, and snap every pixel to its nearest entry.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x77-palette-limits.md) to read the lesson and see the code.

## Lesson 948: kENGINE Course (Chapter 0x78: Camera Follow)
This lesson will teach how a camera tracks a target without nailing itself to it, with a dead zone, look-ahead, smoothing and clamping.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x78-camera-follow.md) to read the lesson and see the code.

## Lesson 949: kENGINE Course (Chapter 0x79: Input Buffer)
This lesson will teach how to stop losing presses. Buffer recent inputs with short lifetimes and consume them when the action becomes possible - the jump buffer and coyote time that make platforming feel responsive.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x79-input-buffer.md) to read the lesson and see the code.

## Lesson 950: kENGINE Course (Chapter 0x7A: Gamepad Mapping)
This lesson will teach how to merge many devices into one action set. A binding table says where each action's value comes from - a digital key source, a stick axis or a trigger - and duplicates merge by the larger magnitude.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x7A-gamepad-mapping.md) to read the lesson and see the code.

## Lesson 951: kENGINE Course (Chapter 0x7B: Combo Inputs)
This lesson will teach how to recognize sequences of presses within a time window. Recent actions live in a small history that is forgotten after a pause; a combo matches when its steps are the **newest suffix** of that history.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x7B-combo-inputs.md) to read the lesson and see the code.

## Lesson 952: kENGINE Course (Chapter 0x7C: Particle Emitters)
This lesson will teach how to shape the way particles leave a source, with a spawn point in a volume and an initial velocity from a seeded generator.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x7C-particle-emitters.md) to read the lesson and see the code.

## Lesson 953: kENGINE Course (Chapter 0x7D: Particle Shapes)
This lesson will teach how one particle can have several looks: a dot, a motion streak or an expanding ring.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x7D-particle-shapes.md) to read the lesson and see the code.

## Lesson 954: kENGINE Course (Chapter 0x7E: Particle Trails)
This lesson will teach how to leave a ribbon behind a moving point. Keep the recent positions in a bounded ring, filter out points too close together, and turn consecutive points into fading segments - oldest dimmest, newest brightest.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x7E-particle-trails.md) to read the lesson and see the code.

## Lesson 955: kENGINE Course (Chapter 0x7F: Particle Pool Revisit)
This lesson will teach how to put the block together. A pool of particles, an emitter feeding it at a **rate** with a fractional accumulator, a shape switch for drawing and a ribbon behind the moving source - the ideas of `0x37`, `0x7C`, `0x7D` and `0x7E` in one system.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x7F-particle-pool-revisit.md) to read the lesson and see the code.

## Lesson 956: kENGINE Course (Chapter 0x80: Player Controller)
This lesson will teach how to turn intent into motion. A command (move, look, jump) is applied to the player's physical state against a height map: slide along walls, step up small ledges, jump and land.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x80-player-controller.md) to read the lesson and see the code.

## Lesson 957: kENGINE Course (Chapter 0x81: Weapon Base)
This lesson will teach how to give a weapon its own rules. A weapon is a small state machine: it is ready, it is cooling down between shots, or it is reloading.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x81-weapon-base.md) to read the lesson and see the code.

## Lesson 958: kENGINE Course (Chapter 0x82: Pistol)
This lesson will teach how to turn the weapon base into a pistol you can feel. Two new rules on top of `0x81`: **semi-automatic** fire (one shot per press, no matter how long the trigger is held) and **spread** (each shot deviates from the aim by a small random angle).

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x82-pistol.md) to read the lesson and see the code.

## Lesson 959: kENGINE Course (Chapter 0x83: Shotgun)
This lesson will teach how to generalize the pistol into a shotgun: one press fires **eight pellets**, each with its own random deviation inside a wide cone.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x83-shotgun.md) to read the lesson and see the code.

## Lesson 960: kENGINE Course (Chapter 0x84: Weapon View Bob)
This lesson will teach how to make the gun feel carried. A walk cycle driven by **distance**, not time, sways the weapon in a figure-eight: side to side once per stride, up and down twice (once per footstep).

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x84-weapon-view-bob.md) to read the lesson and see the code.

## Lesson 961: kENGINE Course (Chapter 0x85: Weapon Sway)
This lesson will teach the second half of weapon feel: sway, which makes the gun lag behind your look and ease back to the center when you stop.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x85-weapon-sway.md) to read the lesson and see the code.

## Lesson 962: kENGINE Course (Chapter 0x86: Reload Animation)
This lesson will teach how to make the reload visible, driven by the weapon's own timer. The done fraction of the reload maps to a pose: the gun lowers, swaps its magazine, and rises back - and the ammo counter refills at the exact moment the animation ends, because both read the same clock.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x86-reload-animation.md) to read the lesson and see the code.

## Lesson 963: kENGINE Course (Chapter 0x87: Weapon Switching)
This lesson will teach how to hold more than one gun. An arsenal is an array of weapons plus an active index: number keys select a slot, `Q` cycles through what you own, and every weapon keeps its own ammo and timers while holstered.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x87-weapon-switching.md) to read the lesson and see the code.

## Lesson 964: kENGINE Course (Chapter 0x88: Hitscan)
This lesson will teach how to make shots mean something. A hitscan ray is tested against a list of axis-aligned boxes and keeps the nearest hit: distance, identity and position.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x88-hitscan.md) to read the lesson and see the code.

## Lesson 965: kENGINE Course (Chapter 0x89: Projectiles)
This lesson will teach how to let the shot move. A projectile integrates velocity and gravity every frame, then sweeps the path it travelled in short substeps against the box world from `0x88`, stopping at the first surface.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x89-projectiles.md) to read the lesson and see the code.

## Lesson 966: kENGINE Course (Chapter 0x8A: Damage and Armor)
This lesson will teach how to give a hit a value. Damage arrives as one number and splits between armor and health: the armor takes a configured fraction (wearing down as it does), the rest comes out of health, and nothing goes below zero.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x8A-damage-and-armor.md) to read the lesson and see the code.

## Lesson 967: kENGINE Course (Chapter 0x8B: Pickups)
This lesson will teach how to build pickups, items with a position, a kind, an amount and a radius that give the player health, armor and ammo.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x8B-pickups.md) to read the lesson and see the code.

## Lesson 968: kENGINE Course (Chapter 0x8C: Keys and Locked Doors)
This lesson will teach how to build keys and locked doors. A key is one bit in a bitmask, and a locked door only opens when its key is carried.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x8C-keys-and-locked-doors.md) to read the lesson and see the code.

## Lesson 969: kENGINE Course (Chapter 0x8D: Enemy State Machine)
This lesson will teach how to build the first enemy, a state machine with four states - idle, chase, attack, dead - driven by sight and attack range.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x8D-enemy-state-machine.md) to read the lesson and see the code.

## Lesson 970: kENGINE Course (Chapter 0x8E: Enemy Pathfinding)
This lesson will teach how to make the enemy walk around walls. The breadth-first search from `0x36` fills a grid with distances from the player, and a new small module, `chase`, turns them into steps: look at the four neighbors and enter the one that is one step closer.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x8E-enemy-pathfinding.md) to read the lesson and see the code.

## Lesson 971: kENGINE Course (Chapter 0x8F: Combat and Items Milestone)
This lesson will teach how to close the block with a small level you can win. Take the shells and the red key, open the door, and fight three enemies that wake up, walk around walls and bite.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x8F-combat-and-items-milestone.md) to read the lesson and see the code.

## Lesson 972: kENGINE Course (Chapter 0x90: Enemy AI States)
This lesson will teach how to build richer enemies with five states - patrol, alert, chase, search, attack - driven by sight and hearing, with timers and a patrol route.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x90-enemy-ai-states.md) to read the lesson and see the code.

## Lesson 973: kENGINE Course (Chapter 0x91: Three Enemy Types)
This lesson will teach how one state machine gives three behaviors: grunt, imp and demon share the same update but carry different stats.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x91-three-enemy-types.md) to read the lesson and see the code.

## Lesson 974: kENGINE Course (Chapter 0x92: Boss Fight)
This lesson will teach how to build a boss fight with three phases that change as the health of the boss drops.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x92-boss-fight.md) to read the lesson and see the code.

## Lesson 975: kENGINE Course (Chapter 0x93: HUD and Status Bar)
This lesson will teach how to build a status bar for health, armor and ammo, a crosshair, and a tint that darkens the screen at low health.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x93-hud-and-status-bar.md) to read the lesson and see the code.

## Lesson 976: kENGINE Course (Chapter 0x94: Menus and Screens)
This lesson will teach how to build the flow of a game with a stack of screens: pushing pauses, popping resumes, and replacing swaps.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x94-menus-and-screens.md) to read the lesson and see the code.

## Lesson 977: kENGINE Course (Chapter 0x95: Death and Restart)
This lesson will teach how to build death and restart with a life counter, a game-over flag and a reset.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x95-death-and-restart.md) to read the lesson and see the code.

## Lesson 978: kENGINE Course (Chapter 0x96: Difficulty Settings)
This lesson will teach how one table of multipliers gives a game three difficulties: easy, normal and hard.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x96-difficulty-settings.md) to read the lesson and see the code.

## Lesson 979: kENGINE Course (Chapter 0x97: Gameplay Milestone)
This lesson will teach how to connect the modules of the last thirteen lessons - health, enemies, boss, HUD, screens, lives and difficulty - into one playable game.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x97-gameplay-milestone.md) to read the lesson and see the code.

## Lesson 980: kENGINE Course (Chapter 0x98: Victory Screen)
This lesson will teach how to give a run a proper ending: keep the outcome, the score and the lives, show them, and offer another round.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x98-victory-screen.md) to read the lesson and see the code.

## Lesson 981: kENGINE Course (Chapter 0x99: Pause Menu)
This lesson will teach how to stop time. `P` freezes the run, a menu appears over it, and everything continues exactly where it was.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x99-pause-menu.md) to read the lesson and see the code.

## Lesson 982: kENGINE Course (Chapter 0x9A: Options Menu)
This lesson will teach how to let the player change the game. One struct holds volume, mouse sensitivity, difficulty and fullscreen; setters keep every value in its range; and each setting really does something you can hear or see.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x9A-options-menu.md) to read the lesson and see the code.

## Lesson 983: kENGINE Course (Chapter 0x9B: High Score)
This lesson will teach how to remember the best runs. A table holds up to five names and scores, always sorted from best to worst; a new score goes straight to its place, and a score that is too low is refused.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x9B-high-score.md) to read the lesson and see the code.

## Lesson 984: kENGINE Course (Chapter 0x9C: Save Game)
This lesson will teach how to write a run to disk so that it survives closing the program. The file uses the KENG format from `0x17`: a header, a tagged chunk and a checksum.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x9C-save-game.md) to read the lesson and see the code.

## Lesson 985: kENGINE Course (Chapter 0x9D: Load Game)
This lesson will teach how to load a run and tell the player the truth about it. A missing file is normal, a damaged file is bad news, and a complete file may still hold impossible values.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x9D-load-game.md) to read the lesson and see the code.

## Lesson 986: kENGINE Course (Chapter 0x9E: Full Game Loop)
This lesson will teach how to build one shell around the whole game: title, play, pause, options, high scores and the end of a run.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x9E-full-game-loop.md) to read the lesson and see the code.

## Lesson 987: kENGINE Course (Chapter 0x9F: Gameplay Milestone)
This lesson will teach how to finish Part 5 with a game you can start, win, lose, save, close and continue.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0x9F-gameplay-milestone.md) to read the lesson and see the code.

## Lesson 988: kENGINE Course (Chapter 0xA0: Palette)
This lesson will teach how to make one palette of 64 colors for the whole game, search it for the nearest color, and save it as a file that Aseprite opens.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xA0-palette.md) to read the lesson and see the code.

## Lesson 989: kENGINE Course (Chapter 0xA1: Tiles)
This lesson will teach how to cut a picture into tiles. One PNG from Aseprite holds eight tiles of 128 x 128 pixels; the number of a tile gives its place in the picture, and two bits in that number flip it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xA1-tiles.md) to read the lesson and see the code.

## Lesson 990: kENGINE Course (Chapter 0xA2: Enemy Sheet)
This lesson will teach how to animate an enemy from one sheet of eight drawings, with tags for standing and walking.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xA2-enemy-sheet.md) to read the lesson and see the code.

## Lesson 991: kENGINE Course (Chapter 0xA3: Weapons)
This lesson will teach how to draw and animate the weapon at the bottom of the screen, a shotgun with four frames: rest, flash, kick and settle.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xA3-weapons.md) to read the lesson and see the code.

## Lesson 992: kENGINE Course (Chapter 0xA4: HUD)
This lesson will teach how to build the HUD with real pictures from Aseprite, and a layout that fits any window size without overlaps.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xA4-hud.md) to read the lesson and see the code.

## Lesson 993: kENGINE Course (Chapter 0xA5: Icon)
This lesson will teach how to load an application icon from Aseprite into a small pixel grid and give it to the window, and where you will see it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xA5-icon.md) to read the lesson and see the code.

## Lesson 994: kENGINE Course (Chapter 0xA6: Cursor)
This lesson will teach how to make your own mouse pointer from an Aseprite picture, with a hotspot, the one pixel that points.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xA6-cursor.md) to read the lesson and see the code.

## Lesson 995: kENGINE Course (Chapter 0xA7: Aseprite Pipeline Milestone)
This lesson will teach the complete art pipeline: one palette, six pictures, and a program that checks every file.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xA7-aseprite-pipeline-milestone.md) to read the lesson and see the code.

## Lesson 996: kENGINE Course (Chapter 0xA8: Animation Tags)
This lesson will teach how to play a tag. An animation player turns a named range of frames and a clock into "which frame do I draw now", and it knows when a one-time animation is over.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xA8-animation-tags.md) to read the lesson and see the code.

## Lesson 997: kENGINE Course (Chapter 0xA9: Sheet Packing)
This lesson will teach how to pack rectangles into an atlas. A shelf packer puts each rectangle next to the last one, starts a new row when the current one is full, and refuses what cannot fit.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xA9-sheet-packing.md) to read the lesson and see the code.

## Lesson 998: kENGINE Course (Chapter 0xAA: Tiled Schema)
This lesson will teach how to write down what a valid Tiled map looks like, and check real map files against those rules before the game uses them.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xAA-tiled-schema.md) to read the lesson and see the code.

## Lesson 999: kENGINE Course (Chapter 0xAB: Map Metadata)
This lesson will teach how to read the title, author, version and par time of a map out of its file, with safe defaults for whatever is missing.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xAB-map-metadata.md) to read the lesson and see the code.

## Lesson 1000: kENGINE Course (Chapter 0xAC: Sound Export)
This lesson will teach how to list the sounds the game expects in a manifest, and check that each file exists and really is an OGG file.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xAC-sound-export.md) to read the lesson and see the code.

## Lesson 1001: kENGINE Course (Chapter 0xAD: Sound Loading)
This lesson will teach how to decode the sound files into memory and remember for every slot whether it worked.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xAD-sound-loading.md) to read the lesson and see the code.

## Lesson 1002: kENGINE Course (Chapter 0xAE: Sound Playback)
This lesson will teach how to play sounds by name. A request is accepted only if the slot exists and its file was loaded, and accepted requests are really heard.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xAE-sound-playback.md) to read the lesson and see the code.

## Lesson 1003: kENGINE Course (Chapter 0xAF: Sound and Metadata Milestone)
This lesson will teach how to finish block 22 with one state that reads the label of a map, loads its sounds and plays them by name.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xAF-sound-metadata-milestone.md) to read the lesson and see the code.

## Lesson 1004: kENGINE Course (Chapter 0xB0: Content Table)
This lesson will teach how to describe game content as rows in a table. Adding an enemy then means adding a row, not writing new code.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xB0-content-table.md) to read the lesson and see the code.

## Lesson 1005: kENGINE Course (Chapter 0xB1: Content Validation)
This lesson will teach how to check a whole content table before the game uses it, and report the first problem with its row number and a clear message.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xB1-content-validation.md) to read the lesson and see the code.

## Lesson 1006: kENGINE Course (Chapter 0xB2: Content Loading)
This lesson will teach how to read content from a text file, so a value can change without compiling the game, and say exactly which line is wrong when one is.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xB2-content-loading.md) to read the lesson and see the code.

## Lesson 1007: kENGINE Course (Chapter 0xB3: Hot Reload)
This lesson will teach how to reload content while the game runs. When the file changes, the new version is read, checked, and used only if all of it is good.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xB3-hot-reload.md) to read the lesson and see the code.

## Lesson 1008: kENGINE Course (Chapter 0xB4: Content Packaging)
This lesson will teach how to put several files into one package: a list of names, and all their bytes one after another.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xB4-content-packaging.md) to read the lesson and see the code.

## Lesson 1009: kENGINE Course (Chapter 0xB5: Pack Reader)
This lesson will teach how to turn a package into bytes, save it as a file, and read it back without trusting a single number in it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xB5-pack-reader.md) to read the lesson and see the code.

## Lesson 1010: kENGINE Course (Chapter 0xB6: Content Bundle)
This lesson will teach how to bundle different files, texts and a sound, into one package with one call per file, and read a text back out.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xB6-content-bundle.md) to read the lesson and see the code.

## Lesson 1011: kENGINE Course (Chapter 0xB7: Content Milestone)
This lesson will teach how to finish block 23: one owner that packs the content, reads it back, checks it, puts it into use and follows every change of the file.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xB7-content-milestone.md) to read the lesson and see the code.

## Lesson 1012: kENGINE Course (Chapter 0xB8: Add a Weapon)
This lesson will teach how to add a weapon by writing one line in a text file, and fire it at a target.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xB8-add-a-weapon.md) to read the lesson and see the code.

## Lesson 1013: kENGINE Course (Chapter 0xB9: Add an Enemy)
This lesson will teach how to add an enemy by writing one line in a text file, and put it on the field with the hit points from that line.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xB9-add-an-enemy.md) to read the lesson and see the code.

## Lesson 1014: kENGINE Course (Chapter 0xBA: Add a Level)
This lesson will teach how to add a new kind of content, the level, and check that each level row has a map file that keeps its promise.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xBA-add-a-level.md) to read the lesson and see the code.

## Lesson 1015: kENGINE Course (Chapter 0xBB: Document the Pipeline)
This lesson will teach how to let the pipeline describe itself: run load, validate, convert and bundle, and report for each step whether it was really done.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xBB-document-the-pipeline.md) to read the lesson and see the code.

## Lesson 1016: kENGINE Course (Chapter 0xBC: Content Tooling Review)
This lesson will teach how to review a content file with a checklist, and give one clear verdict: may it ship or not?

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xBC-content-tooling-review.md) to read the lesson and see the code.

## Lesson 1017: kENGINE Course (Chapter 0xBD: Campaign Content)
This lesson will teach how to build the campaign, the levels in the order of play, from the level rows of the content file.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xBD-campaign-content.md) to read the lesson and see the code.

## Lesson 1018: kENGINE Course (Chapter 0xBE: Level List)
This lesson will teach how to move a selection up and down through the campaign, with the last level leading back to the first.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xBE-level-list.md) to read the lesson and see the code.

## Lesson 1019: kENGINE Course (Chapter 0xBF: Content Milestone Complete)
This lesson will teach how to finish block 24: from one content file, review the content, build the campaign, find the map of every level, and say with good reason "this can be played".

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xBF-content-milestone-complete.md) to read the lesson and see the code.

## Lesson 1020: kENGINE Course (Chapter 0xC0: Campaign Design)
This lesson will teach how to plan a whole campaign before you build it. Six levels are written down as text plans, a script turns the plans into Tiled maps, and a small program shows every map from above with its doors, keys, enemies and exit.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xC0-campaign-design.md) to read the lesson and see the code.

## Lesson 1021: kENGINE Course (Chapter 0xC1: Level One)
This lesson will teach how to step into the first map. You see the Gatehouse through the eyes of the player, walk through its rooms, open doors, climb two steps, find a secret and leave through the exit.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xC1-level-one.md) to read the lesson and see the code.

## Lesson 1022: kENGINE Course (Chapter 0xC2: Level Two)
This lesson will teach how to fill the levels with things. Items lie on the floor and give health, armor, rounds, weapons and keys.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xC2-level-two.md) to read the lesson and see the code.

## Lesson 1023: kENGINE Course (Chapter 0xC3: Level Three)
This lesson will teach how to give the player four weapons. Bullets hit at once, pellets spread, rockets fly and explode.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xC3-level-three.md) to read the lesson and see the code.

## Lesson 1024: kENGINE Course (Chapter 0xC4: Level Four)
This lesson will teach how to bring the enemies to life. They see you, hear your shots, find their way around shelves and attack with a warning you can react to.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xC4-level-four.md) to read the lesson and see the code.

## Lesson 1025: kENGINE Course (Chapter 0xC5: Level Five)
This lesson will teach how to add sounds, and a bot that plays like you: it sees the level, sends commands, collects, fights and leaves.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xC5-level-five.md) to read the lesson and see the code.

## Lesson 1026: kENGINE Course (Chapter 0xC6: Level Six)
This lesson will teach how to meet the last guard. The sixth level is one big room with one big enemy. He has 900 health, throws three fireballs at once when he is angry, and the exit stays locked while he lives.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xC6-level-six.md) to read the lesson and see the code.

## Lesson 1027: kENGINE Course (Chapter 0xC7: Campaign Flow)
This lesson will teach how to turn six levels into one game. You start in the Gatehouse with a pistol, carry your weapons and your wounds from level to level, try a level again when you die, and see your totals at the end.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xC7-campaign-flow.md) to read the lesson and see the code.

## Lesson 1028: kENGINE Course (Chapter 0xC8: Intro Screen)
This lesson will teach how to start the game with a story whose letters appear one after the other, like on an old typewriter.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xC8-intro-screen.md) to read the lesson and see the code.

## Lesson 1029: kENGINE Course (Chapter 0xC9: Title Menu)
This lesson will teach how to build the title menu, and how `Escape` stops a running level and shows the same menu over it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xC9-title-menu.md) to read the lesson and see the code.

## Lesson 1030: kENGINE Course (Chapter 0xCA: Options Screen)
This lesson will teach how to change volume, mouse speed, view angle and fullscreen in the game, and remember them the next time it starts.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xCA-options-screen.md) to read the lesson and see the code.

## Lesson 1031: kENGINE Course (Chapter 0xCB: Key Binds)
This lesson will teach how to let the player choose the keys. A key that is already taken is swapped, so no action is ever left without a key.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xCB-key-binds.md) to read the lesson and see the code.

## Lesson 1032: kENGINE Course (Chapter 0xCC: Save Slots)
This lesson will teach how to save at any moment of a level into one of three slots and go on from exactly there later.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xCC-save-slots.md) to read the lesson and see the code.

## Lesson 1033: kENGINE Course (Chapter 0xCD: End Screen)
This lesson will teach how to show kills, items, secrets, time and score after each level, and the whole run with a rank after the last one.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xCD-end-screen.md) to read the lesson and see the code.

## Lesson 1034: kENGINE Course (Chapter 0xCE: Shell Flow)
This lesson will teach how to build all menus from one table of data and walk through them with one short function.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xCE-shell-flow.md) to read the lesson and see the code.

## Lesson 1035: kENGINE Course (Chapter 0xCF: Shell Milestone)
This lesson will teach how to complete the game from the title to the ending and back, and prove it with a test that presses the menu keys and lets the bot play all six levels.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xCF-shell-milestone.md) to read the lesson and see the code.

## Lesson 1036: kENGINE Course (Chapter 0xD0: Weapon Balance)
This lesson will teach how to find out what each weapon really does. A program takes the weapons to a firing range, lets the bot aim, and prints damage per second and the time to kill for four distances.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xD0-weapon-balance.md) to read the lesson and see the code.

## Lesson 1037: kENGINE Course (Chapter 0xD1: Enemy Balance)
This lesson will teach how to measure how dangerous each enemy is. The bot fights every enemy alone, 25 times on each difficulty, and a report prints the health it lost.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xD1-enemy-balance.md) to read the lesson and see the code.

## Lesson 1038: kENGINE Course (Chapter 0xD2: Ammo Balance)
This lesson will teach how to find out if the levels hold the right amount of ammunition. A report counts every round that lies in a level, every round the bot takes, and every round it fires.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xD2-ammo-balance.md) to read the lesson and see the code.

## Lesson 1039: kENGINE Course (Chapter 0xD3: Pacing)
This lesson will teach how to see the rhythm of a level on one line. A program follows the bot through the campaign and writes one letter for every two seconds: F for a fight, w for walking, l for looking around.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xD3-pacing.md) to read the lesson and see the code.

## Lesson 1040: kENGINE Course (Chapter 0xD4: Secrets)
This lesson will teach how to check the secrets of the campaign. For every level a program finds the hidden door in the map, lists what lies behind it, and sends the bot in.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xD4-secrets.md) to read the lesson and see the code.

## Lesson 1041: kENGINE Course (Chapter 0xD5: Difficulty Tuning)
This lesson will teach how to find out what "easy", "normal" and "hard" change. Two small tables in the code do all the work.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xD5-difficulty-tuning.md) to read the lesson and see the code.

## Lesson 1042: kENGINE Course (Chapter 0xD6: Playtest Notes)
This lesson will teach how to write a playtest log. Every important event of a run becomes one row in a file: a shot, a kill, a hit, an item.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xD6-playtest-notes.md) to read the lesson and see the code.

## Lesson 1043: kENGINE Course (Chapter 0xD7: Balance Milestone)
This lesson will teach how to write down twelve promises about the balance of the finished game, each with a smallest and a largest value, and let a program check them.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xD7-balance-milestone.md) to read the lesson and see the code.

## Lesson 1044: kENGINE Course (Chapter 0xD8: QA Checklist)
This lesson will teach how to let a program check that everything works before the game goes out to other people.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xD8-qa-checklist.md) to read the lesson and see the code.

## Lesson 1045: kENGINE Course (Chapter 0xD9: Bug Log)
This lesson will teach how to keep a bug log, with six real bugs from this project.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xD9-bug-log.md) to read the lesson and see the code.

## Lesson 1046: kENGINE Course (Chapter 0xDA: Polish Pass)
This lesson will teach how to polish the feel of the game: the screen shakes when a rocket explodes, and flashes when you are hurt or pick something up.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xDA-polish-pass.md) to read the lesson and see the code.

## Lesson 1047: kENGINE Course (Chapter 0xDB: Release Checklist)
This lesson will teach what to check before a release: that every file is what its name says, that every source has its license, and that no saves of our own are left in the folder.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xDB-release-checklist.md) to read the lesson and see the code.

## Lesson 1048: kENGINE Course (Chapter 0xDC: Final QA)
This lesson will teach how to find the bugs that nobody thought of.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xDC-final-qa.md) to read the lesson and see the code.

## Lesson 1049: kENGINE Course (Chapter 0xDD: Release Notes)
This lesson will teach how to keep one small text file with a line for every change, and let a program turn it into release notes.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xDD-release-notes.md) to read the lesson and see the code.

## Lesson 1050: kENGINE Course (Chapter 0xDE: Version Number)
This lesson will teach why a program needs a version number, and how to answer the first question after every bug report: which version do you have?

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xDE-version-number.md) to read the lesson and see the code.

## Lesson 1051: kENGINE Course (Chapter 0xDF: Credits)
This lesson will teach how to let the credits move slowly up the screen after the ending, and answer an honest question: who made this, and with what?

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xDF-credits.md) to read the lesson and see the code.

## Lesson 1052: kENGINE Course (Chapter 0xE0: Frame Time)
This lesson will teach how to measure how fast the game is, and why a number like "60 frames per second" hides the moments that hurt.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xE0-frame-time.md) to read the lesson and see the code.

## Lesson 1053: kENGINE Course (Chapter 0xE1: Memory Use)
This lesson will teach how to find out how many megabytes the game uses, which part is the largest, and whether it loses memory over time.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xE1-memory-use.md) to read the lesson and see the code.

## Lesson 1054: kENGINE Course (Chapter 0xE2: Load Time)
This lesson will teach how to measure each part of the wait between the double-click and the title menu, and why a first time is different from a second time.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xE2-load-time.md) to read the lesson and see the code.

## Lesson 1055: kENGINE Course (Chapter 0xE3: Frame Budget)
This lesson will teach how to divide the fixed time of a frame into updating, drawing and waiting, and what happens when it is used up.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xE3-frame-budget.md) to read the lesson and see the code.

## Lesson 1056: kENGINE Course (Chapter 0xE4: Profiling)
This lesson will teach how to use a profiler to find out which function needs how much time.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xE4-profiling.md) to read the lesson and see the code.

## Lesson 1057: kENGINE Course (Chapter 0xE5: Optimization)
This lesson will teach how to optimize what the profile shows: drawing the same walls again in every frame.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xE5-optimization.md) to read the lesson and see the code.

## Lesson 1058: kENGINE Course (Chapter 0xE6: Performance Milestone)
This lesson will teach how to set five limits for speed, memory and loading, let the bot play the whole campaign, and let the program say "met" or "missed".

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xE6-performance-milestone.md) to read the lesson and see the code.

## Lesson 1059: kENGINE Course (Chapter 0xE7: Performance Review)
This lesson will teach how to notice when a game becomes a little slower with every change.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xE7-performance-review.md) to read the lesson and see the code.

## Lesson 1060: kENGINE Course (Chapter 0xE8: Package Manifest)
This lesson will teach how to list every file the game needs, and say clearly which one is missing or damaged.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xE8-package-manifest.md) to read the lesson and see the code.

## Lesson 1061: kENGINE Course (Chapter 0xE9: Build Script)
This lesson will teach how to make a release with one script, so that no step is ever forgotten.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xE9-build-script.md) to read the lesson and see the code.

## Lesson 1062: kENGINE Course (Chapter 0xEA: App Bundle)
This lesson will teach how to turn the program and its files into one thing that looks like an app on a Mac: `kENGINE.app`.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xEA-app-bundle.md) to read the lesson and see the code.

## Lesson 1063: kENGINE Course (Chapter 0xEB: App Icon)
This lesson will teach how to make the icon that players click on. One picture of 1024 x 1024 pixels becomes ten pictures in one file, and macOS shows the one that fits.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xEB-app-icon.md) to read the lesson and see the code.

## Lesson 1064: kENGINE Course (Chapter 0xEC: Asset Paths)
This lesson will teach how to make the game find its files no matter who starts it and from where, and give saves, options and keys a proper home.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xEC-asset-paths.md) to read the lesson and see the code.

## Lesson 1065: kENGINE Course (Chapter 0xED: Self-Contained Libraries)
This lesson will teach how to make an app that needs nothing but macOS. So far it starts only on a computer where raylib is installed.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xED-self-contained-libraries.md) to read the lesson and see the code.

## Lesson 1066: kENGINE Course (Chapter 0xEE: Code Signing and Release)
This lesson will teach how to seal the app so that every change is noticed, pack it into one file that can be handed out, and write down its checksum.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xEE-code-signing-and-release.md) to read the lesson and see the code.

## Lesson 1067: kENGINE Course (Chapter 0xEF: Packaging Milestone)
This lesson will teach how to bring the whole part together. One command tests the game, builds it, puts it into an app, seals it, packs it, unpacks it in a strange place and starts it there.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xEF-packaging-milestone.md) to read the lesson and see the code.

## Lesson 1068: kENGINE Course (Chapter 0xF0: Mod Support)
This lesson will teach how to let players change the game without touching our files. A folder with pictures, sounds or maps in it, put into the right place, replaces the originals.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xF0-mod-support.md) to read the lesson and see the code.

## Lesson 1069: kENGINE Course (Chapter 0xF1: Map Packs)
This lesson will teach how to play campaigns that other people made. A map pack is a folder with maps and a small text list.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xF1-map-packs.md) to read the lesson and see the code.

## Lesson 1070: kENGINE Course (Chapter 0xF2: The Engine Library)
This lesson will teach how to cut the reusable part out of the game. At the end there is one file, `libkengine.a`, and a folder with 25 headers.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xF2-engine-library.md) to read the lesson and see the code.

## Lesson 1071: kENGINE Course (Chapter 0xF3: A Second Game)
This lesson will teach how to build a small, complete game on the library, and not another shooter. *Lantern Cave* is seen from above and played in turns.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xF3-a-second-game.md) to read the lesson and see the code.

## Lesson 1072: kENGINE Course (Chapter 0xF4: API Documentation)
This lesson will teach how to write a reference for the library, a list of every function with its meaning and its parameters.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xF4-api-documentation.md) to read the lesson and see the code.

## Lesson 1073: kENGINE Course (Chapter 0xF5: Demo Replay)
This lesson will teach how to record a level while you play it, and watch it again, step by step and exactly. The file is small, because it holds only what you pressed and not what you saw.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xF5-demo-replay.md) to read the lesson and see the code.

## Lesson 1074: kENGINE Course (Chapter 0xF6: Save Migration)
This lesson will teach how to change the format of the save files without losing a single saved game. An old file is converted step by step when it is loaded, and the old one is kept beside the new.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xF6-save-migration.md) to read the lesson and see the code.

## Lesson 1075: kENGINE Course (Chapter 0xF7: Beyond Milestone)
This lesson will teach how to use everything of this part at the same time, as one player would. A single test plays the role of that player.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xF7-beyond-milestone.md) to read the lesson and see the code.

## Lesson 1076: kENGINE Course (Chapter 0xF8: Appendix: Build and Make)
This lesson will teach how to look up every compiler flag and every make rule of this book in one place, and find out with one command whether your computer has all the tools.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xF8-appendix-build-and-make.md) to read the lesson and see the code.

## Lesson 1077: kENGINE Course (Chapter 0xF9: Appendix: raylib)
This lesson will teach how to find every raylib function this book calls, what it does, and the lesson that explains it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xF9-appendix-raylib.md) to read the lesson and see the code.

## Lesson 1078: kENGINE Course (Chapter 0xFA: Appendix: Aseprite)
This lesson will teach how to look up every Aseprite command and every script function this book uses, and draw, export and check a small animated coin with them.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xFA-appendix-aseprite.md) to read the lesson and see the code.

## Lesson 1079: kENGINE Course (Chapter 0xFB: Appendix: Tiled)
This lesson will teach how to look up everything a map of this book may contain, build a small level by hand, and let a program find the mistakes in it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xFB-appendix-tiled.md) to read the lesson and see the code.

## Lesson 1080: kENGINE Course (Chapter 0xFC: Appendix: lldb)
This lesson will teach how to find three planted bugs with a debugger and three checking tools, and look up the commands later.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xFC-appendix-lldb.md) to read the lesson and see the code.

## Lesson 1081: kENGINE Course (Chapter 0xFD: Appendix: Glossary)
This lesson will teach how to look up any word this book has defined, on a page or with a program. By the end you will be able to read a table from a text file, search it, and keep a list of more than a thousand entries in order without sorting it by hand.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xFD-appendix-glossary.md) to read the lesson and see the code.

## Lesson 1082: kENGINE Course (Chapter 0xFE: The Road to kDOOM)
This lesson will teach how to see how much of a real Doom engine you already know, and write a small file in the format that Doom has used since 1993.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xFE-the-road-to-kdoom.md) to read the lesson and see the code.

## Lesson 1083: kENGINE Course (Chapter 0xFF: The Last Lesson)
This lesson will teach how to look back at what was built, count it honestly, name what is missing, and choose what to do next.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE/blob/main/CHAPTERS/chapter-0xFF-the-last-lesson.md) to read the lesson and see the code.

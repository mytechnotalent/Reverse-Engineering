[⬅ Back to the main index](../README.md)

# kDOOM Development Course

## Lesson 1132: kDOOM Development Course (Preamble 0: Setup)
This lesson will teach install GCC, Make and raylib 5.5, then build and run the finished kDOOM so you know your tools work before you write a single line.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-00-setup.md) to read the lesson and see the code.

## Lesson 1133: kDOOM Development Course (Preamble 1: What Is a Computer?)
This lesson will teach know what the processor, memory, storage, files, programs and the operating system are, what compiling does, and what a game loop and "frames per second" mean, each tied to something kDOOM really does.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-01-what-is-a-computer.md) to read the lesson and see the code.

## Lesson 1134: kDOOM Development Course (Preamble 2: Binary and Hexadecimal)
This lesson will teach read and convert numbers in decimal, binary and hexadecimal, understand how negative numbers are stored, and decode the first 12 bytes of `doom1.wad` by hand, including the little-endian byte order Doom uses.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-02-binary-and-hexadecimal.md) to read the lesson and see the code.

## Lesson 1135: kDOOM Development Course (Preamble 3: The Terminal)
This lesson will teach move around folders, run programs with arguments, and read exit codes in PowerShell and Git Bash, and understand the PATH variable that lets you type `gcc` from anywhere.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-03-the-terminal.md) to read the lesson and see the code.

## Lesson 1136: kDOOM Development Course (Preamble 4: Your First C Program)
This lesson will teach write, compile and run a C program; know what `#include`, `main`, `printf` and `return 0` mean; read compiler errors and warnings; and understand every option kDOOM's Makefile passes to GCC.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-04-your-first-c-program.md) to read the lesson and see the code.

## Lesson 1137: kDOOM Development Course (Preamble 5: Variables and Types)
This lesson will teach declare variables of every type kDOOM uses (`int`, `float`, `char`, `bool`, `uint8_t`, `int16_t`, `int32_t`, `size_t`), know their sizes and ranges, and predict what happens on overflow and in conversions and casts.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-05-variables-and-types.md) to read the lesson and see the code.

## Lesson 1138: kDOOM Development Course (Preamble 6: Operators and Expressions)
This lesson will teach read and write every kind of C expression kDOOM uses: arithmetic and `%`, comparisons, `&&` `||` `!` with short-circuiting, the bitwise operators, compound assignment, `++` and `--`, the conditional `?:` and the comma operator, and know how integer promotion and precedence decide the result.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-06-operators-and-expressions.md) to read the lesson and see the code.

## Lesson 1139: kDOOM Development Course (Preamble 7: Control Flow)
This lesson will teach make programs choose and repeat with `if`/`else`, `for`, `while`, `do`-`while` and `switch`, leave loops and functions early with `break`, `continue` and `return`, and recognize each pattern in kDOOM's real loops.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-07-control-flow.md) to read the lesson and see the code.

## Lesson 1140: kDOOM Development Course (Preamble 8: Functions)
This lesson will teach define and call functions with parameters and return values, tell declarations, definitions and prototypes apart, keep helpers private with `static`, write a recursive function like kDOOM's BSP walk, and document every function in kDOOM's Doxygen style within the 8-line rule.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-08-functions.md) to read the lesson and see the code.

## Lesson 1141: kDOOM Development Course (Preamble 9: Arrays and Strings)
This lesson will teach store many values of one type side by side in memory, find any one of them by its number, and handle text the way C and the WAD format do.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-09-arrays-and-strings.md) to read the lesson and see the code.

## Lesson 1142: kDOOM Development Course (Preamble 10: Pointers)
This lesson will teach understand addresses and pointers well enough to read every `*`, `&`, `->` and `const` in kDOOM, including pointer arithmetic over WAD bytes and tables of functions.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-10-pointers.md) to read the lesson and see the code.

## Lesson 1143: kDOOM Development Course (Preamble 11: Structs, Enums and Typedef)
This lesson will teach group related values into records, give numbers names, and build records in one expression, exactly as the kDOOM headers do.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-11-structs-enums-typedef.md) to read the lesson and see the code.

## Lesson 1144: kDOOM Development Course (Preamble 12: Memory)
This lesson will teach know where every object in a C program lives, how long it lives, and how kDOOM asks for and gives back memory with `malloc`, `calloc`, `realloc` and `free`.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-12-memory.md) to read the lesson and see the code.

## Lesson 1145: kDOOM Development Course (Preamble 13: Many Files)
This lesson will teach understand how kDOOM's 13 `.c` files and 12 `.h` files become one program: the preprocessor, headers, `extern`, `static`, compiling, and linking with raylib and Windows.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-13-many-files.md) to read the lesson and see the code.

## Lesson 1146: kDOOM Development Course (Preamble 14: The Standard Library)
This lesson will teach know every C standard library function kDOOM calls: its header, its exact signature, what the C11 standard says it does, and the kDOOM line that uses it.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-14-the-standard-library.md) to read the lesson and see the code.

## Lesson 1147: kDOOM Development Course (Preamble 15: Make)
This lesson will teach understand what `make` does, read every line of the kDOOM Makefile, and write a Makefile of your own in the same style.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-15-make.md) to read the lesson and see the code.

## Lesson 1148: kDOOM Development Course (Preamble 16: What Is raylib?)
This lesson will teach understand what a library is, what raylib 5.5 is made of, and how kDOOM finds it and links it into `kdoom.exe`.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-16-what-is-raylib.md) to read the lesson and see the code.

## Lesson 1149: kDOOM Development Course (Preamble 17: The Window and the Game Loop)
This lesson will teach open a raylib window, draw frames in a loop, measure time, and understand how kDOOM runs its game at a fixed 35 ticks per second while drawing as many frames as the screen allows.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-17-the-window-and-the-game-loop.md) to read the lesson and see the code.

## Lesson 1150: kDOOM Development Course (Preamble 18: Input)
This lesson will teach read the keyboard and mouse with raylib, understand exactly when a key counts as "down" or "pressed", and see why kDOOM latches presses between ticks.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-18-input.md) to read the lesson and see the code.

## Lesson 1151: kDOOM Development Course (Preamble 19: Images and Textures)
This lesson will teach know the difference between a raylib `Image` and a `Texture2D`, upload truecolor pixels to the graphics card every frame, and draw them scaled into the largest 4:3 rectangle of the window.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-19-images-and-textures.md) to read the lesson and see the code.

## Lesson 1152: kDOOM Development Course (Preamble 20: Sound)
This lesson will teach understand digital sound (samples, sample rate, sample size, channels), raylib's audio device, waves, sounds and sound aliases, volume and pan, and the layout of a Doom sound lump, so that Chapter 25 can turn Doom's sounds into raylib sounds.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-20-sound.md) to read the lesson and see the code.

## Lesson 1153: kDOOM Development Course (Preamble 21: Maths for a 3D Game)
This lesson will teach learn the coordinates, angles, trigonometry, vectors, dot and cross products, interpolation and perspective projection that kDOOM uses, each with a worked numeric example and the kDOOM or Doom code that uses it.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-21-maths-for-a-3d-game.md) to read the lesson and see the code.

## Lesson 1154: kDOOM Development Course (Preamble 22: What Is Doom?)
This lesson will teach understand the Doom data kDOOM plays: WAD files and their lumps, the map lumps and the BSP tree, the palette and colormaps, the picture formats, the 35 Hz tic, thing types and linedef specials, and where Ultimate Doom Builder and OTEX fit in.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-22-what-is-doom.md) to read the lesson and see the code.

## Lesson 1155: kDOOM Development Course (Preamble 23: The Code Style)
This lesson will teach learn the exact rules every kDOOM source file follows, so you can read any file at a glance and write your own code the same way from Chapter 1 on.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/preamble-23-the-code-style.md) to read the lesson and see the code.

## Lesson 1156: kDOOM Development Course (Chapter 1: The Project Skeleton)
This lesson will teach set up the kDOOM folder, the build recipe, the settings file and the Windows icon, so that one word, `make`, turns the source code into `kdoom.exe`.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-01-the-project-skeleton.md) to read the lesson and see the code.

## Lesson 1157: kDOOM Development Course (Chapter 2: wad.h)
This lesson will teach write the header that describes one lump of a WAD file and declares every function the rest of kDOOM uses to read WAD files.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-02-wad-h.md) to read the lesson and see the code.

## Lesson 1158: kDOOM Development Course (Chapter 3: wad.c)
This lesson will teach write the code that reads whole WAD files into memory, builds one table of every lump, and finds lumps by name.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-03-wad-c.md) to read the lesson and see the code.

## Lesson 1159: kDOOM Development Course (Chapter 4: gfx.h)
This lesson will teach write the header that describes kDOOM's pictures, the two colour tables and every graphics function the rest of the game may call.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-04-gfx-h.md) to read the lesson and see the code.

## Lesson 1160: kDOOM Development Course (Chapter 5: Patches and Textures)
This lesson will teach write the half of `src/gfx.c` that decodes Doom patches and builds wall textures from `PNAMES`, `TEXTURE1` and `TEXTURE2`.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-05-patches-and-textures.md) to read the lesson and see the code.

## Lesson 1161: kDOOM Development Course (Chapter 6: Animations, Switches and Sprites)
This lesson will teach finish `src/gfx.c`: animated textures and flats, switch pairs, the sprite lookup and the public start-up function `gfx_init`, then see real Doom textures in a raylib window.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-06-animations-switches-sprites.md) to read the lesson and see the code.

## Lesson 1162: kDOOM Development Course (Chapter 7: map.h)
This lesson will teach write the header that describes a loaded Doom map in memory: its vertices, sectors, sidedefs, linedefs, BSP segments, subsectors, nodes and things, and the functions that load a map and answer geometric questions about it.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-07-map-h.md) to read the lesson and see the code.

## Lesson 1163: kDOOM Development Course (Chapter 8: Loading a Map)
This lesson will teach read the eight map lumps of a Doom map out of the WAD, turn every record into the in-memory types of `map.h`, and link them together with pointers.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-08-loading-a-map.md) to read the lesson and see the code.

## Lesson 1164: kDOOM Development Course (Chapter 9: Map Geometry)
This lesson will teach answer the geometric questions the whole game asks about a map: which side of a line a point is on, which subsector and sector contain a point, where a path crosses a wall, and how far a point is from a wall.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-09-map-geometry.md) to read the lesson and see the code.

## Lesson 1165: kDOOM Development Course (Chapter 10: The Thing Table)
This lesson will teach describe every monster, item, decoration, projectile and effect that kDOOM knows as one row of a constant table, and write the function that finds a row.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-10-the-thing-table.md) to read the lesson and see the code.

## Lesson 1166: kDOOM Development Course (Chapter 11: mobj.h)
This lesson will teach declare the map object, the record that holds one live monster, item, projectile or effect, and the functions that create, move, hurt and remove it.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-11-mobj-h.md) to read the lesson and see the code.

## Lesson 1167: kDOOM Development Course (Chapter 12: Spawning and States)
This lesson will teach write the part of `mobj.c` that creates objects, frees them, and animates them through their frame sequences once per tick.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-12-spawning-and-states.md) to read the lesson and see the code.

## Lesson 1168: kDOOM Development Course (Chapter 13: Movement and Collision)
This lesson will teach write the code that decides whether an object may move to a new spot, so that walls, ledges, low ceilings and other solid objects stop it.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-13-movement-and-collision.md) to read the lesson and see the code.

## Lesson 1169: kDOOM Development Course (Chapter 14: Sight, Shots and Damage)
This lesson will teach write the part of `mobj.c` that decides who can see whom, fires bullets and projectiles, hurts and kills objects, and blows things up.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-14-sight-shots-and-damage.md) to read the lesson and see the code.

## Lesson 1170: kDOOM Development Course (Chapter 15: Monster AI)
This lesson will teach give every monster a brain: notice the player, walk toward it, choose between a claw and a fireball, and fire on the right frame.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-15-monster-ai.md) to read the lesson and see the code.

## Lesson 1171: kDOOM Development Course (Chapter 16: player.h)
This lesson will teach write the header that describes one tick of player input (`ticcmd_t`), everything the game remembers about the player (`player_t`), what a weapon is (`weapon_t`), and the four functions the rest of kDOOM calls to run the player.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-16-player-h.md) to read the lesson and see the code.

## Lesson 1172: kDOOM Development Course (Chapter 17: Player Movement)
This lesson will teach start `src/player.c` and write everything that moves the player: thrust from the ticcmd, momentum and friction, sliding along walls, jumping, gravity, the eye height and the weapon bob, plus the three public functions that create, reset and run the player.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-17-player-movement.md) to read the lesson and see the code.

## Lesson 1173: kDOOM Development Course (Chapter 18: Weapons)
This lesson will teach write the weapon table and the code that switches weapons, runs the firing animation, spends ammo and fires bullets, melee hits and projectiles.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-18-weapons.md) to read the lesson and see the code.

## Lesson 1174: kDOOM Development Course (Chapter 19: Pickups, Power-ups and Use)
This lesson will teach finish `src/player.c`: the table of everything the player can pick up and the functions that give it, the power-up timers, the use key, the tick of a living player, armor, and `player_absorb`, which turns incoming damage into lost health.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-19-pickups-powerups-use.md) to read the lesson and see the code.

## Lesson 1175: kDOOM Development Course (Chapter 20: spec.h and the Specials Table)
This lesson will teach write the public header of the specials module and the top of `spec.c`: the constants, the record types, the table that describes every supported vanilla linedef action as one row of data, and the small helper functions that every action in the next chapters shares.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-20-specials-table.md) to read the lesson and see the code.

## Lesson 1176: kDOOM Development Course (Chapter 21: Movers: Doors and Lifts)
This lesson will teach write the mover engine that moves every floor and ceiling one tic at a time, and on top of it every door and lift action.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-21-doors-and-lifts.md) to read the lesson and see the code.

## Lesson 1177: kDOOM Development Course (Chapter 22: Floors, Ceilings, Crushers and Stairs)
This lesson will teach write every floor, ceiling, crusher, staircase and donut action, each one a few lines on top of the mover engine.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-22-floors-ceilings-crushers-stairs.md) to read the lesson and see the code.

## Lesson 1178: kDOOM Development Course (Chapter 23: Lights and Sector Effects)
This lesson will teach make sector lights change when a line is triggered, make flickering, strobing, glowing and fire lights run every tick, hurt the player on nukage and slime, scroll wall textures and start the two timed doors.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-23-lights-and-sector-effects.md) to read the lesson and see the code.

## Lesson 1179: kDOOM Development Course (Chapter 24: Triggers)
This lesson will teach connect the specials table to the world: run a special when a line is used, walked over or shot, flip and pop back switch textures, teleport, exit the level, run the boss-death rules, and write the six public functions of `spec.h`.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-24-triggers.md) to read the lesson and see the code.

## Lesson 1180: kDOOM Development Course (Chapter 25: Sound)
This lesson will teach turn Doom's DMX sound lumps into raylib sounds and play them with distance volume and stereo panning.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-25-sound.md) to read the lesson and see the code.

## Lesson 1181: kDOOM Development Course (Chapter 26: render.h and the Frame)
This lesson will teach write the renderer's public header, the data and constants every part of the renderer shares, and the camera maths that turns a point on the map into a column on the screen.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-26-the-frame.md) to read the lesson and see the code.

## Lesson 1182: kDOOM Development Course (Chapter 27: Columns and Light)
This lesson will teach turn palette textures and flats into shaded truecolor samples with nearest, linear, trilinear and anisotropic filtering, build mipmaps, implement sector light modes, dynamic lights and procedural brightmaps, and apply GPU post-processing (bloom, depth ambient occlusion and FXAA).

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-27-columns-and-light.md) to read the lesson and see the code.

## Lesson 1183: kDOOM Development Course (Chapter 28: Walls and the BSP Walk)
This lesson will teach walk the map's BSP tree from the nearest space to the farthest and draw every visible wall, one screen column at a time, closing columns as solid walls fill them.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-28-walls-and-the-bsp-walk.md) to read the lesson and see the code.

## Lesson 1184: kDOOM Development Course (Chapter 29: Floors, Ceilings and the Sky)
This lesson will teach fill the space above and below every wall column with a perspective-correct floor, a ceiling, or the sky.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-29-floors-ceilings-sky.md) to read the lesson and see the code.

## Lesson 1185: kDOOM Development Course (Chapter 30: Sprites and Masked Walls)
This lesson will teach draw every monster, item and see-through wall in the right place, at the right size, hidden behind the right walls, from the farthest to the nearest.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-30-sprites-and-masked-walls.md) to read the lesson and see the code.

## Lesson 1186: kDOOM Development Course (Chapter 31: The Automap)
This lesson will teach draw a top-down map of every wall the player has seen, in Doom's colours, with a white arrow for the player, into the same 32-bit RGBA framebuffer the 3D view uses.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-31-the-automap.md) to read the lesson and see the code.

## Lesson 1187: kDOOM Development Course (Chapter 32: The Status Bar)
This lesson will teach draw the weapon in the player's hands and Doom's status bar (numbers, face, keys, arms), and choose the palette tint and power-up colormap for the frame.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-32-the-status-bar.md) to read the lesson and see the code.

## Lesson 1188: kDOOM Development Course (Chapter 33: The Game)
This lesson will teach tie every module together into a game: load a map and spawn what belongs to the skill, advance the world one tick at a time in a fixed order, and handle exits, secret exits, death and restart.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-33-the-game.md) to read the lesson and see the code.

## Lesson 1189: kDOOM Development Course (Chapter 34: main.c)
This lesson will teach write the program's entry point: read the command line and `kdoom.cfg` video/quality options, create a resizable high-DPI window, pick the dynamic render target, upload the 32-bit RGBA framebuffer, run the GPU post-processing shader, and drive the game at a fixed 35 ticks per second with smooth interpolated drawing.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-34-main-c.md) to read the lesson and see the code.

## Lesson 1190: kDOOM Development Course (Chapter 35: The Complete Game)
This lesson will teach build the finished kDOOM from a clean folder, run it, check every feature in the game, play your own Ultimate Doom Builder map with OTEX, and see the whole architecture at once.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/chapter-35-the-complete-game.md) to read the lesson and see the code.

## Lesson 1191: kDOOM Development Course (Appendix 1: Every raylib Function kDOOM Calls)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-01-raylib-functions.md) to read the lesson and see the code.

## Lesson 1192: kDOOM Development Course (Appendix 2: The WAD Format)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-02-wad-format.md) to read the lesson and see the code.

## Lesson 1193: kDOOM Development Course (Appendix 3: The Map Lumps)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-03-map-lumps.md) to read the lesson and see the code.

## Lesson 1194: kDOOM Development Course (Appendix 4: Graphics Formats)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-04-graphics-formats.md) to read the lesson and see the code.

## Lesson 1195: kDOOM Development Course (Appendix 5: Linedef Specials)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-05-linedef-specials.md) to read the lesson and see the code.

## Lesson 1196: kDOOM Development Course (Appendix 6: Thing Types)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-06-thing-types.md) to read the lesson and see the code.

## Lesson 1197: kDOOM Development Course (Appendix 7: C Operator Precedence)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-07-c-operator-precedence.md) to read the lesson and see the code.

## Lesson 1198: kDOOM Development Course (Appendix 8: The Code Style)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-08-code-style.md) to read the lesson and see the code.

## Lesson 1199: kDOOM Development Course (Appendix 9: Debugging)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-09-debugging.md) to read the lesson and see the code.

## Lesson 1200: kDOOM Development Course (Appendix 10: Troubleshooting)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-10-troubleshooting.md) to read the lesson and see the code.

## Lesson 1201: kDOOM Development Course (Appendix 11: Glossary)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-11-glossary.md) to read the lesson and see the code.

## Lesson 1202: kDOOM Development Course (Appendix 12: Sources)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-12-sources.md) to read the lesson and see the code.

## Lesson 1203: kDOOM Development Course (Appendix 13: Exercises Index)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-13-exercises-index.md) to read the lesson and see the code.

## Lesson 1204: kDOOM Development Course (Appendix 14: Credits)
This lesson will teach the kDOOM reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/kDOOM-Development/blob/main/CHAPTERS/appendix-14-credits.md) to read the lesson and see the code.

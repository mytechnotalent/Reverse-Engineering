[⬅ Back to the main index](../README.md)

# C from Zero (Mac Edition) Course

## Lesson 491: C from Zero (Mac Edition) Course (Week 1: Chapter 1: Your workshop)
This lesson will teach install Apple's Command Line Tools and check that `cc`, `make` and `lldb` are there, move around the Terminal with `pwd`, `ls` and `cd`, build a three-file C program with `make` and run it, and read a compiler error and stop a running program in the debugger, LLDB.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK001/WEEK001.md) to read the lesson and see the code.

## Lesson 492: C from Zero (Mac Edition) Course (Week 2: Chapter 2: Numbers and words)
This lesson will teach make a variable and pick the right type for a value: `int`, `float`, `double` or `char`, print any value with `printf` and the right format specifier, do math with `+`, `-`, `*`, `/` and `%`, and say what overflow is and lock a value with `const`.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK002/WEEK002.md) to read the lesson and see the code.

## Lesson 493: C from Zero (Mac Edition) Course (Week 3: Chapter 3: Your own functions)
This lesson will teach write your own function and name its four parts, call it with different values and hand a value back with `return`, tell a declaration from a definition and say why the header file and its include guard exist, and say how `make` turns three files into one program.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK003/WEEK003.md) to read the lesson and see the code.

## Lesson 494: C from Zero (Mac Edition) Course (Week 4: Chapter 4: Making decisions)
This lesson will teach make a program choose with `if`, `else` and an `else if` chain, use the six comparison operators and tell `=` from `==`, join conditions with `&&`, `||` and `!` and explain short-circuit evaluation, and read a `switch`, a ternary and real decision code from the finished game.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK004/WEEK004.md) to read the lesson and see the code.

## Lesson 495: C from Zero (Mac Edition) Course (Week 5: Chapter 5: Loops)
This lesson will teach repeat a block of code with a `while` loop and a `for` loop, use the shortcuts `i++`, `i--`, `+=` and `-=` and count up and down, recognise an infinite loop and use `do ... while`, `break` and `continue`, and say why a game is one loop that runs about 60 times a second.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK005/WEEK005.md) to read the lesson and see the code.

## Lesson 496: C from Zero (Mac Edition) Course (Week 6: Chapter 6: Arrays)
This lesson will teach declare an array and read and write one element by its index, walk an array with a `for` loop to find a total, the highest value and a count, count its elements with `sizeof(a) / sizeof(a[0])` and pass it to a function, and explain what happens when code goes out of bounds.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK006/WEEK006.md) to read the lesson and see the code.

## Lesson 497: C from Zero (Mac Edition) Course (Week 7: Chapter 7: Structs)
This lesson will teach define a struct with `typedef` and reach its fields with the dot `.`, nest one struct in another and make an array of structs, pass a struct to a function and say why the original does not change, and read the real `Door`, `Drone`, `Item`, `Player` and `Game` structs of the game.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK007/WEEK007.md) to read the lesson and see the code.

## Lesson 498: C from Zero (Mac Edition) Course (Week 8: Chapter 8: Pointers)
This lesson will teach get an address with `&` and reach through a pointer with `*`, let a function change the caller's variable with a pointer parameter, use the arrow `->` and mark a pointer `const`, and say what `NULL` is and what happens when you reach through it.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK008/WEEK008.md) to read the lesson and see the code.

## Lesson 499: C from Zero (Mac Edition) Course (Week 9: Chapter 9: Strings)
This lesson will teach say what a string really is, an array of `char` that ends in a zero byte, tell a `char name[16]` from a `const char *`, measure one with `strlen` and compare two with `strcmp`, and copy a string without an overflow and build text from numbers with `snprintf`.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK009/WEEK009.md) to read the lesson and see the code.

## Lesson 500: C from Zero (Mac Edition) Course (Week 10: Chapter 10: A window and the game loop)
This lesson will teach say what a library is and read the command that builds a raylib program, open a window and write the game loop, explain frames per second and delta time and why movement is multiplied by `dt`, and draw rectangles, text and numbers and read the keyboard with `IsKeyDown` and `IsKeyPressed`.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK010/WEEK010.md) to read the lesson and see the code.

## Lesson 501: C from Zero (Mac Edition) Course (Week 11: Chapter 11: The 3D camera)
This lesson will teach name the three axes of the world and use a `Vector3` as a point and a direction, add, subtract, scale, measure and normalize vectors, fill in a `Camera3D` and explain perspective and field of view, and draw cubes, a grid and lines inside `BeginMode3D` and `EndMode3D`.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK011/WEEK011.md) to read the lesson and see the code.

## Lesson 502: C from Zero (Mac Edition) Course (Week 12: Chapter 12: The player)
This lesson will teach describe a first-person player with a position, a yaw and a pitch, turn an angle into a direction with `sinf` and `cosf` and clamp how far it looks up and down, read the mouse and keyboard and walk with WASD at the same speed on any Mac, and build a fresh `Camera3D` from the player every frame.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK012/WEEK012.md) to read the lesson and see the code.

## Lesson 503: C from Zero (Mac Edition) Course (Week 13: Chapter 13: Meet Blender)
This lesson will teach install Blender and move, scale and rotate a cube with G, S and R, read and type Location and Dimensions and export a scene to glTF, read a short Python script and run Blender headless to build the level, and load a model in C with `LoadModel` and draw it with `DrawModel`.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK013/WEEK013.md) to read the lesson and see the code.

## Lesson 504: C from Zero (Mac Edition) Course (Week 14: Chapter 14: The level shell)
This lesson will teach draw the floor plan of the game's four rooms and give every wall and doorway a coordinate, build any box from its low and high edges with `slab` and split a wall round its doorways with `spans`, work a wall through by hand with its lintels and collision records, and build the whole shell with `build_shell.py` and walk it in the C `viewer`.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK014/WEEK014.md) to read the lesson and see the code.

## Lesson 505: C from Zero (Mac Edition) Course (Week 15: Chapter 15: Room finish)
This lesson will teach name the four mouldings of a finished wall and read `moulding` and `room_finish` line by line, place things in mirrored pairs and build crate stacks and pedestals as collision solids, explain z-fighting and read the code that proves the level has none, and print the level's collision table as C with `print_solids`.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK015/WEEK015.md) to read the lesson and see the code.

## Lesson 506: C from Zero (Mac Edition) Course (Week 16: Chapter 16: Materials and textures)
This lesson will teach say what a material is and what each of the four PBR maps does to light, turn a folder of CC0 pictures into a Blender material and tint it, explain UV mapping, texel density and why a texture stretches, and round the edges of the trim with `bevel_all` and load the textured level in the C `viewer`.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK016/WEEK016.md) to read the lesson and see the code.

## Lesson 507: C from Zero (Mac Edition) Course (Week 17: Chapter 17: Baked lighting)
This lesson will teach explain why a game bakes its light and tell direct light from indirect, describe a lightmap and why it needs its own non-overlapping UV set, read every line of the lighting code from `join_level` to `save_light`, and run the real bake with `bake_light.py` and do it by hand in Blender.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK017/WEEK017.md) to read the lesson and see the code.

## Lesson 508: C from Zero (Mac Edition) Course (Week 18: Chapter 18: Loading the level)
This lesson will teach say what is inside `level.glb` and `lightmap.png` and what raylib turns them into, explain what a shader is and read GLSL and the level's vertex and fragment shaders, explain the baked path and the dynamic four-lamp path and why the lightmap rides in the EMISSION slot, and read the real `world` module that draws the level.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK018/WEEK018.md) to read the lesson and see the code.

## Lesson 509: C from Zero (Mac Edition) Course (Week 19: Chapter 19: Collision)
This lesson will teach explain why a game collides with boxes, not the picture it draws, describe the player as a circle and a wall as an axis-aligned box, work out by hand where `box_push` moves a player who stepped into a wall and read `box.h` and `box.c`, and add one line to `game_move` and name two things this collision gets wrong.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK019/WEEK019.md) to read the lesson and see the code.

## Lesson 510: C from Zero (Mac Edition) Course (Week 20: Chapter 20: Doors)
This lesson will teach model a blast door in Blender from three boxes and build it with `build_door` or by hand, describe a door in C with one small `struct`, find the nearest door and toggle it with the E key and slide it smoothly with easing, and make a shut door solid with box collision and draw one model turned into four doorways.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK020/WEEK020.md) to read the lesson and see the code.

## Lesson 511: C from Zero (Mac Edition) Course (Week 21: Chapter 21: Pieces and inventory)
This lesson will teach model a gear in Blender from two cylinders and eight boxes placed with cosine and sine, build it with `build_item` or by hand and match its numbers to the three pedestals, describe a piece in C and collect it by walking close, and keep an inventory by counting `taken` flags and show `Pieces: 1 / 3` on the HUD.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK021/WEEK021.md) to read the lesson and see the code.

## Lesson 512: C from Zero (Mac Edition) Course (Week 22: Chapter 22: The exit and winning)
This lesson will teach write the game's win condition as two tests and keep its state as one `int` named `won`, draw the game as a tiny two-state machine, model the exit pillar in Blender with `build_exit` and read the `Z-FIGHT` message crossed panels cause, and make the E key do the nearest useful thing and draw a centered win message.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK022/WEEK022.md) to read the lesson and see the code.

## Lesson 513: C from Zero (Mac Edition) Course (Week 23: Chapter 23: Sound)
This lesson will teach explain what digital sound is, a list of samples played at a fixed rate, read the four facts of a sound file and work out its size in bytes, start the audio device and load, play and free a `Sound`, and play a footstep every 1.8 meters and give the door, pickup, exit and win each its own sound.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK023/WEEK023.md) to read the lesson and see the code.

## Lesson 514: C from Zero (Mac Edition) Course (Week 24: Chapter 24: The drone model)
This lesson will teach name the parts of a quadcopter and build round parts with `add_cyl`, `add_ring` and `add_ball`, get perfect symmetry from one function called four times with a sign, explain why a turned cylinder smears its texture and how `own_uv` prevents it, and load `drone.glb` and `rotor.glb` in C and draw one body with four rotors.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK024/WEEK024.md) to read the lesson and see the code.

## Lesson 515: C from Zero (Mac Edition) Course (Week 25: Chapter 25: Drones in the game)
This lesson will teach describe a flying enemy in C with one small `struct`, place eight drones from one table of mirrored start points, make a drone chase the player by subtract, normalize and scale and stop it 1.5 m short, and make a blocked drone slide round what stopped it, cap the frame step, and count the living drones on the HUD.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK025/WEEK025.md) to read the lesson and see the code.

## Lesson 516: C from Zero (Mac Edition) Course (Week 26: Chapter 26: The shotgun model)
This lesson will teach model a pump shotgun in Blender from seven boxes and build it with `build_gun` or by hand, say what a viewmodel is and why the gun is not really in the level, place it from the player's forward, right and up vectors and read the matrix that turns it, and draw it last after clearing the depth buffer so no wall cuts it off.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK026/WEEK026.md) to read the lesson and see the code.

## Lesson 517: C from Zero (Mac Edition) Course (Week 27: Chapter 27: Shooting)
This lesson will teach stop something happening too often with a countdown timer and read the `weapon` module's two timers, work out a dot product by hand and see why the shotgun's reach is a cone, decide a hit with no bullet using `drone_in_cone` and stop a shot at a wall, and catch a mouse click and make the gun kick back and flash.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK027/WEEK027.md) to read the lesson and see the code.

## Lesson 518: C from Zero (Mac Edition) Course (Week 28: Chapter 28: Effects)
This lesson will teach say what an effect is and build an object pool of slots the game reuses forever, explain why a game avoids asking for new memory inside its loop and what happens when every slot is busy, turn one countdown into a size and a transparency and blend a see-through color, and add a fire blast and a boom with five new lines.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK028/WEEK028.md) to read the lesson and see the code.

## Lesson 519: C from Zero (Mac Edition) Course (Week 29: Chapter 29: Health, score and the HUD)
This lesson will teach say why a game needs risk, feedback and a clear end, give the player health that a touching drone drains per second and add points for each drone destroyed, end the game when health reaches zero and draw a full HUD with a health bar and a centered message, and write a cheat code as a tiny state machine and reset every value with one function.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK029/WEEK029.md) to read the lesson and see the code.

## Lesson 520: C from Zero (Mac Edition) Course (Week 30: Chapter 30: The whole engine)
This lesson will teach draw the module map of all 11 `.c` files and name every field of the one `Game` struct, follow the program from `main` to `game_stop` as a call tree over all 47 functions, read `game.h`, `game.c` and `main.c` line by line and trace one frame in LLDB, and play the level to YOU WIN and list what the engine cannot do yet.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK030/WEEK030.md) to read the lesson and see the code.

## Lesson 521: C from Zero (Mac Edition) Course (Week 31: Chapter 31: Make it yours)
This lesson will teach change a finished game safely in a copy, one small change at a time, use `git` for the first time with `init`, `status`, `diff`, `commit` and `restore` and read a diff, tune the game's numbers and add a drone, a sprint key, a clock and a best time inside the eight-line rule, and add a pause key and a radar and choose where to go next.

-> Click [HERE](https://github.com/mytechnotalent/CFZME/blob/main/WEEK031/WEEK031.md) to read the lesson and see the code.

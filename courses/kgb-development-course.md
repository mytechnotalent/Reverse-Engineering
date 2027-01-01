[⬅ Back to the main index](../README.md)

# kGB Development Course

## Lesson 1278: kGB Development Course (Preamble 0: Setup)
This lesson will teach installing RGBDS, PyBoy and mGBA and using them to build and run the finished kGB, so your tools work before you write a line of your own.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/preamble-00-setup.md) to read the lesson and see the code.

## Lesson 1279: kGB Development Course (Preamble 1: What Is the Game Boy?)
This lesson will teach a working mental picture of the DMG hardware: the SM83 CPU, the PPU, the memory map and the cartridge that kGB runs on.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/preamble-01-what-is-the-game-boy.md) to read the lesson and see the code.

## Lesson 1280: kGB Development Course (Preamble 2: Binary and Hexadecimal)
This lesson will teach reading and writing bits, bytes, nibbles, hexadecimal and twos complement fluently, the number systems every byte in this book uses.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/preamble-02-binary-and-hexadecimal.md) to read the lesson and see the code.

## Lesson 1281: kGB Development Course (Preamble 3: The Sharp SM83 CPU)
This lesson will teach the SM83's registers and flags and how this CPU differs from the Z80 and the Intel 8080 it descends from.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/preamble-03-the-sharp-sm83-cpu.md) to read the lesson and see the code.

## Lesson 1282: kGB Development Course (Preamble 4: The Memory Map)
This lesson will teach every region of the Game Boy's address space -- ROM, VRAM, WRAM, OAM, HRAM and the I/O registers -- and what kGB keeps in each.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/preamble-04-the-memory-map.md) to read the lesson and see the code.

## Lesson 1283: kGB Development Course (Preamble 5: SM83 Assembly Basics)
This lesson will teach loads, arithmetic, the stack, jumps and calls well enough to read every routine in kGB.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/preamble-05-sm83-assembly-basics.md) to read the lesson and see the code.

## Lesson 1284: kGB Development Course (Preamble 6: The RGBDS Toolchain)
This lesson will teach how rgbasm, rgblink and rgbfix turn a pile of .asm files into a bootable cartridge.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/preamble-06-the-rgbds-toolchain.md) to read the lesson and see the code.

## Lesson 1285: kGB Development Course (Preamble 7: Tiles, Sprites and Palettes)
This lesson will teach how the Game Boy draws: 2bpp tiles, the background map, OAM sprites and the palettes that colour them.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/preamble-07-tiles-sprites-and-palettes.md) to read the lesson and see the code.

## Lesson 1286: kGB Development Course (Preamble 8: Interrupts and the Game Loop)
This lesson will teach VBlank, the halt instruction, OAM DMA and the shape of a single frame.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/preamble-08-interrupts-and-the-game-loop.md) to read the lesson and see the code.

## Lesson 1287: kGB Development Course (Preamble 9: The Code Style)
This lesson will teach the strict file-header, Doxygen and naming conventions every kGB source file follows, so your code reads like the rest of the engine.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/preamble-09-the-code-style.md) to read the lesson and see the code.

## Lesson 1288: kGB Development Course (Chapter 1: The Project Skeleton)
This lesson will teach building a source tree, a build script and a Makefile that assemble a complete 32 KiB kGB ROM that boots.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-01-the-project-skeleton.md) to read the lesson and see the code.

## Lesson 1289: kGB Development Course (Chapter 2: hardware.inc)
This lesson will teach writing hardware.inc, giving a readable name to every Game Boy register and bit the engine touches.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-02-hardware-inc.md) to read the lesson and see the code.

## Lesson 1290: kGB Development Course (Chapter 3: constants.inc)
This lesson will teach writing constants.inc, the one file that fixes where every piece of game state lives and what every tuning number is.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-03-constants-inc.md) to read the lesson and see the code.

## Lesson 1291: kGB Development Course (Chapter 4: The Cartridge Header)
This lesson will teach writing header.asm, placing the entry point at $0100, reserving the header region, and installing the VBlank vector.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-04-the-cartridge-header.md) to read the lesson and see the code.

## Lesson 1292: kGB Development Course (Chapter 5: OAM DMA)
This lesson will teach writing oam_dma.asm: a routine that copies a tiny DMA-starting stub into high RAM so sprites can be pushed to the hardware every frame.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-05-oam-dma.md) to read the lesson and see the code.

## Lesson 1293: kGB Development Course (Chapter 6: Reading the Joypad)
This lesson will teach writing input.asm: a routine that strobes the P1 register and builds a single active-high byte of button state in wInput.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-06-reading-the-joypad.md) to read the lesson and see the code.

## Lesson 1294: kGB Development Course (Chapter 7: Random Numbers)
This lesson will teach writing rng.asm: a seeded 16-bit Galois LFSR that advances eight bits per call, giving the enemies their wander while keeping every run perfectly repeatable.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-07-random-numbers.md) to read the lesson and see the code.

## Lesson 1295: kGB Development Course (Chapter 8: Collision Math)
This lesson will teach writing math.asm: Boxes_Overlap, an axis-aligned overlap test that uses no multiply, folds each axis gap to its absolute value, and reports the answer in the carry flag.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-08-collision-math.md) to read the lesson and see the code.

## Lesson 1296: kGB Development Course (Chapter 9: The Level Table)
This lesson will teach writing levels.asm: a ROM data table of enemy spawn positions and Load_Level, the routine that copies the current level's row into the enemy state.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-09-the-level-table.md) to read the lesson and see the code.

## Lesson 1297: kGB Development Course (Chapter 10: Game State)
This lesson will teach writing state.asm: Init_State, the single routine that resets a run to its starting conditions.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-10-game-state.md) to read the lesson and see the code.

## Lesson 1298: kGB Development Course (Chapter 11: The Player)
This lesson will teach writing player.asm: Init_Player, which places the player at its start position, and Update_Player, which moves it one clamped pixel per frame and records which way it faces.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-11-the-player.md) to read the lesson and see the code.

## Lesson 1299: kGB Development Course (Chapter 12: Enemies)
This lesson will teach writing enemy.asm: Update_Enemies, which steps over the enemy slots, and Update_One_Enemy, which gives each living enemy a clamped random-walk step and drains the player's health on contact.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-12-enemies.md) to read the lesson and see the code.

## Lesson 1300: kGB Development Course (Chapter 13: Bullets)
This lesson will teach writing bullet.asm: Fire_Bullet, which spawns a single bullet on a fresh A press, and Update_Bullet, which travels the bullet, culls it off-screen, and defeats the first enemy it strikes.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-13-bullets.md) to read the lesson and see the code.

## Lesson 1301: kGB Development Course (Chapter 14: Win and Lose)
This lesson will teach writing game.asm: the per-frame logic that ends the game when the player dies, advances the level when a room is cleared, and declares victory after the final level.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-14-win-and-lose.md) to read the lesson and see the code.

## Lesson 1302: kGB Development Course (Chapter 15: The Password System)
This lesson will teach writing password.asm: an XOR-and-checksum password that encodes the player's progress, a decoder that validates and restores it, and a round-trip self-test that proves the pair are inverses.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-15-the-password-system.md) to read the lesson and see the code.

## Lesson 1303: kGB Development Course (Chapter 16: The Demo Self-Check)
This lesson will teach writing demo.asm: a scripted run of the real game loop, played with the screen off at boot, folded into a single deterministic digest byte that any change to the game will move.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-16-the-demo-self-check.md) to read the lesson and see the code.

## Lesson 1304: kGB Development Course (Chapter 17: The HUD and Font)
This lesson will teach writing hud.asm: a tiny bitmap font, a routine that prints a byte as three decimal digits, and a heads-up display that draws the level, score and health across the top of the screen.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-17-the-hud-and-font.md) to read the lesson and see the code.

## Lesson 1305: kGB Development Course (Chapter 18: Video)
This lesson will teach writing video.asm: the routines that turn the LCD off and on, program the palettes, wait for VBlank, clear the background, and service the VBlank interrupt that refreshes the sprites.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-18-video.md) to read the lesson and see the code.

## Lesson 1306: kGB Development Course (Chapter 19: Sprites)
This lesson will teach writing oam.asm: a shadow copy of OAM in work RAM, a routine to clear it, and a routine that builds the four sprite entries for the player, the two enemies and the bullet from the live game state each frame.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-19-sprites.md) to read the lesson and see the code.

## Lesson 1307: kGB Development Course (Chapter 20: Tiles)
This lesson will teach writing tiles.asm: the four 8x8 tile graphics the game draws with, and the routine that copies them into video RAM at boot.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-20-tiles.md) to read the lesson and see the code.

## Lesson 1308: kGB Development Course (Chapter 21: main.asm and the Complete Game)
This lesson will teach writing main.asm: the entry point that wires every module together into `Start` and the frame loop, then building and verifying the finished 32 KiB ROM.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/chapter-21-main-asm-and-the-complete-game.md) to read the lesson and see the code.

## Lesson 1309: kGB Development Course (Appendix 1: SM83 Instruction Reference)
This lesson will teach every SM83 instruction kGB actually uses, with the flags it touches and how long it takes.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/appendix-1-sm83-instruction-reference.md) to read the lesson and see the code.

## Lesson 1310: kGB Development Course (Appendix 2: Hardware Register Reference)
This lesson will teach every I/O register kGB touches, bit by bit, and the exact values the finished ROM writes.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/appendix-2-hardware-register-reference.md) to read the lesson and see the code.

## Lesson 1311: kGB Development Course (Appendix 3: The RGBDS Toolchain Reference)
This lesson will teach the rgbasm, rgblink and rgbfix options the book uses to turn `.asm` files into a bootable cartridge.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/appendix-3-the-rgbds-toolchain-reference.md) to read the lesson and see the code.

## Lesson 1312: kGB Development Course (Appendix 4: The Game Boy Memory Map)
This lesson will teach the whole Game Boy address space in one table and exactly where kGB lives in it.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/appendix-4-the-game-boy-memory-map.md) to read the lesson and see the code.

## Lesson 1313: kGB Development Course (Appendix 5: Testing with PyBoy)
This lesson will teach how to drive the ROM headless in PyBoy and read its memory to verify the game behaves exactly as it should.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/appendix-5-testing-with-pyboy.md) to read the lesson and see the code.

## Lesson 1314: kGB Development Course (Appendix 6: Debugging with mGBA)
This lesson will teach using mGBA for interactive debugging: breakpoints through its GDB stub, and reading state through its memory viewer.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/appendix-6-debugging-with-mgba.md) to read the lesson and see the code.

## Lesson 1315: kGB Development Course (Appendix 7: The Code Style)
This lesson will teach the full style guide every kGB source file follows, so your code reads like the rest of the engine.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/appendix-7-the-code-style.md) to read the lesson and see the code.

## Lesson 1316: kGB Development Course (Appendix 8: Troubleshooting)
This lesson will teach the build and runtime problems you are most likely to hit, with the cause and the fix for each.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/appendix-8-troubleshooting.md) to read the lesson and see the code.

## Lesson 1317: kGB Development Course (Appendix 9: Glossary)
This lesson will teach the terms used throughout the book, each tied to where it shows up in kGB.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/appendix-9-glossary.md) to read the lesson and see the code.

## Lesson 1318: kGB Development Course (Appendix 10: Sources)
This lesson will teach the references this book is built on, so you can check any claim at its source.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Development/blob/main/CHAPTERS/appendix-10-sources.md) to read the lesson and see the code.

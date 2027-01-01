[⬅ Back to the main index](../README.md)

# kGB Hacking Course

## Lesson 1319: kGB Hacking Course (Preamble 0: Setup)
This lesson will teach installing RGBDS, PyBoy and mGBA and building a fresh kgb.gb plus its symbol map, ready to analyse.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/preamble-00-setup.md) to read the lesson and see the code.

## Lesson 1320: kGB Hacking Course (Preamble 1: What Is the Game Boy?)
This lesson will teach the DMG hardware you are about to reverse: the SM83 CPU that runs the code, the PPU that draws the screen, and the memory map that ties them together.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/preamble-01-what-is-the-game-boy.md) to read the lesson and see the code.

## Lesson 1321: kGB Hacking Course (Preamble 2: Binary and Hexadecimal)
This lesson will teach read the raw bytes of a ROM fluently: bits, bytes, hexadecimal, and the twos-complement trick that lets one byte hold a negative number.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/preamble-02-binary-and-hexadecimal.md) to read the lesson and see the code.

## Lesson 1322: kGB Hacking Course (Preamble 3: The Sharp SM83 CPU)
This lesson will teach the registers and flags of the SM83 by name, so you can trace what every kGB routine does to them.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/preamble-03-the-sharp-sm83-cpu.md) to read the lesson and see the code.

## Lesson 1323: kGB Hacking Course (Preamble 4: The Memory Map)
This lesson will teach where code, graphics and game state live in the DMG's address space, so that any address you meet in kGB tells you immediately what kind of thing it is.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/preamble-04-the-memory-map.md) to read the lesson and see the code.

## Lesson 1324: kGB Hacking Course (Preamble 5: Reading SM83 Assembly)
This lesson will teach the handful of patterns that make up almost all SM83 code: loads, arithmetic, loops, calls and table lookups.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/preamble-05-reading-sm83-assembly.md) to read the lesson and see the code.

## Lesson 1325: kGB Hacking Course (Preamble 6: The ROM File and the Cartridge Header)
This lesson will teach the 32 KiB file on disk, the header that sits at $0100, and the single fact that makes kGB so easy to patch: on this cartridge, file offset equals address.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/preamble-06-the-rom-file-and-the-cartridge-header.md) to read the lesson and see the code.

## Lesson 1326: kGB Hacking Course (Preamble 7: Static vs Dynamic Analysis)
This lesson will teach the two ways to study a ROM: reading its code at rest and watching it run, and which to reach for when.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/preamble-07-static-vs-dynamic-analysis.md) to read the lesson and see the code.

## Lesson 1327: kGB Hacking Course (Preamble 8: The Code Style You Will See)
This lesson will teach the structure and naming of the kGB code, so its patterns jump out at you instead of hiding.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/preamble-08-the-code-style-you-will-see.md) to read the lesson and see the code.

## Lesson 1328: kGB Hacking Course (Preamble 9: Your Toolkit: PyBoy and mGBA)
This lesson will teach script PyBoy to probe memory and drive mGBA to break on live code, the two tools you will use for every dynamic check in this book.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/preamble-09-your-toolkit-pyboy-and-mgba.md) to read the lesson and see the code.

## Lesson 1329: kGB Hacking Course (Chapter 1: First Contact: Loading the ROM)
This lesson will teach open kgb.gb, confirm its exact size and checksums, and take your first disciplined look at the bytes.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-01-first-contact-loading-the-rom.md) to read the lesson and see the code.

## Lesson 1330: kGB Hacking Course (Chapter 2: The Header and the Entry Point)
This lesson will teach follow the jump at `$0100` into Start and read the boot sequence instruction by instruction.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-02-the-header-and-the-entry-point.md) to read the lesson and see the code.

## Lesson 1331: kGB Hacking Course (Chapter 3: Mapping WRAM)
This lesson will teach watch the running game and build the `$C0xx` variable map from scratch, naming each byte of live state.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-03-mapping-wram.md) to read the lesson and see the code.

## Lesson 1332: kGB Hacking Course (Chapter 4: Finding the Game Loop)
This lesson will teach locate the main loop, recognise its `halt`, and name every per-frame update call in order.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-04-finding-the-game-loop.md) to read the lesson and see the code.

## Lesson 1333: kGB Hacking Course (Chapter 5: The Joypad Handler)
This lesson will teach reverse how raw `P1` reads become the single active-high input byte the rest of the game trusts.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-05-the-joypad-handler.md) to read the lesson and see the code.

## Lesson 1334: kGB Hacking Course (Chapter 6: The RNG)
This lesson will teach recognise kGB's random-number generator for what it really is, recover its seed, and predict its sequence.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-06-the-rng.md) to read the lesson and see the code.

## Lesson 1335: kGB Hacking Course (Chapter 7: Collision Detection)
This lesson will teach read kGB's box-overlap test, find the hit-range constant, and locate it in the ROM.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-07-collision-detection.md) to read the lesson and see the code.

## Lesson 1336: kGB Hacking Course (Chapter 8: The Level Table)
This lesson will teach locating kGB's enemy spawn table in ROM and decoding its layout byte for byte.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-08-the-level-table.md) to read the lesson and see the code.

## Lesson 1337: kGB Hacking Course (Chapter 9: State Initialization)
This lesson will teach tracing the single routine that resets a kGB run and seeing exactly how the starting health, score, level and RNG are set.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-09-state-initialization.md) to read the lesson and see the code.

## Lesson 1338: kGB Hacking Course (Chapter 10: Player Movement)
This lesson will teach reversing kGB's one-pixel-per-frame movement, its playfield clamp and the facing it records on every step.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-10-player-movement.md) to read the lesson and see the code.

## Lesson 1339: kGB Hacking Course (Chapter 11: Enemy AI)
This lesson will teach reversing the enemies' random walk and the contact damage they deal, and proving that their jitter drives the deterministic demo.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-11-enemy-ai.md) to read the lesson and see the code.

## Lesson 1340: kGB Hacking Course (Chapter 12: Bullets and Scoring)
This lesson will teach reversing how the A button spawns a bullet, how that bullet travels, and how a hit turns into a point.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-12-bullets-and-scoring.md) to read the lesson and see the code.

## Lesson 1341: kGB Hacking Course (Chapter 13: Win and Lose Logic)
This lesson will teach finding kGB's single game-mode variable and the exact conditions that flip it to won or lost.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-13-win-and-lose-logic.md) to read the lesson and see the code.

## Lesson 1342: kGB Hacking Course (Chapter 14: Cracking the Password System)
This lesson will teach recovering kGB's four password keys, its encode formula and its checksum straight from the code, and confirming them against the live password the ROM builds at boot.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-14-cracking-the-password-system.md) to read the lesson and see the code.

## Lesson 1343: kGB Hacking Course (Chapter 15: Forging a Valid Password)
This lesson will teach building a password the ROM has never seen and proving that its own `Check_Password` routine accepts it and decodes it to the progress you chose.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-15-forging-a-valid-password.md) to read the lesson and see the code.

## Lesson 1344: kGB Hacking Course (Chapter 16: The Demo Self-Check as a Measurement Tool)
This lesson will teach the one-byte digest kGB computes at boot, and use it as an oscilloscope: a single number that moves whenever a patch changes how the game actually runs.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-16-the-demo-self-check-as-a-measurement-tool.md) to read the lesson and see the code.

## Lesson 1345: kGB Hacking Course (Chapter 17: Patch: Infinite Health)
This lesson will teach finding the single instruction that drains the player's health, patching it out, and proving god mode with a live contact test.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-17-patch-infinite-health.md) to read the lesson and see the code.

## Lesson 1346: kGB Hacking Course (Chapter 18: Patch: Rewriting the Level Table)
This lesson will teach moving kGB's enemies to new spawn points by editing raw ROM bytes, and watching the demo digest jump to confirm your edit reached the simulation.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-18-patch-rewriting-the-level-table.md) to read the lesson and see the code.

## Lesson 1347: kGB Hacking Course (Chapter 19: The HUD, Font and On-Screen Text)
This lesson will teach how kGB turns three numbers into the "L1 S000 H100" bar across the top of the screen: where the font lives, how glyphs map to tile indices, and how a byte is split into decimal digits.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-19-the-hud-font-and-on-screen-text.md) to read the lesson and see the code.

## Lesson 1348: kGB Hacking Course (Chapter 20: A Complete Map of kGB)
This lesson will teach holding every finding from this book in one place: an annotated map of the 32 KiB ROM, its work RAM, its golden values and the exact offsets you patched.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/chapter-20-a-complete-map-of-kgb.md) to read the lesson and see the code.

## Lesson 1349: kGB Hacking Course (Appendix 1: SM83 Instruction Reference)
This lesson will teach every SM83 instruction kGB executes, and knowing what each one does to the flags and how long it takes.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/appendix-1-sm83-instruction-reference.md) to read the lesson and see the code.

## Lesson 1350: kGB Hacking Course (Appendix 2: Hardware Register Reference)
This lesson will teach every I/O register kGB touches, what each bit means, and the exact values the ROM leaves behind after boot.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/appendix-2-hardware-register-reference.md) to read the lesson and see the code.

## Lesson 1351: kGB Hacking Course (Appendix 3: The RGBDS Toolchain Reference)
This lesson will teach rebuild kGB from source and patch the finished ROM, using the same three RGBDS tools that produced it.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/appendix-3-the-rgbds-toolchain-reference.md) to read the lesson and see the code.

## Lesson 1352: kGB Hacking Course (Appendix 4: The Game Boy Memory Map)
This lesson will teach place any address kGB uses into the Game Boy's sixteen-bit memory map and know what lives there.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/appendix-4-the-game-boy-memory-map.md) to read the lesson and see the code.

## Lesson 1353: kGB Hacking Course (Appendix 5: Analysis with PyBoy)
This lesson will teach script PyBoy to boot kGB headless, read its memory, and run automated experiments that confirm or kill a hypothesis.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/appendix-5-analysis-with-pyboy.md) to read the lesson and see the code.

## Lesson 1354: kGB Hacking Course (Appendix 6: Debugging with mGBA)
This lesson will teach set breakpoints, watch memory live, and single-step kGB in mGBA, so you can watch a routine run instead of only reasoning about it.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/appendix-6-debugging-with-mgba.md) to read the lesson and see the code.

## Lesson 1355: kGB Hacking Course (Appendix 7: The Code Style)
This lesson will teach reading kGB's source the way its author wrote it, so the disassembly's structure, names and comments work for you instead of against you.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/appendix-7-the-code-style.md) to read the lesson and see the code.

## Lesson 1356: kGB Hacking Course (Appendix 8: Troubleshooting)
This lesson will teach the common build, patch and analysis failures and know the one fix each one needs.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/appendix-8-troubleshooting.md) to read the lesson and see the code.

## Lesson 1357: kGB Hacking Course (Appendix 9: Glossary)
This lesson will teach a one-stop reference for every term the book uses, each defined as it applies to kGB.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/appendix-9-glossary.md) to read the lesson and see the code.

## Lesson 1358: kGB Hacking Course (Appendix 10: Sources)
This lesson will teach every reference this book is built on and when to reach for each one.

-> Click [HERE](https://github.com/mytechnotalent/kGB-Hacking/blob/main/CHAPTERS/appendix-10-sources.md) to read the lesson and see the code.

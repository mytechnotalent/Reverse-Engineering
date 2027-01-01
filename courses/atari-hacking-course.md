[⬅ Back to the main index](../README.md)

# Atari Hacking Course

## Lesson 717: Atari Hacking Course (Setup: Install Ghidra, Stella, and Python)
This lesson will teach install and verify the tools, confirm the reference ROM, and run the book's first verification.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/preamble-00-setup.md) to read the lesson and see the code.

## Lesson 718: Atari Hacking Course (Preamble 1: What Is an Atari 2600?)
This lesson will teach know the three chips and the address space well enough to read a disassembly without guessing.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/preamble-01-what-is-a-2600.md) to read the lesson and see the code.

## Lesson 719: Atari Hacking Course (Preamble 2: The 6507)
This lesson will teach read 6502 machine code in a disassembler and know what each field of a listing means.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/preamble-02-the-6507.md) to read the lesson and see the code.

## Lesson 720: Atari Hacking Course (Preamble 3: The TIA and RIOT)
This lesson will teach recognize the hardware registers that appear in SimpleInvaders' disassembly and know what each access tells you about the code.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/preamble-03-the-tia-and-riot.md) to read the lesson and see the code.

## Lesson 721: Atari Hacking Course (Preamble 4: The ROM Image)
This lesson will teach treat a `.bin` file as an address space, not a mystery, and never patch the wrong byte.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/preamble-04-the-rom-image.md) to read the lesson and see the code.

## Lesson 722: Atari Hacking Course (Preamble 5: Ghidra)
This lesson will teach import the ROM into Ghidra, disassemble it as 6502, name what you find, and export the result from the command line.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/preamble-05-ghidra.md) to read the lesson and see the code.

## Lesson 723: Atari Hacking Course (Preamble 6: Stella)
This lesson will teach use Stella's debugger to test every static claim against the running machine.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/preamble-06-stella.md) to read the lesson and see the code.

## Lesson 724: Atari Hacking Course (Preamble 7: The Reverse-Engineering Method)
This lesson will teach turn "I think this routine does X" into evidence you can show another person.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/preamble-07-reverse-engineering-method.md) to read the lesson and see the code.

## Lesson 725: Atari Hacking Course (Preamble 8: Patching Discipline)
This lesson will teach make every hack small, checked, and reproducible.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/preamble-08-patching-discipline.md) to read the lesson and see the code.

## Lesson 726: Atari Hacking Course (Preamble 9: The Tools of the Book)
This lesson will teach know where everything lives and how to rebuild every artifact.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/preamble-09-tools-of-the-book.md) to read the lesson and see the code.

## Lesson 727: Atari Hacking Course (Chapter 1: First Look at the ROM)
This lesson will teach open the unknown 4K image, find its entry point, draw the first map of code and data, and import it into Ghidra.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-01-first-look.md) to read the lesson and see the code.

## Lesson 728: Atari Hacking Course (Chapter 2: The Frame)
This lesson will teach recover the five routines that own the 262-line frame and prove the boundary between them from the machine code.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-02-the-frame.md) to read the lesson and see the code.

## Lesson 729: Atari Hacking Course (Chapter 3: Naming the Routines)
This lesson will teach recover all 28 functions, give each a defensible name, and apply the labels inside Ghidra.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-03-naming-the-routines.md) to read the lesson and see the code.

## Lesson 730: Atari Hacking Course (Chapter 4: The RAM Map)
This lesson will teach map every variable SimpleInvaders keeps in `$80-$F4` from instruction operands alone, and prove where the stack can live safely.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-04-the-ram-map.md) to read the lesson and see the code.

## Lesson 731: Atari Hacking Course (Chapter 5: The Code/Data Boundary)
This lesson will teach separate data from code at `$F6FC` and identify every table, sprite record, pointer, and pad byte in the cartridge.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-05-the-code-data-boundary.md) to read the lesson and see the code.

## Lesson 732: Atari Hacking Course (Chapter 6: The Player Path)
This lesson will teach read the input, movement, shot, and scoring routines from the disassembly and connect each instruction to a variable in the RAM map.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-06-the-player-path.md) to read the lesson and see the code.

## Lesson 733: Atari Hacking Course (Chapter 7: The Enemy and Game State Path)
This lesson will teach recover the game state machine, the random generator, the enemy spawn and movement, the bomb, the lives mechanic, and the sound timers.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-07-the-enemy-and-game-state-path.md) to read the lesson and see the code.

## Lesson 734: Atari Hacking Course (Chapter 8: The Screen Path)
This lesson will teach read the routines that turn state into a picture: vertical blank preparation, sprite selection, HUD preparation, object positioning, and the visible kernel.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-08-the-screen-path.md) to read the lesson and see the code.

## Lesson 735: Atari Hacking Course (Chapter 9: The Recovered Analysis)
This lesson will teach make the whole recovery reproducible from the command line, understand every output the recovery script writes, and prepare the symbol file that Stella and the patch chapters will use.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-09-the-recovered-analysis.md) to read the lesson and see the code.

## Lesson 736: Atari Hacking Course (Chapter 10: Hack 01: Infinite Lives)
This lesson will teach find the single instruction that removes a life, erase it safely, and prove the new behavior in Stella.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-10-hack-01-infinite-lives.md) to read the lesson and see the code.

## Lesson 737: Atari Hacking Course (Chapter 11: Hack 02: Invincible)
This lesson will teach stop the bomb collision call instead of stopping the life decrement, and understand the difference between the two hacks.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-11-hack-02-invincible.md) to read the lesson and see the code.

## Lesson 738: Atari Hacking Course (Chapter 12: Hack 03: One-Life Run)
This lesson will teach change a single immediate byte in `Initialize`, prove the HUD handles it, and learn why values above three do not.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-12-hack-03-one-life-run.md) to read the lesson and see the code.

## Lesson 739: Atari Hacking Course (Chapter 13: Hack 04: Auto-Fire)
This lesson will teach erase the fire-button test in `UpdateFire` so the ship fires whenever the shot slot is free.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-13-hack-04-auto-fire.md) to read the lesson and see the code.

## Lesson 740: Atari Hacking Course (Chapter 14: Hack 05: Laser Shield)
This lesson will teach remove both gates in `UpdateFire` and understand the resulting pinned shot as a shield near the ship.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-14-hack-05-laser-shield.md) to read the lesson and see the code.

## Lesson 741: Atari Hacking Course (Chapter 15: Hack 06: Hyper Shot)
This lesson will teach make the shot climb 8 rows per frame instead of 3, and adjust the top-row guard so the faster step never underflows.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-15-hack-06-hyper-shot.md) to read the lesson and see the code.

## Lesson 742: Atari Hacking Course (Chapter 16: Hack 07: Sniper Shot)
This lesson will teach widen the horizontal hit test in `CheckEnemyHit` from ten pixels to the full 8-bit range, leaving only the vertical window in charge of hits.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-16-hack-07-sniper-shot.md) to read the lesson and see the code.

## Lesson 743: Atari Hacking Course (Chapter 17: Hack 08: Score x10)
This lesson will teach change the one BCD add that scores a kill so each hit awards ten points instead of one.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-17-hack-08-score-x10.md) to read the lesson and see the code.

## Lesson 744: Atari Hacking Course (Chapter 18: Hack 09: Frozen Enemies)
This lesson will teach remove the per-frame enemy update call and document every consequence of skipping a whole routine.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-18-hack-09-frozen-enemies.md) to read the lesson and see the code.

## Lesson 745: Atari Hacking Course (Chapter 19: Hack 10: No Bombs)
This lesson will teach keep the enemies moving but stop them from ever releasing a bomb, by editing the bomb-drop branch instead of the whole update.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-19-hack-10-no-bombs.md) to read the lesson and see the code.

## Lesson 746: Atari Hacking Course (Chapter 20: Hack 11: Blue Ship)
This lesson will teach make your first data patch: change the player ship color byte in its 9-byte sprite record and understand the NTSC color encoding.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-20-hack-11-blue-ship.md) to read the lesson and see the code.

## Lesson 747: Atari Hacking Course (Chapter 21: Hack 12: Neon Arena)
This lesson will teach edit the level table to build a new arena with a blue background, a cyan line, a green grid, and an orange ground.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-21-hack-12-neon-arena.md) to read the lesson and see the code.

## Lesson 748: Atari Hacking Course (Chapter 22: Capstone: The Deluxe Edition)
This lesson will teach compose the individual hacks into a final Deluxe ROM, rebuild every hack from the reference binary, and close the book with a verification checklist.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/chapter-22-capstone-deluxe.md) to read the lesson and see the code.

## Lesson 749: Atari Hacking Course (Appendix 01: Ghidra Reference)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/appendix-01-ghidra-reference.md) to read the lesson and see the code.

## Lesson 750: Atari Hacking Course (Appendix 02: Stella Reference)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/appendix-02-stella-reference.md) to read the lesson and see the code.

## Lesson 751: Atari Hacking Course (Appendix 03: The Function Map)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/appendix-03-function-map.md) to read the lesson and see the code.

## Lesson 752: Atari Hacking Course (Appendix 04: The RAM Map)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/appendix-04-ram-map.md) to read the lesson and see the code.

## Lesson 753: Atari Hacking Course (Appendix 05: The Data Map)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/appendix-05-data-map.md) to read the lesson and see the code.

## Lesson 754: Atari Hacking Course (Appendix 06: Undocumented Opcodes)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/appendix-06-undocumented-opcodes.md) to read the lesson and see the code.

## Lesson 755: Atari Hacking Course (Appendix 07: Patch Reference)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/appendix-07-patch-reference.md) to read the lesson and see the code.

## Lesson 756: Atari Hacking Course (Appendix 08: Opcode Cheat Sheet)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/appendix-08-opcode-cheat-sheet.md) to read the lesson and see the code.

## Lesson 757: Atari Hacking Course (Appendix 09: Glossary)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/appendix-09-glossary.md) to read the lesson and see the code.

## Lesson 758: Atari Hacking Course (Appendix 10: Sources)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/appendix-10-sources.md) to read the lesson and see the code.

## Lesson 759: Atari Hacking Course (Appendix 11: Troubleshooting)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Hacking/blob/main/CHAPTERS/appendix-11-troubleshooting.md) to read the lesson and see the code.

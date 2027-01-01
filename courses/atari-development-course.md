[⬅ Back to the main index](../README.md)

# Atari Development Course

## Lesson 628: Atari Development Course (Setup: Build Your Atari 2600 Lab)
This lesson will teach installing and verifying DASM, Stella, and Make, then building the first ROM.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-00-setup.md) to read the lesson and see the code.

## Lesson 629: Atari Development Course (Preamble 1: What Is an Atari 2600?)
This lesson will teach understand the three chips inside the console, the 4K memory map, and why the 2600 has no frame buffer.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-01-what-is-a-2600.md) to read the lesson and see the code.

## Lesson 630: Atari Development Course (Preamble 2: The 6507 CPU)
This lesson will teach know the registers, flags, addressing modes, and cycle counts of the 6507 well enough to read any line of 6502 assembly in this book.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-02-the-6507-cpu.md) to read the lesson and see the code.

## Lesson 631: Atari Development Course (Preamble 3: The 6532 RIOT)
This lesson will teach know the 6532's three gifts - 128 bytes of RAM, the interval timer, and the switch ports - well enough to read every `TIM64T` and `SWCHA` in the game.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-03-the-6532-riot.md) to read the lesson and see the code.

## Lesson 632: Atari Development Course (Preamble 4: The TIA)
This lesson will teach know the TIA's objects - playfield, players, missiles, ball - and its senses - color, collision, sound, input - as the one chip that turns registers into a picture.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-04-the-tia.md) to read the lesson and see the code.

## Lesson 633: Atari Development Course (Preamble 5: Binary and Hexadecimal)
This lesson will teach read and write bits, bytes, binary, and hexadecimal fluently - the 2600's only two languages for numbers.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-05-binary-and-hexadecimal.md) to read the lesson and see the code.

## Lesson 634: Atari Development Course (Preamble 6: The Memory Map)
This lesson will teach know the 2600's 8K address space - what lives at every address the game touches, and why the TIA's registers repeat.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-06-the-memory-map.md) to read the lesson and see the code.

## Lesson 635: Atari Development Course (Preamble 7: The TV Signal)
This lesson will teach know the NTSC picture's arithmetic - 228 clocks, 76 cycles, 262 lines - and where VSYNC, VBLANK, the picture, and overscan fall in it.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-07-the-tv-signal.md) to read the lesson and see the code.

## Lesson 636: Atari Development Course (Preamble 8: DASM)
This lesson will teach know the assembler the whole book builds with - its directives, labels, and the way a source file becomes a 4K cartridge.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-08-dasm.md) to read the lesson and see the code.

## Lesson 637: Atari Development Course (Preamble 9: The Template)
This lesson will teach know the standard 2600 starting file - `processor 6502`, `vcs.h`, `macro.h`, and `CLEAN_START` - that every example ROM in the book begins from.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-09-the-template.md) to read the lesson and see the code.

## Lesson 638: Atari Development Course (Preamble 10: The Frame Loop)
This lesson will teach know the game's outermost loop - `NextFrame` - and the four regions it drives, line by line.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-10-the-frame-loop.md) to read the lesson and see the code.

## Lesson 639: Atari Development Course (Preamble 11: WSYNC)
This lesson will teach know the one register that gives the CPU a clock - what writing `WSYNC` does, when the CPU wakes, and how the 76-cycle budget follows.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-11-wsync.md) to read the lesson and see the code.

## Lesson 640: Atari Development Course (Preamble 12: The Kernel)
This lesson will teach know what a kernel is, why the 2600 demands one, and the two-line habit that makes the game's kernel possible.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-12-the-kernel.md) to read the lesson and see the code.

## Lesson 641: Atari Development Course (Preamble 13: Stella)
This lesson will teach know the emulator the whole book runs on - launching a ROM, the debugger, and the way this book proves its timing claims.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-13-stella.md) to read the lesson and see the code.

## Lesson 642: Atari Development Course (Preamble 14: Color)
This lesson will teach know the TIA's color byte - 16 hues, 8 luminances, 128 colors - and the four registers that spend it.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-14-color.md) to read the lesson and see the code.

## Lesson 643: Atari Development Course (Preamble 15: Playfield Basics)
This lesson will teach know the playfield - its three pattern registers, its 20 bits, and the CTRLPF switches that shape it.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-15-playfield-basics.md) to read the lesson and see the code.

## Lesson 644: Atari Development Course (Preamble 16: Player Basics)
This lesson will teach know the player objects - `GRP0` and `GRP1` - how their eight bits become eight pixels, and how color, size, and copies shape them.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-16-player-basics.md) to read the lesson and see the code.

## Lesson 645: Atari Development Course (Preamble 17: Missiles and the Ball)
This lesson will teach know the TIA's one-bit objects - the two missiles and the ball - and the width and color rules the game's shot and bomb follow.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-17-missiles-and-the-ball.md) to read the lesson and see the code.

## Lesson 646: Atari Development Course (Preamble 18: Horizontal Positioning)
This lesson will teach know how a 2600 object lands at a column - the reset strobes, the fine-motion registers, and the `HMOVE` that applies them.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-18-horizontal-positioning.md) to read the lesson and see the code.

## Lesson 647: Atari Development Course (Preamble 19: Collisions)
This lesson will teach know the TIA's fifteen collision latches, how they are read, and why the game tests coordinates instead.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-19-collisions.md) to read the lesson and see the code.

## Lesson 648: Atari Development Course (Preamble 20: Sound)
This lesson will teach know the TIA's two audio circuits - the three registers that drive each, and how the game's four sounds are configured.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-20-sound.md) to read the lesson and see the code.

## Lesson 649: Atari Development Course (Preamble 21: Input)
This lesson will teach know the console's two input paths - the joysticks through `SWCHA`, the buttons through `INPT4`/`INPT5` - and the one byte the game condenses them into.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-21-input.md) to read the lesson and see the code.

## Lesson 650: Atari Development Course (Preamble 22: The Timer)
This lesson will teach know the RIOT's interval timer - the four scales, the read-back, and the two windows the game frames its picture with.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-22-the-timer.md) to read the lesson and see the code.

## Lesson 651: Atari Development Course (Preamble 23: The Stack)
This lesson will teach know the 6502's stack - how `JSR` and `RTS` use it, what a push costs, and where it lives on the 2600.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-23-the-stack.md) to read the lesson and see the code.

## Lesson 652: Atari Development Course (Preamble 24: Branches)
This lesson will teach know all eight branch instructions, which flags each tests, and what a taken branch costs in the kernel.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-24-branches.md) to read the lesson and see the code.

## Lesson 653: Atari Development Course (Preamble 25: Arithmetic)
This lesson will teach know the 6502's arithmetic - `ADC` and `SBC`, the carry and borrow, the counters, and the decimal mode that runs the score.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-25-arithmetic.md) to read the lesson and see the code.

## Lesson 654: Atari Development Course (Preamble 26: Logic)
This lesson will teach know the 6502's bit logic - `AND`, `ORA`, `EOR`, and `BIT` - the four tools behind every mask, merge, and toggle in the game.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-26-logic.md) to read the lesson and see the code.

## Lesson 655: Atari Development Course (Preamble 27: Shifts and Rotates)
This lesson will teach know the 6502's four bit-movers - `ASL`, `LSR`, `ROL`, `ROR` - and the game's three shift-powered tricks.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-27-shifts-and-rotates.md) to read the lesson and see the code.

## Lesson 656: Atari Development Course (Preamble 28: Indexed Addressing)
This lesson will teach know the 6502's indexed forms - `n,X`, `n,Y`, and `(n),Y` - and why the kernel's sprite reads use the indirect one.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-28-indexed-addressing.md) to read the lesson and see the code.

## Lesson 657: Atari Development Course (Preamble 29: Tables)
This lesson will teach know the 2600's favorite data structure - the lookup table - and the three table families the game's data is made of.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-29-tables.md) to read the lesson and see the code.

## Lesson 658: Atari Development Course (Preamble 30: Macros)
This lesson will teach know what a DASM macro is, which ones the game uses, and how to read a macro call as the instructions it expands into.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-30-macros.md) to read the lesson and see the code.

## Lesson 659: Atari Development Course (Preamble 31: The Build)
This lesson will teach know the build the whole book repeats - the Makefile, the symbol dump, the ROM size, and the verification loop.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-31-the-build.md) to read the lesson and see the code.

## Lesson 660: Atari Development Course (Preamble 32: Checkpoint: First ROM)
This lesson will teach prove the foundations in one act - build the book's first ROM and confirm it is a complete, 262-line frame.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/preamble-32-checkpoint-first-rom.md) to read the lesson and see the code.

## Lesson 661: Atari Development Course (Chapter 1: Your First ROM)
This lesson will teach build a complete, 262-line Atari 2600 ROM that fills the screen with one solid color.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-01-first-rom.md) to read the lesson and see the code.

## Lesson 662: Atari Development Course (Chapter 2: The Frame)
This lesson will teach prove that you control the frame by changing the background color halfway down the screen.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-02-the-frame.md) to read the lesson and see the code.

## Lesson 663: Atari Development Course (Chapter 3: The Playfield)
This lesson will teach draw the first piece of the picture - a green stripe on the blue background - using the 20-bit playfield register.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-03-playfield.md) to read the lesson and see the code.

## Lesson 664: Atari Development Course (Chapter 4: CTRLPF)
This lesson will teach control the playfield's five switches - reflect, score mode, priority, and ball size - and use score mode to color each half of the screen differently.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-04-ctrlf.md) to read the lesson and see the code.

## Lesson 665: Atari Development Course (Chapter 5: The First Sprite)
This lesson will teach draw the first player sprite - a four-pixel block - and understand why it appears where it does.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-05-first-sprite.md) to read the lesson and see the code.

## Lesson 666: Atari Development Course (Chapter 6: RESP0)
This lesson will teach put the sprite exactly where you want it, using the player's position counter and the `RESP0` reset strobe.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-06-resp0.md) to read the lesson and see the code.

## Lesson 667: Atari Development Course (Chapter 7: HMP0 and HMOVE)
This lesson will teach move the sprite three pixels left of its coarse position, using the horizontal motion register and the `HMOVE` strobe.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-07-hmp0-hmove.md) to read the lesson and see the code.

## Lesson 668: Atari Development Course (Chapter 8: SetObjectXPos)
This lesson will teach replace the hand-rolled positioning with the game's real routine - `SetObjectXPos` - which turns any X position into a coarse reset plus a fine motion value.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-08-setobjectxpos.md) to read the lesson and see the code.

## Lesson 669: Atari Development Course (Chapter 9: The Two-Line Habit)
This lesson will teach update the TIA every two scanlines instead of every line, and add the game's first RAM variable to make it possible.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-09-two-line-habit.md) to read the lesson and see the code.

## Lesson 670: Atari Development Course (Chapter 10: VDELP0)
This lesson will teach recover single-line vertical motion with the vertical delay register, using the game's real ship graphic drawn row by row.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-10-vdelp0.md) to read the lesson and see the code.

## Lesson 671: Atari Development Course (Chapter 11: NUSIZ0)
This lesson will teach draw three copies of the ship per scanline, using the number-size register `NUSIZ0`.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-11-nusiz0.md) to read the lesson and see the code.

## Lesson 672: Atari Development Course (Chapter 12: The HUD Idea)
This lesson will teach reserve the top of the screen for a HUD and draw the lives bars on its right side, using the playfield.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-12-hud-idea.md) to read the lesson and see the code.

## Lesson 673: Atari Development Course (Chapter 13: DrawHudLine)
This lesson will teach replace the simplified HUD with the game's real pieces - the precomputed HUD arrays, `PrepareHud`, and `DrawHudLine` verbatim.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-13-drawhudline.md) to read the lesson and see the code.

## Lesson 674: Atari Development Course (Chapter 14: The Digits Table)
This lesson will teach draw the score on the left half of the HUD, using the game's digit table and BCD score bytes.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-14-digits-table.md) to read the lesson and see the code.

## Lesson 675: Atari Development Course (Chapter 15: Rev4)
This lesson will teach draw the hundreds digit with `PF0`, and learn why it needs its own bit-reversal table.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-15-rev4.md) to read the lesson and see the code.

## Lesson 676: Atari Development Course (Chapter 16: PrepareHud)
This lesson will teach assemble the complete `PrepareHud` routine, verbatim from the finished game, and trace the whole HUD pipeline from score bytes to screen.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-16-preparehud.md) to read the lesson and see the code.

## Lesson 677: Atari Development Course (Chapter 17: The Playfield Bands)
This lesson will teach replace the hardcoded stripe with the game's data-driven playfield: bands of pattern and color, loaded through a level pointer.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-17-playfield-bands.md) to read the lesson and see the code.

## Lesson 678: Atari Development Course (Chapter 18: The Band Loop)
This lesson will teach draw every band in the kernel - each for its row count, with its own pattern and color - using the game's band state machine.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-18-band-loop.md) to read the lesson and see the code.

## Lesson 679: Atari Development Course (Chapter 19: The Player Window)
This lesson will teach draw the ship only inside its own eight-row window, using a pointer to the sprite data and the game's row test.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-19-player-window.md) to read the lesson and see the code.

## Lesson 680: Atari Development Course (Chapter 20: The Enemy Sprite)
This lesson will teach draw the enemy with `GRP1`, using the enemy's own row window and pointer, so both players appear on screen at once.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-20-enemy-sprite.md) to read the lesson and see the code.

## Lesson 681: Atari Development Course (Chapter 21: SelectSprites)
This lesson will teach build the game's real `SelectSprites` routine, which picks the ship, the explosion frames, or a blank for each player every frame.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-21-selectsprites.md) to read the lesson and see the code.

## Lesson 682: Atari Development Course (Chapter 22: The Shot)
This lesson will teach draw the player's missile and move it up the screen three rows per frame with the game's `UpdateShot` routine.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-22-the-shot.md) to read the lesson and see the code.

## Lesson 683: Atari Development Course (Chapter 23: The Fire Button)
This lesson will teach read the fire button and launch the shot on demand with the game's `ReadInput` and `UpdateFire` routines.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-23-the-fire-button.md) to read the lesson and see the code.

## Lesson 684: Atari Development Course (Chapter 24: The Joystick)
This lesson will teach move the ship left and right with the joystick using the game's `UpdatePlayer` routine.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-24-the-joystick.md) to read the lesson and see the code.

## Lesson 685: Atari Development Course (Chapter 25: The Enemy Position)
This lesson will teach give the enemy its own horizontal position, placed by the vertical blank through `SetObjectXPos`.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-25-the-enemy-position.md) to read the lesson and see the code.

## Lesson 686: Atari Development Course (Chapter 26: UpdateRandom)
This lesson will teach build the game's random generator - an 8-bit linear-feedback shift register that steps once per frame.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-26-updaterandom.md) to read the lesson and see the code.

## Lesson 687: Atari Development Course (Chapter 27: The 84 Enemy Types)
This lesson will teach replace the single enemy sprite with the game's table of 84 enemy types and select one by its index.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-27-the-84-enemy-types.md) to read the lesson and see the code.

## Lesson 688: Atari Development Course (Chapter 28: SpawnEnemy)
This lesson will teach spawn the enemy at a computed position with a computed type, using the game's `SpawnEnemy` and `SpawnWave` routines.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-28-spawnenemy.md) to read the lesson and see the code.

## Lesson 689: Atari Development Course (Chapter 29: CheckEnemyHit)
This lesson will teach detect a shot hit with a distance test, score it in BCD, blow up the enemy, and spawn the next one.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-29-checkenemyhit.md) to read the lesson and see the code.

## Lesson 690: Atari Development Course (Chapter 30: UpdateEnemies)
This lesson will teach make the enemy move - weaving across the screen, dropping bombs, and exploding when it reaches the ground.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-30-updateenemies.md) to read the lesson and see the code.

## Lesson 691: Atari Development Course (Chapter 31: The Bomb)
This lesson will teach draw and move the enemy's bomb, and let it kill the player - explosion, life lost, respawn.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-31-the-bomb.md) to read the lesson and see the code.

## Lesson 692: Atari Development Course (Chapter 32: The Game Over State)
This lesson will teach close the game's life cycle - the start gate, game over, and fire-to-restart - with the game's `Initialize`, `GameOverInput`, and `VerticalBlank` routines.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-32-game-over.md) to read the lesson and see the code.

## Lesson 693: Atari Development Course (Chapter 33: The Shot Sound)
This lesson will teach give the shot a voice - the game's `PlayPlayerShotSound` and the `UpdateSound` tick that advances every sound.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-33-the-shot-sound.md) to read the lesson and see the code.

## Lesson 694: Atari Development Course (Chapter 34: The Explosion and Bomb Sounds)
This lesson will teach complete the game's voice - the player explosion, the enemy explosion, and the bomb drop - and wire them into the events that cause them.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-34-explosion-bomb-sounds.md) to read the lesson and see the code.

## Lesson 695: Atari Development Course (Chapter 35: The Finished Frame)
This lesson will teach finish the frame - convert the visible picture into the game's `VisibleFrame` subroutine and adopt the game's 37/29 line budget.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-35-the-finished-frame.md) to read the lesson and see the code.

## Lesson 696: Atari Development Course (Final Chapter: The Complete Game)
This lesson will teach assembling the whole game in its own order and proving the result byte-identical to the shipped 4K cartridge.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/chapter-36-the-complete-game.md) to read the lesson and see the code.

## Lesson 697: Atari Development Course (Appendix 01: The 6502 Instruction Dictionary)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-01-instruction-dictionary.md) to read the lesson and see the code.

## Lesson 698: Atari Development Course (Appendix 02: Addressing Modes)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-02-addressing-modes.md) to read the lesson and see the code.

## Lesson 699: Atari Development Course (Appendix 03: The TIA Register Map)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-03-tia-register-map.md) to read the lesson and see the code.

## Lesson 700: Atari Development Course (Appendix 04: The RIOT Register Map)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-04-riot-register-map.md) to read the lesson and see the code.

## Lesson 701: Atari Development Course (Appendix 05: The NTSC Palette)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-05-ntsc-palette.md) to read the lesson and see the code.

## Lesson 702: Atari Development Course (Appendix 06: Timing Tables)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-06-timing-tables.md) to read the lesson and see the code.

## Lesson 703: Atari Development Course (Appendix 07: The Sprite Format)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-07-sprite-format.md) to read the lesson and see the code.

## Lesson 704: Atari Development Course (Appendix 08: The Playfield Format)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-08-playfield-format.md) to read the lesson and see the code.

## Lesson 705: Atari Development Course (Appendix 09: Sound Recipes)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-09-sound-recipes.md) to read the lesson and see the code.

## Lesson 706: Atari Development Course (Appendix 10: Debugging)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-10-debugging.md) to read the lesson and see the code.

## Lesson 707: Atari Development Course (Appendix 11: Troubleshooting)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-11-troubleshooting.md) to read the lesson and see the code.

## Lesson 708: Atari Development Course (Appendix 12: The ROM Budget)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-12-rom-budget.md) to read the lesson and see the code.

## Lesson 709: Atari Development Course (Appendix 13: Code Style)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-13-code-style.md) to read the lesson and see the code.

## Lesson 710: Atari Development Course (Appendix 14: Glossary)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-14-glossary.md) to read the lesson and see the code.

## Lesson 711: Atari Development Course (Appendix 15: Sources)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-15-sources.md) to read the lesson and see the code.

## Lesson 712: Atari Development Course (Appendix 16: Cheat Sheet)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-16-cheat-sheet.md) to read the lesson and see the code.

## Lesson 713: Atari Development Course (Appendix 17: Exercises Index)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-17-exercises-index.md) to read the lesson and see the code.

## Lesson 714: Atari Development Course (Appendix 18: Chapter Index)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-18-chapter-index.md) to read the lesson and see the code.

## Lesson 715: Atari Development Course (Appendix 19: The Follow-On)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-19-the-follow-on.md) to read the lesson and see the code.

## Lesson 716: Atari Development Course (Appendix 20: Credits)
This lesson will teach the Atari 2600 reference material for the course.

-> Click [HERE](https://github.com/mytechnotalent/Atari-Development/blob/main/CHAPTERS/appendix-20-credits.md) to read the lesson and see the code.

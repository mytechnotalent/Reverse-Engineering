[⬅ Back to the main index](../README.md)

# kENGINE Hacking Course

## Lesson 1084: kENGINE Hacking Course (Chapter 00: Setup)
This lesson will teach you to install the tools, build the kENGINE game from source, and run its deterministic self-check so you have a known program to study.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-00-setup.md) to read the lesson and see the code.

## Lesson 1085: kENGINE Hacking Course (Chapter 01: What Reverse Engineering Is)
This lesson will teach you to understand what it means to read a program that has already been compiled, and why doing it to your own code is the honest way to learn.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-01-what-is-reverse-engineering.md) to read the lesson and see the code.

## Lesson 1086: kENGINE Hacking Course (Chapter 02: From C to arm64)
This lesson will teach you to watch one kENGINE function become arm64 instructions, and learn to read a prologue, a call and a return.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-02-from-c-to-arm64.md) to read the lesson and see the code.

## Lesson 1087: kENGINE Hacking Course (Chapter 03: The Mach-O File)
This lesson will teach you to learn the parts of a macOS program file, the segments and sections, and read them with otool and nm.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-03-the-mach-o-file.md) to read the lesson and see the code.

## Lesson 1088: kENGINE Hacking Course (Chapter 04: The Toolbox)
This lesson will teach you to meet lldb, gdb, nm, otool, strings and Ghidra, each used on a kENGINE function you can name.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-04-the-toolbox.md) to read the lesson and see the code.

## Lesson 1089: kENGINE Hacking Course (Chapter 05: Static and Dynamic)
This lesson will teach you to learn the difference between reading code at rest and watching it run, and when each one answers the question faster.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-05-static-and-dynamic.md) to read the lesson and see the code.

## Lesson 1090: kENGINE Hacking Course (Chapter 06: Symbols and strip)
This lesson will teach you to see what a name gives you in a program, and what the strip tool takes away, by building the game with and without symbols.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-06-symbols-and-strip.md) to read the lesson and see the code.

## Lesson 1091: kENGINE Hacking Course (Chapter 07: Opening the Program in Ghidra)
This lesson will teach you to load the game into Ghidra, let it analyze, and find main and game_run.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-07-opening-in-ghidra.md) to read the lesson and see the code.

## Lesson 1092: kENGINE Hacking Course (Chapter 08: Reading the Simulation)
This lesson will teach you to read sim_tick, the heart of the game, in the disassembler and match it to your own sim.c.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-08-reading-sim-tick.md) to read the lesson and see the code.

## Lesson 1093: kENGINE Hacking Course (Chapter 09: Finding the Data Tables)
This lesson will teach you to find the WEAPONS, KINDS and SKILL_DAMAGE tables as bytes in the program and decode them back into the structs from defs.c.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-09-finding-the-tables.md) to read the lesson and see the code.

## Lesson 1094: kENGINE Hacking Course (Chapter 10: Records in the Program)
This lesson will teach you to work out the field offsets of the player and enemy records from the instructions that read them.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-10-records-in-memory.md) to read the lesson and see the code.

## Lesson 1095: kENGINE Hacking Course (Chapter 11: Strings as a Map)
This lesson will teach you to use the text in the program to find the menu, HUD and save code without any symbols.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-11-strings-as-a-map.md) to read the lesson and see the code.

## Lesson 1096: kENGINE Hacking Course (Chapter 12: Reading Without Symbols)
This lesson will teach you to redo the earlier lessons on the stripped build and recover the same functions from structure alone.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-12-reading-without-symbols.md) to read the lesson and see the code.

## Lesson 1097: kENGINE Hacking Course (Chapter 13: Your First Breakpoint)
This lesson will teach you to stop the game inside player_hurt, read the arguments, and follow the call that lowers health.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-13-first-breakpoint.md) to read the lesson and see the code.

## Lesson 1098: kENGINE Hacking Course (Chapter 14: Watching Memory Change)
This lesson will teach you to find the player health in memory and watch it fall during the self-check run.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-14-watching-memory.md) to read the lesson and see the code.

## Lesson 1099: kENGINE Hacking Course (Chapter 15: The Random Number Generator)
This lesson will teach you to read rng.c, predict the next value in the debugger, and prove the whole game is decided by one seed.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-15-the-rng.md) to read the lesson and see the code.

## Lesson 1100: kENGINE Hacking Course (Chapter 16: Following a Shot)
This lesson will teach you to break on the hitscan path and read the box a bullet hit.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-16-following-a-shot.md) to read the lesson and see the code.

## Lesson 1101: kENGINE Hacking Course (Chapter 17: Mapping the Enemies)
This lesson will teach you to walk the array of live enemies in memory and read each one.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-17-mapping-the-enemies.md) to read the lesson and see the code.

## Lesson 1102: kENGINE Hacking Course (Chapter 18: Change a Constant)
This lesson will teach you to raise a weapon damage value in a copy of the program and watch the self-check finish faster.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-18-change-a-constant.md) to read the lesson and see the code.

## Lesson 1103: kENGINE Hacking Course (Chapter 19: Patch a Branch)
This lesson will teach you to turn one decision in player_hurt and see the self-check health line change.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-19-patch-a-branch.md) to read the lesson and see the code.

## Lesson 1104: kENGINE Hacking Course (Chapter 20: From the Binary Back to the Source)
This lesson will teach you to map a change in the program back to the exact C line that produced it, so you can read a difference both ways.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-20-binary-to-source.md) to read the lesson and see the code.

## Lesson 1105: kENGINE Hacking Course (Chapter 21: Why the Signature Matters)
This lesson will teach you to see that an edited, unsigned arm64 program will not run, and that re-signing is what lets a study copy start.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-21-why-signing-matters.md) to read the lesson and see the code.

## Lesson 1106: kENGINE Hacking Course (Chapter 22: The Save File by Hand)
This lesson will teach you to read the KENG header, the version, the chunk count and the five chunks of a real save you make.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-22-the-save-by-hand.md) to read the lesson and see the code.

## Lesson 1107: kENGINE Hacking Course (Chapter 23: The Checksum)
This lesson will teach you to rebuild codec_crc in a small program and verify the checksum of a real save.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-23-the-checksum.md) to read the lesson and see the code.

## Lesson 1108: kENGINE Hacking Course (Chapter 24: Reading a Save)
This lesson will teach you to decode one real save field by field into the player position, health, ammo and keys.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-24-reading-a-save.md) to read the lesson and see the code.

## Lesson 1109: kENGINE Hacking Course (Chapter 25: Editing a Save)
This lesson will teach you to change a value, fix the checksum, and watch the game accept the file.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-25-editing-a-save.md) to read the lesson and see the code.

## Lesson 1110: kENGINE Hacking Course (Chapter 26: The Sanity Rules)
This lesson will teach you to read sane.c and see why a save that is only checksum-correct can still be refused, by forging one that passes the checksum but fails a rule.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-26-the-sanity-rules.md) to read the lesson and see the code.

## Lesson 1111: kENGINE Hacking Course (Chapter 27: Passing Every Rule)
This lesson will teach you to forge a save that passes every rule, and reason about what sanity checking can and cannot prove.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-27-passing-every-rule.md) to read the lesson and see the code.

## Lesson 1112: kENGINE Hacking Course (Chapter 28: Save Migration)
This lesson will teach you to read migrate.c and see how a version-1 file becomes a version-2 file on load, and what a changed version field can and cannot do.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-28-save-migration.md) to read the lesson and see the code.

## Lesson 1113: kENGINE Hacking Course (Chapter 29: The Demo Format)
This lesson will teach you to read demo.c: the header, the recorded commands, and the end checksum that ties a demo to one outcome.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-29-the-demo-format.md) to read the lesson and see the code.

## Lesson 1114: kENGINE Hacking Course (Chapter 30: Forging a Demo)
This lesson will teach you to change one recorded command and watch the end checksum refuse it, then reason about why replay integrity holds.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-30-forging-a-demo.md) to read the lesson and see the code.

## Lesson 1115: kENGINE Hacking Course (Chapter 31: Map Packs and Paths)
This lesson will teach you to see how the game refuses a mod or pack that tries to escape its folder with a parent path, a symlink or a hard link.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-31-map-packs-and-paths.md) to read the lesson and see the code.

## Lesson 1116: kENGINE Hacking Course (Chapter 32: What Signing Protects)
This lesson will teach you to tamper with a signed copy and watch codesign catch it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-32-what-signing-protects.md) to read the lesson and see the code.

## Lesson 1117: kENGINE Hacking Course (Chapter 33: Hardened Runtime)
This lesson will teach you to turn on the hardened runtime on a copy and see it block the debugger, and learn what that costs a developer.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-33-hardened-runtime.md) to read the lesson and see the code.

## Lesson 1118: kENGINE Hacking Course (Chapter 34: Writing a Better Check)
This lesson will teach you to add one new sanity rule to your own sane.c that closes a gap you found, and test it.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-34-writing-a-better-check.md) to read the lesson and see the code.

## Lesson 1119: kENGINE Hacking Course (Chapter 35: The Threat Model)
This lesson will teach you to decide which of these defenses matter for a single-player game, and which are theater.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-35-threat-model.md) to read the lesson and see the code.

## Lesson 1120: kENGINE Hacking Course (Chapter 36: The Final Challenge)
This lesson will teach you to find three planted changes in a stripped build using only the tools from this book, and write up each one with its address, its instruction and its matching source line.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/chapter-36-the-crackme.md) to read the lesson and see the code.

## Lesson 1121: kENGINE Hacking Course (Appendix 01: Every lldb Command This Course Uses)
This lesson will teach every lldb command this course uses.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/appendix-01-lldb-commands.md) to read the lesson and see the code.

## Lesson 1122: kENGINE Hacking Course (Appendix 02: gdb for This Course)
This lesson will teach gdb for this course.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/appendix-02-gdb-commands.md) to read the lesson and see the code.

## Lesson 1123: kENGINE Hacking Course (Appendix 03: Ghidra for This Course)
This lesson will teach Ghidra for this course.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/appendix-03-ghidra.md) to read the lesson and see the code.

## Lesson 1124: kENGINE Hacking Course (Appendix 04: nm, otool and strings Reference)
This lesson will teach the nm, otool and strings reference.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/appendix-04-nm-otool-strings.md) to read the lesson and see the code.

## Lesson 1125: kENGINE Hacking Course (Appendix 05: The arm64 Instructions You Will See)
This lesson will teach the arm64 instructions you will see.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/appendix-05-arm64-instructions.md) to read the lesson and see the code.

## Lesson 1126: kENGINE Hacking Course (Appendix 06: The Mach-O Layout of the kENGINE Build)
This lesson will teach the Mach-O layout of the kENGINE build.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/appendix-06-mach-o-layout.md) to read the lesson and see the code.

## Lesson 1127: kENGINE Hacking Course (Appendix 07: The KENG Save Format)
This lesson will teach the KENG save format.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/appendix-07-save-format.md) to read the lesson and see the code.

## Lesson 1128: kENGINE Hacking Course (Appendix 08: The Demo Format)
This lesson will teach the demo format.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/appendix-08-demo-format.md) to read the lesson and see the code.

## Lesson 1129: kENGINE Hacking Course (Appendix 09: The Checksum and the Sanity Rules)
This lesson will teach the checksum and the sanity rules.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/appendix-09-checksum-and-rules.md) to read the lesson and see the code.

## Lesson 1130: kENGINE Hacking Course (Appendix 10: Glossary)
This lesson will teach the glossary.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/appendix-10-glossary.md) to read the lesson and see the code.

## Lesson 1131: kENGINE Hacking Course (Appendix 11: Credits)
This lesson will teach the credits.

-> Click [HERE](https://github.com/mytechnotalent/kENGINE-Hacking/blob/main/CHAPTERS/appendix-11-credits.md) to read the lesson and see the code.

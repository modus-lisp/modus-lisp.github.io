# No machine is foreign

**This Week in Modus №40** · 5–11 December 2026 · 799 commits · 21 repos

<https://modus-lisp.github.io/issues/2026-12-12/>

On Tuesday a palmOne Tungsten|E2 from 2005 booted Modus from its SD card into a desk of nine applications under the pen. By Wednesday a new game engine, stage, was running in VR as a Meta Quest 2’s own app. Between them, the ThinkPad joined a WiFi network through a driver written in Lisp, Windows apps got Windows’ own controls, and the ANSI conformance gate was found to have been passing tests it never ran. It now passes all of them. At 799 commits, this is the busiest week the archive has counted.

| Commits | Repositories | New this week | Green, of 73 | Without CI |
|---|---|---|---|---|
| 799 | 21 | 2 | 65 | 6 |

---

*modus, vessel / 7–11 December*

## A Palm, under the pen

![A palmOne Tungsten E2 lying on a ThinkPad keyboard, its stylus across the screen. The screen shows a Home tab, the time 18:05, and icons labelled Clock, Date, Memo, Calc, Sketch, Lisp, Prefs and Digitizer; below it, the device's silk-screened writing area.](https://modus-lisp.github.io/assets/img/palm-tungsten-e2-2026-12-08.jpg)

***Modus on a Tungsten|E2.** The desk’s launcher on the real device, with Lisp among the applications, and no Palm OS running underneath. photograph by the author, 8 December 2026*

The Palm began on the 7th as a board in QEMU, a PXA255 like the E2’s, and was on the device the next day. Cocoboot loads the image from the card. The boot stub then takes over the screen at its first instruction and paints a coloured band for each stage it passes, because the device has no serial console and the last band is the only way to see where a boot stopped. The real E2 has 16 MB, half what the code first assumed.

Its desk is drawn straight into the frame the LCD reads: Clock (glass’s station clock), Date, Memo, Calc in exact rationals, Sketch, a Lisp REPL with an on-screen keyboard, Prefs, Info and Digitizer, which calibrates the pen. Memos, the last sketch and the calibration are kept on the SD card. Handwriting came the same day, one stroke a character against the desk’s own alphabet; a simulated hand writing every character 200 times is read right 98% of the time for letters and 99.6% for digits. By Friday there was `MODUS.PRC`, a Palm OS application that starts Modus when tapped, a way back to Palm OS from Prefs, and an image paged in from LZ4, 7.3 MB instead of 14.7, using the demand paging written for the Nokia 105 on the 5th. USB, the card as a USB disk and the REPL over a USB serial port, Bluetooth keyboards, and IP over Bluetooth have so far run under QEMU’s model of the hardware.

---

*stage, vessel / 8–10 December*

## A game engine, in a headset

**stage**, new on the 8th, is a game engine shaped like Unity’s, in portable Common Lisp: scenes, game objects and components, physics, animation, particles, audio, glTF, and a renderer that draws in software or through kiln’s GPU layer. The same day it gained VR, through a new kiln-xr on OpenXR, and became a Quest’s own app, on OpenGL ES. On the 9th hands arrived: grab and throw, a pointer beam, teleport and snap turn, and bare hands where the headset tracks them.

![A white Meta Quest 2 headset with an aftermarket head strap, lying on a white surface.](https://modus-lisp.github.io/assets/img/quest-2-2026-12-09.jpg)

***A Meta Quest 2.** Posted with the note *no machine is foreign to us*. stage’s playground now runs on one as a standalone app. photograph by the author, 9 December 2026*

The real headset then taught it things. The launcher failed to load until the link stopped expecting a runtime library the Quest doesn’t have. The headset ran at 72 Hz because nothing asked it for 90. A profile taken on the Quest 2 found 16% of each frame going to asking Android for its game controllers, and 1.2 ms to finding the audio listener; both are now looked up once. On the Pi 5, tenuring the heap at the first real scene cut the collector’s pauses from about 25 ms to about 2.

All of that stands on an Android host that vessel built out in two days: the GPU on OpenGL ES 3.1, Android’s own views for kiln’s native controls, the camera, speech, location, notifications, game controllers and Bluetooth LE, and the Modus image running inside the app’s own process.

---

*vessel, modus, illatio / 6–11 December*

## WiFi on the ThinkPad, XAML on Windows

The ThinkPad T420’s Intel 6205 came up in a driver written in Lisp from the firmware’s first *ALIVE*: calibration, then a scan that found 15 networks on the real card, then transmit, a WPA2-PSK supplicant of Modus’s own, and IP over WiFi. The T420’s desk also gained a data volume with Files to browse it, Paint, the station clock, the generational collector, preemptive threads on bare x86-64, and, on Friday, the nostr gateway running inside the desk itself.

On Windows, Modus now reads the Windows Runtime’s own metadata files and calls any of it by name, as it calls Objective-C on a Mac. Through that, kiln’s native controls became Windows’ own XAML controls, with dark menus, custom window chrome and alerts as content dialogs. illatio ran its dense models on Direct3D 11 through the same GPU layer: on Windows’ software rasterizer, Qwen2.5-0.5B gives the same 16 tokens as the CPU path on SBCL.

---

*modus / 8–9 December*

## The whole suite, this time

For months Modus has reported passing every test in the upstream ANSI Common Lisp suite. On the 8th it turned out that was not quite true. In April, before Modus had a condition system, six of the suite’s own macros were stubbed out in the compiler. Since then about 2,600 assertions that an error is signalled had passed without running, and 253 tests were never defined. The *21,681 of 21,681* was hollow.

The stubs are gone, and the suite is now reported as its pinned commit defines it. By the 9th all six hosted CLIs (x86-64, AArch64, i386, ARM32, RV32 and RV64) passed **21,944 of 21,944**. Getting there made Modus strict everywhere: every function in the image checks its argument count, and the image’s own code gets the same type checks as code compiled at run time. The strictness also turned up three older bugs in threads and actors.

---

*apothecary, natrium / 10–11 December*

## A coin’s node, in Lisp

**apothecary**, whose first commits are from the 10th, is a full node, miner and wallet for Scruple, a proof-of-work coin named for an apothecary’s weight. Its RandomX is Lisp, with native code generated per program on SBCL’s x86-64 and arm64 and on Modus’s x86-64. The README says a fresh node syncs mainnet from the public seeds and tracks the reference node’s tip, UTXO set and difficulty exactly. The author’s benchmark on an AMD EPYC put it at 2.68 ms a hash on eight threads against the reference’s 3.08, and level at 48. Its README opens with *caveat emptor*.

Its cryptography went into natrium: SQIsign keygen and signing byte-identical to sqisign-rs, Argon2, BLAKE2b and BLAKE3. natrium also took in secp256k1-fast with its history, so that repository is now a shim.

---

*the gates / 12 December*

## Sixty-five green

When this was written, 65 of the organisation’s 73 repositories were green. cl-consensus, last week’s stale sibling list, is among them. The two red are the same two genuine test failures as last week, in glass-mcclim and sqlite-pure. Six have no CI, among them apothecary and fs-ext4, both new.

---

**Method.** Commits by *author* date, 5 to 11 December 2026, across the 72 repositories cloned from the modus-lisp organisation, counting each repository’s default branch as the union of the local branch and `origin/`. Produced with `bin/week 2026-12-12 --log`. 65 commits on unmerged branches are not counted. fs-ext4, an ext2/3/4 reader and writer, joined the organisation on the 12th with no commits in this span; it belongs to next week. The Palm’s boot, desk, card and handwriting ran on the real device; its USB and Bluetooth ran in QEMU. The Quest 2 and the T420’s WiFi card are real hardware. Figures are the repositories’ own, from commit bodies and READMEs. The green and failing figures count the organisation’s 73 repositories, which includes the profile repository this ledger does not.

**Outside the log.** The author’s nostr notes were read with `bin/notes 2026-12-12`. The photographs of the Palm and the Quest, the title and apothecary’s benchmark are from them.

[← All issues](https://modus-lisp.github.io/issues/) · [crier](https://modus-lisp.github.io/)

# No Swift, no Xcode

**This Week in Modus №39** · 28 November – 4 December 2026 · 407 commits · 68 repos

<https://modus-lisp.github.io/issues/2026-12-05/>

On Friday kiln built Modus’s apps for the iPhone, the Apple Watch and the Apple TV with no Swift in them and no Apple tool in the build: the screen, the input and the native controls come from the Lisp image, and the binaries are written by Lisp. Three days earlier every repository in the organisation got its tests in Lisp and a CI workflow to run them, so 68 of 69 repositories had a commit this week. Modus also wrote its own SEV-SNP launch firmware, built its releases inside an attested machine, and booted a Psion.

| Commits | Repositories | New this week | Green, of 70 | Without CI |
|---|---|---|---|---|
| 407 | 68 | 0 | 63 | 4 |

---

*kiln, vessel / 3–4 December*

## Apple apps, no Apple tools

Until this week the Apple apps had a layer of Swift between the Lisp image and the platform. On the 3rd vessel’s Darwin host took over *the iPhone’s screen and input made by the image itself*, then pasting, the TV remote and its pointer, and the watch’s own UIKit. On the 4th kiln’s commit said it in three words, *No Swift: kiln builds every app without it*. The Apple TV and Apple Watch apps followed, built with no Apple tool at all, and the watch app runs on a real watch again. The builders, the Mach-O writer, the signer and the small C hosts moved from modus into vessel, where the code for each device lives. Signing deflates the app archive on the way, from 581 MB to 104.

---

*every repository / 1 December*

## Tests in Lisp, everywhere

On the 1st, repository after repository got the same commit: *bin/test in Lisp*, replacing the shell script that ran its suite, with a failing suite now failing `test-op`, and CI running it. That is why the ledger shows one or two commits in nearly every repository. It is also why the count of repositories with no CI fell from 27 to 4.

kiln changed shape the same day. It dropped its container image and now runs the desktop on the machine in front of you, and that desktop is glass’s own window manager. The McCLIM desktop that glass deleted last week arrived, with its history, in **glass-mcclim**, which is where McCLIM now lives in the organisation.

---

*modus / 2–3 December*

## Firmware and builds you can check

Modus has been reporting its own SEV-SNP attestation since October, but under someone else’s firmware. On the 3rd it got its own: a 64 KB stage-zero ROM, written as Lisp forms, that takes the machine from the reset vector into long mode, validates its pages, copies in the next stage and checks its SHA-256 before jumping. It is 673 instructions, and the build refuses it unless the Lisp assembler, GNU as and llvm-mc all produce the same bytes. Its boot test passes 18 of 18, including a flipped byte and a missing blob, which halt as they should.

Around it, the attested builder came together: Modus’s own release binaries, built inside an SEV-SNP machine on a real VPS, with the inputs inside the launch measurement. The commit records the result: the measurement equals the prediction, the report’s data is the SHA-512 of the manifest, AMD’s chain verifies, and *output == SBCL’s build*. By the 3rd that covered the Linux, macOS and Windows builders and kiln’s Windows executable.

---

*modus, vessel, glass / 30 November – 4 December*

## A Psion, and a notebook on Windows

On the 4th bare arm32 booted on a Psion Series 5mx PRO under MAME: an ARM710T with no floating-point unit, so the image runs soft floats. Its desk puts glass’s station clock, a notes box and the REPL on the 160×160 screen, ticking at 13 frames a second while the REPL waits. Most of glass’s 22 commits went into that clock, which now draws only where the hands moved and allocates almost nothing a frame.

![A Windows window titled tour.lisp — Modus Notebook, with Run, Run all, Cell and Restart Modus controls, and cells of Lisp: lisp-implementation-type, a bignum, a closure counter, multiple values, a hash table loop, and a division by zero. The status bar reads Ready, modus-kiln-windows-x64.exe.](https://modus-lisp.github.io/assets/img/windows-notebook-2026-11-30.png)

***A notebook, on Windows.** Asked to make a Windows app with kiln, Claude Code came back with this: cells of Lisp, run in a Modus image. screenshot by the author, 30 November 2026*

The Windows side also explains a withdrawal. Last week’s issue reported that `modus.com`, the one file for Windows, Linux and macOS, was taken out of the releases on the 28th. The author’s note that night gave the reason: *windows defender was so aggressive about it being a virus that *i* wasn’t sure*. So there is no such file on GitHub, *but it’s easy enough to make one yourself*.

---

*the gates / 5 December*

## Sixty-three green

With the new workflows, 66 of the organisation’s 70 repositories now run CI, and when this was written 63 of them were green. Of the three red, one was a sibling list that had not caught up: cl-consensus now needs seal, cram and cl-tor, and its list was corrected on the 5th. The other two are genuine test failures: glass-mcclim’s McCLIM handoff gate, new since the split, and one sqlite-pure expression test. The audit also flags lists in 19 more repositories that may be behind their dependencies, most of them still green.

---

**Method.** Commits by *author* date, 28 November to 4 December 2026, across the 69 repositories cloned from the modus-lisp organisation, counting each repository’s default branch as the union of the local branch and `origin/`. Produced with `bin/week 2026-12-05 --log`. The Nokia 105 work in modus and vessel is dated the 5th and belongs to next week. The Psion is emulated; the attested builds ran on a real VPS. Figures are the repositories’ own, from commit bodies. The green and failing figures count the organisation’s 70 repositories, which includes the profile repository this ledger does not.

**Outside the log.** The author’s nostr notes were read with `bin/notes 2026-12-05`. The reason for withdrawing `modus.com` and the notebook screenshot are from them.

[← All issues](https://modus-lisp.github.io/issues/) · [crier](https://modus-lisp.github.io/)

Inkwell 7.56 for Windows
========================

WHAT IS HERE
------------
- Releases: the ready-made 7.56 installer, built by GitHub from this kit (the newest "Inkwell 7.56 for
  Windows"). A 7.56 package was not made here this time.
- builds/: the ready-made 7.53 Windows package (the page folder; open Inkwell.html, or let GitHub build the installer). Download it and follow
  "READ ME WINDOWS.txt".
- The build kit: the same files GitHub Actions builds from
  (.github/workflows/build-windows.yml). A push to main builds again
  and publishes the result as a release of this repository.
- WORKFLOW build-windows.yml (copy).txt: the workflow as a plain text file.
- INKWELL_HANDOFF_v7p*.txt: the notes from each version, newest last.
- LICENCE.txt: all rights reserved; no licence is granted.

Look for "v7.56" beside the date at the top of Inkwell to know this
version is running.

New in 7.56: Inkwell has its own Author Studio, at the head of the Studio menu: change the words, the place or the look of any part of
the top bar or the desk, take any change back, and keep versions; your documents, their words and the suggestions are never changed.

New in 7.55: the window opens at the size it was left at (cut to the screen if that screen is
smaller), and the first time at most of the screen. The introduction door of the third design, the
owner's choice, fills the whole window by Day and by Night. See INKWELL_HANDOFF_v7p55.txt.

New in 7.54: two engines for the writing model, as Ingenium carries them. The proven engine,
llama.cpp b12833 (the one 7.53 carries), stays the default and runs the measured writing model as
before. Beside it, a newer engine, llama.cpp b13581, runs only a model the proven one cannot read,
such as MiniCPM5 15B brought in with "Import a .gguf file". Both engines are now fixed by their
release and checked by their fingerprint when GitHub builds the installer. See
INKWELL_HANDOFF_v7p54.txt.

New in 7.53: the sticky notes gain four papers, Clavis's Hydrangea, Orchid, Lilac grey and Wisteria,
each with its own deep night; Gilt's night is now Clavis's champagne taupe. The other papers are
unchanged. Also the corrector's Stage G8 (commas and tense). See INKWELL_HANDOFF_v7p53.txt.

The workflow builds Inkwell.exe with its installer on GitHub's Windows machine and publishes both as a release.

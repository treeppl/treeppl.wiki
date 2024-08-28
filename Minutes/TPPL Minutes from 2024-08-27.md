---
title: TreePPL - Meeting with Jan, Tim, and David to Discuss Python Things
allDay: true
date: 2024-08-27
completed: 
activity: "[[TreePPL]]"
participants:
  - "[[Jan Kudlicka]]"
  - "[[Tim Virgulay]]"
  - "[[Viktor Senderov]]"
  - "[[David Broman]]"
---

## Discussion 1

Tim asks how to read a tree into TreePPL?

- Jan explains how `base.py` works (the original version)
- Viktor S thinks we should not try to mimic the OO-structure of the Python package in R, as object-orientation is a bit of an afterthought in R and is confusing (three different OO-systems)
- Jan explains JSON serialization of user-defined types
- Rough sketch of how to do the things in R: use the Python package to generate `input.JSON`.  Then read this into R and devise functions to generate such datastructures.  Try to serialize back after reading from R, and see if the TreePPL program accepts the R JSON output.

Tim says he has validated the drift kernel stuff.  I had some more discussions with him and we will run some additional tests.

## Discussion 2

Additional participants: David

- Anders has packaged Miking and OCaml as a stand-alone using the NIX package manager
- Miking-DPPL will be part of Miking
- There will be a release system for Miking
    - Miking + Miking-DPPL will have a release candidate
    - As soon as this is available, we will test whether TreePPL works with the release candidate
    - If yes, then we will make an official release of Miking and update the releases of TreePPL-Python and TreePPL-R to require this specific Miking version
- TreePPL release system
    - We have the core TreePPL compiler in its own repo, this does not get an official release
    - Have Python TreePPL and R TreePPL, which package the TreePPL compiler as data and those get released
- Perhaps getting rid of the environment variables (only `mi` and `tpplc` should be dependencies)?

![[Drawing 2024-08-27 17.17.06.excalidraw.svg]]


![[TPPL Minutes from 2024-08-27-1.png]]


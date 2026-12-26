---
title: We built a programmable 3D Christmas tree
date: 2026-12-25 14:34:20 +01:00
coverUrl: /images/cover.jpg
coverAlt: Programmable Christmas tree at FMF
locale: en
---

A few years ago, we at the Programming Club at the Faculty of Mathematics and Physics, University of Ljubljana, were inspired by Matt Parker's [programmable Christmas tree](https://www.youtube.com/watch?v=TvlpIojusBE), and decided to build something similar.
It turned into a tradition, and this year it's already the fourth year in a row we are decorating our tree.

The tree is decorated with 1000 individually addressable RGB lights (WS2811).
Like Parker, we wrote a pattern in which each light gives off its ID in binary to detect where it is on the image.
Then we recorded this pattern from eight angles and calculated accurate 3D positions for all lights.

However, we decided to also take this project a few steps further and implement support for writing language-agnostic animations (patterns), and even support for interactive patterns.
Each pattern is packaged as a Docker image, which runs a program that reads our 3D positions from a CSV file and outputs the desired colors of each light to standard output.
Our controller program, running on a Raspberry Pi 5, executes the available patterns one by one, parses their output, and sets the lights accordingly.
We also set up a [website](https://jelka.fmf.uni-lj.si/) that shows a list of all available patterns and even a live simulation of the Christmas tree as it appears in real-time.

One of our goals was to also allow people without much programming knowledge, like school children, to create their own patterns.
To achieve this, we developed [Jelkly](https://jelkly.fmf.uni-lj.si/), a Scratch-like visual programming tool for creating patterns, based on Microsoft's MakeCode (PXT) framework.
This turned out to be quite successful.
We visited a high school in Ljubljana, where we taught and helped first-year students make their own patterns during their informatics classes.
We even received patterns from a Slovenian primary school.
For those with slightly more programming knowledge, we also created [Jelkonda](https://jelkonda.fmf.uni-lj.si/), a Python editor that runs completely in the browser using Pyodide's WASM version of Python.

As it is expected from any decent Christmas tree, we also set up a custom Minecraft server showing the real-time simulation, and implemented Prometheus metrics for most of the project's components so we can monitor if everything works as expected.

You can check more about the project on our [GitHub](https://github.com/Jelka-FMF), where you'll also find the source code of all components,
or view a video of our tree in action on [YouTube](https://www.youtube.com/watch?v=e_rIq-EvBQg).

{{< gallery match="/images/christmas-tree-*.jpg" alt="Programmable Christmas tree at FMF" >}}

{{< youtube e_rIq-EvBQg >}}

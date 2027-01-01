[DUEAVO](README.md) / Contributing

# Contributing to DUEAVO

The most useful contribution at this stage is a small scene that tests one assumption. For example, how quickly should a reflection return to full sampling after a previously hidden surface becomes visible?

## Start with a question

[Open an issue](https://github.com/SIDERIS-RESEARCH/DUEAVO/issues/new/choose) in English or German. Describe the scene, what changes between runs and which observation would disprove your idea. A sketch or a reproducible camera path is enough to start.

For measurement reports, follow the [benchmark protocol](docs/benchmarking.md). Identify the exact build and distinguish a controlled scene from a game run. A result from a related tool belongs to that tool. Include slowdowns and visual regressions.

## Send a change

1. Keep the change focused on one experiment or documentation fix.
2. Explain how to review it. Include a before-and-after comparison for rendering changes and note any platform you could not test.
3. Check relative links in both [English](README.md) and [German](docs/README.de.md) when moving files.
4. Share only material you can publish. Remove account details, personal paths and tokens from logs. Prefer a small synthetic scene over private game assets.

Use your own renderer or an environment that permits graphics modifications. Keep tests away from protected multiplayer sessions. No game installation is required to review the design.

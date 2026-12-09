# Reading guide
[日本語](READING.ja.md) · [Home](README.md)

This guide is for students who know the basics of graphs, SAT and polynomial-time reductions and are reading their first papers on solution uniquification. Start with [Models §§1–3](MODELS.md), then pick an entry that matches your interests.

| Topic | Where to start | What the reading explains |
|---|---|---|
| Pre-assignment for unique optima (PAU) | [Takashi Horiyama, Yasuaki Kobayashi, Hirotaka Ono, Kazuhisa Seto, Ryu Suzuki (AAAI 2024)](SOURCES.md#p1), §2.2 | Which vertices can be required or forbidden, and what it means to leave exactly one original minimum vertex cover. |
| Forcing sets for perfect matchings | [Peter Adams, Mohammad Mahdian, Ebadollah S. Mahmoodian (2004)](SOURCES.md#p2), abstract, followed by [Methods §1](METHODS.md) | How a subset of a given perfect matching can rule out every other perfect matching. |
| Puzzles and the Fewest Clues Problem (FCP) | [Erik D. Demaine, Fermi Ma, Ariel Schvartzman, Erik Waingarten, Scott Aaronson (2018 journal version)](SOURCES.md#p4), §2.1 | How fixing some coordinates of a solution can guarantee a unique completion. |
| A hardness proof for FCP | [Kei Kimura (2020)](SOURCES.md#p20), Proposition 3.1 and Theorem 4.2 | How the reduction to height-one Picross 3D pairs the solutions and translates cube clues back into SAT variable assignments within the same budget. |

To look up other problems or input restrictions, use the [results table](RESULTS.md) to find a theorem and the [reduction-source index](REDUCTIONS.md) to check its source problem and what the reduction preserves.

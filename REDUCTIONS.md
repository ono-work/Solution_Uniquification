# Choosing a hardness reduction source
[日本語](REDUCTIONS.ja.md) · [Full problem catalogue](RESULTS.md)

## Restricted hard source problems

Each row is a simultaneous restriction. Do not combine properties across rows. A new reduction must separately prove which properties its output preserves.

| Result ID | Source / clue model | Simultaneous restrictions | Hardness | All authors and year |
|---|---|---|---|---|
| [VC-H2](RESULTS.md#pau) | PAU-VC, INCLUDE / EXCLUDE / MIXED | Planar; Δ≤3 | Σ₂^P-complete | [Takashi Horiyama, Fumiya Sakamoto, Kazuhisa Seto, Ryu Suzuki (FCT 2025)](SOURCES.md#p9) |
| [VC-H4](RESULTS.md#pau) | PAU-VC, MIXED | Planar AND bipartite; Δ≤3 | NP-complete | [Takashi Horiyama, Kazuhisa Seto, Ryu Suzuki (2025)](SOURCES.md#p11) |
| [VC-H5](RESULTS.md#pau) | PAU-VC, INCLUDE | Planar; Δ≤5 | Σ₂^P-complete | [Foivos Fioravantes, Dušan Knop, Nikolaos Melissinos, Michal Opler, Manolis Vasilakis (2026)](SOURCES.md#p6), AAAI Th. 6 |
| [MU-H1](RESULTS.md#mu) | MU-VC, deletion | Planar; Δ≤5 | Σ₂^P-complete | [Foivos Fioravantes, Dušan Knop, Nikolaos Melissinos, Michal Opler, Manolis Vasilakis (2026)](SOURCES.md#p6), AAAI Th. 6 |
| [PM-H1–H4](RESULTS.md#matching) | Perfect matching, four variants | Bipartite; Δ≤3; no planar promise | NP-complete | [Ryoma Aoshima, Takashi Horiyama, Atsuki Nagao, Fumiya Sakamoto, Hibiki Sato, Kazuhisa Seto, Karin Umebayashi (2026, arXiv)](SOURCES.md#p14). Original source for PM-H1: [Peter Adams, Mohammad Mahdian, Ebadollah S. Mahmoodian (2004)](SOURCES.md#p2) |
| [PM-H5–H6](RESULTS.md#matching) | Perfect matching, global and complete forcing | Connected bipartite; perfect matching exists; Δ≤5 | Σ₂^P-complete | [Huazhong Lü, Kai Deng, Tingzeng Wu (2026, arXiv v1)](SOURCES.md#p21), Ths. 1.1–1.2 |
| [PM-H7–H8](RESULTS.md#matching) | Perfect matching, maximum forcing and maximum anti-forcing | Connected bipartite; perfect matching exists; Δ≤3 | Σ₂^P-complete | [Huazhong Lü, Kai Deng, Tingzeng Wu (2026, arXiv v1)](SOURCES.md#p21), Ths. 1.3–1.4 |
| [SAT-H3](RESULTS.md#sat) | FCP planar 3SAT | Formula-planarity as defined in the cited paper; no occurrence bound recorded | Σ₂^P-complete | [Erik D. Demaine, Fermi Ma, Ariel Schvartzman, Erik Waingarten, Scott Aaronson (2018)](SOURCES.md#p4) |
| [SAT-H4](RESULTS.md#sat) | FCP planar 1-in-3SAT | Formula-planarity as defined in the cited paper | Σ₂^P-complete | [Erik D. Demaine, Fermi Ma, Ariel Schvartzman, Erik Waingarten, Scott Aaronson (2018)](SOURCES.md#p4) |
| [PUZ-H5](RESULTS.md#puzzles) | FCP edge triangle partition | Tripartite | Σ₂^P-complete | [Erik D. Demaine, Fermi Ma, Ariel Schvartzman, Erik Waingarten, Scott Aaronson (2018)](SOURCES.md#p4) |
| [SP-H1](RESULTS.md#shortest) | Shortest path, selectable anti-forcing | Unweighted undirected; no planar/degree promise | NP-complete; W[1]-hard in d | [Tatsuya Gima, Andreas Grigorjew, Yasuaki Kobayashi, Michael Lampis, Yiren Lu, Valia Mitsou, Edouard Nemery, Yuto Okada, Yota Otachi, Takumi Sato (2026, arXiv v4)](SOURCES.md#p10) |
| [CUT-H1–H4](RESULTS.md#cut) | Minimum cut, specified variants | Unweighted simple undirected; no planar/degree promise | NP-complete | [Tatsuya Gima, Yasuaki Kobayashi, Hiraku Morimoto, Yota Otachi (2026, arXiv)](SOURCES.md#p8) |
| [COL-H1–H2](RESULTS.md#coloring) | Optimal-coloring defining set | χ(G)=3; NOT Δ≤3 | Σ₂^P-complete | [Hamed Hatami, Hossein Maserrat (2005)](SOURCES.md#p3) |

## Actual reductions and preservation

| Source | Reduction | Budget / preservation | Boundary for reuse |
|---|---|---|---|
| [Foivos Fioravantes, Dušan Knop, Nikolaos Melissinos, Michal Opler, Manolis Vasilakis (2026)](SOURCES.md#p6), AAAI Th. 6 | UQ Planar 1-in-3 SAT → MU-VC | Deletion budget is the number of prescribed existential variables. Output is planar with maximum degree 5 | The source uses a supplied variable partition. The theorem obtains INCLUDE hardness by modifying the construction |
| [Ryoma Aoshima, Takashi Horiyama, Atsuki Nagao, Fumiya Sakamoto, Hibiki Sato, Kazuhisa Seto, Karin Umebayashi (2026, arXiv)](SOURCES.md#p14), Ths. 1–2; Lemma 6 | Matching forcing → anti-forcing (given → given; selectable → selectable) | Replace each edge by a 3-edge path; same k; perfect-matching bijection; bipartiteness and Δ≥2 preserved | Subdivision also preserves planarity, but the hard source is not proved planar |
| [Ryoma Aoshima, Takashi Horiyama, Atsuki Nagao, Fumiya Sakamoto, Hibiki Sato, Kazuhisa Seto, Karin Umebayashi (2026, arXiv)](SOURCES.md#p14), Lemma 10 | Selectable matching forcing, degree 5 → degree 3 | Linear-size vertex gadgets; same k | Bipartite hardness; do not add planarity |
| [Huazhong Lü, Kai Deng, Tingzeng Wu (2026, arXiv v1)](SOURCES.md#p21), §§3–6 | Quantified 3DNF (∃X∀Y ¬Ψ, with Ψ a 3CNF on three distinct variables per clause) → global, complete and Max-Forcing | Connected bipartite graphs with perfect matchings; degree bounds 5, 5 and 3, respectively | For Max-Forcing, Lemma 6.11 preserves the forcing number of each perfect matching |
| [Huazhong Lü, Kai Deng, Tingzeng Wu (2026, arXiv v1)](SOURCES.md#p21), Lemma 7.1 | Max-Forcing → Max-Anti-Forcing | Replace each edge by a three-edge path. Same K, a matching bijection, and preservation of connectedness, bipartiteness and degree bound three | Each matching's forcing number equals its image's anti-forcing number |
| [Tatsuya Gima, Andreas Grigorjew, Yasuaki Kobayashi, Michael Lampis, Yiren Lu, Valia Mitsou, Edouard Nemery, Yuto Okada, Yota Otachi, Takumi Sato (2026, arXiv v4)](SOURCES.md#p10), Th. 4 | Multicolored Biclique → selectable shortest-path anti-forcing | Source parts of size N, parameter q: K=2q(N−1), d=6q−1; unweighted undirected | Many bypass paths; no planar or maximum-degree bound recorded |
| [Tatsuya Gima, Yasuaki Kobayashi, Hiraku Morimoto, Yota Otachi (2026, arXiv)](SOURCES.md#p8), Ths. 4.3–4.4 | Vertex Cover → selectable min s–t cut forcing / anti-forcing | Budget n+k; forcing construction starts with 4-regular VC | 4-regular SOURCE does not imply degree-4 OUTPUT |
| [Tatsuya Gima, Yasuaki Kobayashi, Hiraku Morimoto, Yota Otachi (2026, arXiv)](SOURCES.md#p8), Lemma 1 | Weighted multigraph cuts → unweighted simple graph cuts | Cut correspondence; polynomial construction for polynomially bounded weights | Vertex-replacement cliques do not preserve planarity or bounded degree |
| [Atsuki Nagao, Mei Sekiguchi (2026)](SOURCES.md#p7), Th. 4 | General FCP transfer | Parsimonious solution map AND coordinate alignment AND source hypotheses | Full theorem checked; verify its hypotheses for each new reduction |
| [Kei Kimura, Takuya Kamehashi, Toshihiro Fujito (2018)](SOURCES.md#p18), Th. 5 | FCP positive 1-in-3 SAT → FCP Picross 3D (height 4) | Solution bijection and same clue budget; clues fix whether individual cubes remain | Selectable completion |
| [Kei Kimura (2020)](SOURCES.md#p20), Prop. 3.1 and Th. 4.2 | FCP positive 1-in-3 SAT → FCP Picross 3D (height 1) | Solution bijection and same clue budget; reverse clue map via variable gadgets | Selectable completion; input line labels 0, 1 or circled 3; unlabeled lines allowed |
| [Kevin Goergen, Henning Fernau, Esther Oest, Petra Wolf (2026)](SOURCES.md#p19), arXiv Th. 11 | FCP Planar 3SAT → Roma | An arrow in a variable gadget represents the variable assignment; budget k is preserved | Clues are preset arrows in empty cells |

## Adding further subclasses

Record the graph class (including intersections), maximum degree versus regularity, weights and direction, target supplied/selected, clue types, budget map and size blow-up together. This index covers checked sources, not every possible subclass. An unlisted case is not declared open.

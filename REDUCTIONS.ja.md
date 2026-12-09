# 帰着元を選ぶための索引
[English](REDUCTIONS.md) · [問題別の全結果](RESULTS.ja.md)

## 制限付きの困難性

以下は、その行の制限を同時に満たす帰着元です。別行の平面性・二部性・次数制限を合成しないでください。目標問題への帰着で保存する性質は別途証明が必要です。

| 結果ID | 帰着元・指定モデル | 同時に成り立つ制限 | 困難性 | 出典（全著者・年） |
|---|---|---|---|---|
| [VC-H2](RESULTS.ja.md#pau) | PAU-VC, INCLUDE / EXCLUDE / MIXED | 平面・Δ≤3 | Σ₂^P-complete | [Takashi Horiyama, Fumiya Sakamoto, Kazuhisa Seto, Ryu Suzuki (FCT 2025)](SOURCES.md#p9) |
| [VC-H4](RESULTS.ja.md#pau) | PAU-VC, MIXED | 平面かつ二部・Δ≤3 | NP-complete | [Takashi Horiyama, Kazuhisa Seto, Ryu Suzuki (2025)](SOURCES.md#p11) |
| [VC-H5](RESULTS.ja.md#pau) | PAU-VC, INCLUDE | 平面・Δ≤5 | Σ₂^P-complete | [Foivos Fioravantes, Dušan Knop, Nikolaos Melissinos, Michal Opler, Manolis Vasilakis (2026)](SOURCES.md#p6), AAAI Th. 6 |
| [MU-H1](RESULTS.ja.md#mu) | MU-VC・頂点削除 | 平面・Δ≤5 | Σ₂^P-complete | [Foivos Fioravantes, Dušan Knop, Nikolaos Melissinos, Michal Opler, Manolis Vasilakis (2026)](SOURCES.md#p6), AAAI Th. 6 |
| [PM-H1–H4](RESULTS.ja.md#matching) | 完全マッチング・四変種 | 二部・Δ≤3。平面性の保証なし | NP-complete | [Ryoma Aoshima, Takashi Horiyama, Atsuki Nagao, Fumiya Sakamoto, Hibiki Sato, Kazuhisa Seto, Karin Umebayashi (2026, arXiv)](SOURCES.md#p14)。PM-H1の原出典は [Peter Adams, Mohammad Mahdian, Ebadollah S. Mahmoodian (2004)](SOURCES.md#p2) |
| [PM-H5–H6](RESULTS.ja.md#matching) | 完全マッチング・global／complete forcing | 完全マッチングをもつ連結二部・Δ≤5 | Σ₂^P完全 | [Huazhong Lü, Kai Deng, Tingzeng Wu (2026, arXiv v1)](SOURCES.md#p21), Ths. 1.1–1.2 |
| [PM-H7–H8](RESULTS.ja.md#matching) | 完全マッチング・最大forcing／最大anti-forcing | 完全マッチングをもつ連結二部・Δ≤3 | Σ₂^P完全 | [Huazhong Lü, Kai Deng, Tingzeng Wu (2026, arXiv v1)](SOURCES.md#p21), Ths. 1.3–1.4 |
| [SAT-H3](RESULTS.ja.md#sat) | FCP planar 3SAT | 引用論文で定義する式の平面性。出現回数制限は未記録 | Σ₂^P-complete | [Erik D. Demaine, Fermi Ma, Ariel Schvartzman, Erik Waingarten, Scott Aaronson (2018)](SOURCES.md#p4) |
| [SAT-H4](RESULTS.ja.md#sat) | FCP planar 1-in-3SAT | 引用論文で定義する式の平面性 | Σ₂^P-complete | [Erik D. Demaine, Fermi Ma, Ariel Schvartzman, Erik Waingarten, Scott Aaronson (2018)](SOURCES.md#p4) |
| [PUZ-H5](RESULTS.ja.md#puzzles) | FCP・辺の三角形分割 | 三部グラフ | Σ₂^P-complete | [Erik D. Demaine, Fermi Ma, Ariel Schvartzman, Erik Waingarten, Scott Aaronson (2018)](SOURCES.md#p4) |
| [SP-H1](RESULTS.ja.md#shortest) | 最短路・目標選択anti-forcing | 重みなし無向。平面・次数保証なし | NP-complete; W[1]-hard in d | [Tatsuya Gima, Andreas Grigorjew, Yasuaki Kobayashi, Michael Lampis, Yiren Lu, Valia Mitsou, Edouard Nemery, Yuto Okada, Yota Otachi, Takumi Sato (2026, arXiv v4)](SOURCES.md#p10) |
| [CUT-H1–H4](RESULTS.ja.md#cut) | 最小cut・表の該当変種 | 重みなし単純無向。平面・次数保証なし | NP-complete | [Tatsuya Gima, Yasuaki Kobayashi, Hiraku Morimoto, Yota Otachi (2026, arXiv)](SOURCES.md#p8) |
| [COL-H1–H2](RESULTS.ja.md#coloring) | 最適彩色のdefining set | χ(G)=3。Δ≤3ではない | Σ₂^P-complete | [Hamed Hatami, Hossein Maserrat (2005)](SOURCES.md#p3) |

## 実際の帰着と保存条件

| 出典 | 帰着 | 予算・保存性 | 適用時の境界 |
|---|---|---|---|
| [Foivos Fioravantes, Dušan Knop, Nikolaos Melissinos, Michal Opler, Manolis Vasilakis (2026)](SOURCES.md#p6), AAAI Th. 6 | UQ Planar 1-in-3 SAT → MU-VC | 削除予算は入力で指定された存在変数の個数。出力は平面・最大次数5 | 帰着元は変数分割が入力の一意拡張。指定位置を選ぶFCPとは別。INCLUDEの困難性は同じ定理で構成を修正 |
| [Ryoma Aoshima, Takashi Horiyama, Atsuki Nagao, Fumiya Sakamoto, Hibiki Sato, Kazuhisa Seto, Karin Umebayashi (2026, arXiv)](SOURCES.md#p14), Ths. 1–2; Lemma 6 | matching forcing→anti-forcing（目標入力同士・目標選択同士） | 各辺を3辺の道へ置換。同じk・完全マッチングの全単射・二部性とΔ≥2を保存 | 細分は平面性も保存するが、帰着元の困難例が平面とは示されていない |
| [Ryoma Aoshima, Takashi Horiyama, Atsuki Nagao, Fumiya Sakamoto, Hibiki Sato, Kazuhisa Seto, Karin Umebayashi (2026, arXiv)](SOURCES.md#p14), Lemma 10 | 目標選択matching forcing・次数5→次数3 | 線形サイズの頂点ガジェット・同じk | 二部での困難性。平面性を追加しない |
| [Huazhong Lü, Kai Deng, Tingzeng Wu (2026, arXiv v1)](SOURCES.md#p21), §§3–6 | 量化3DNF（∃X∀Y ¬Ψ、Ψは各節に異なる三変数をもつ3CNF）→ global／complete／Max-Forcing | 連結二部、完全マッチングあり。最大次数は順に5、5、3 | Max-Forcingの補題6.11は各完全マッチングのforcing numberを保つ |
| [Huazhong Lü, Kai Deng, Tingzeng Wu (2026, arXiv v1)](SOURCES.md#p21), Lemma 7.1 | Max-Forcing → Max-Anti-Forcing | 各辺を3辺の道に置換。同じK、解の全単射、連結・二部・最大次数3以下を保存 | 全単射で各解のforcing numberがanti-forcing numberに一致 |
| [Tatsuya Gima, Andreas Grigorjew, Yasuaki Kobayashi, Michael Lampis, Yiren Lu, Valia Mitsou, Edouard Nemery, Yuto Okada, Yota Otachi, Takumi Sato (2026, arXiv v4)](SOURCES.md#p10), Th. 4 | Multicolored Biclique→目標選択最短路anti-forcing | 元の各部の大きさN・パラメータqに対しK=2q(N−1)、d=6q−1。重みなし無向 | 多数の迂回路。平面・最大次数の保証は未記録 |
| [Tatsuya Gima, Yasuaki Kobayashi, Hiraku Morimoto, Yota Otachi (2026, arXiv)](SOURCES.md#p8), Ths. 4.3–4.4 | Vertex Cover→目標選択min s–t cut forcing／anti-forcing | 予算n+k。forcing側は4正則VCからの構成 | 帰着元が4正則でも、帰着後が次数4とは限らない |
| [Tatsuya Gima, Yasuaki Kobayashi, Hiraku Morimoto, Yota Otachi (2026, arXiv)](SOURCES.md#p8), Lemma 1 | 重み付き多重グラフcut→重みなし単純グラフcut | cutの対応。重みが多項式有界なら構成は多項式時間 | 頂点をクリークで置換するため平面性・次数制限は保存されない |
| [Atsuki Nagao, Mei Sekiguchi (2026)](SOURCES.md#p7), Th. 4 | 一般のFCP移送 | 解のparsimonious対応に加え、座標整列と帰着元の仮定 | 正式な定理を確認済み。新しい帰着ごとに仮定を検証 |
| [Kei Kimura, Takuya Kamehashi, Toshihiro Fujito (2018)](SOURCES.md#p18), Th. 5 | FCP positive 1-in-3 SAT → FCP Picross 3D（高さ4） | 解の全単射と同じ指定予算。指定は個々の立方体を残すか除くか | 完成形は目標選択 |
| [Kei Kimura (2020)](SOURCES.md#p20), Prop. 3.1 and Th. 4.2 | FCP positive 1-in-3 SAT → FCP Picross 3D（高さ1） | 解の全単射と同じ指定予算。逆方向の指定の変換は変数ガジェット経由 | 完成形は目標選択。入力ラインの数値ラベルは0、1、丸付き3のみ（無表示も可） |
| [Kevin Goergen, Henning Fernau, Esther Oest, Petra Wolf (2026)](SOURCES.md#p19), arXiv Th. 11 | FCP Planar 3SAT → Roma | 変数ガジェット内の矢印指定で予算kを保存 | Romaの空きマスへの矢印指定 |

## 今後の追加単位

新しいグラフクラスを追加する際は、一般・平面・二部・平面二部、最大次数と正則性、重み・向き、目標解の入力／選択、指定の種類、予算とサイズ増加を一組として記録します。今回の索引は、収録した論文から確認できた帰着元の整理です。未記載のクラスを未解決とは扱いません。

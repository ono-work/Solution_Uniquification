# 論文の読み方
[English](READING.md) · [入口](README.ja.md)

グラフ、SAT、多項式時間帰着の基礎を学び、解の一意化の論文を初めて読む学生向けの案内です。まず[モデルの§§1–3](MODELS.ja.md)を読み、その後は関心のある問題から入れます。

| 関心 | 最初に読む箇所 | そこで分かること |
|---|---|---|
| 最適解の事前割当（PAU） | [Takashi Horiyama, Yasuaki Kobayashi, Hirotaka Ono, Kazuhisa Seto, Ryu Suzuki（AAAI 2024）](SOURCES.md#p1)、§2.2 | 頂点の包含・除外を指定する三つのモデルと、指定を満たす元の最小頂点被覆を一つにするという設定。 |
| 完全マッチングの forcing set | [Peter Adams, Mohammad Mahdian, Ebadollah S. Mahmoodian（2004）](SOURCES.md#p2)、要旨。続いて[共通手法の§1](METHODS.ja.md) | ある完全マッチングを指定し、その部分集合で他の完全マッチングを排除するという設定。 |
| 少数の手がかりでパズルを一意にする（FCP） | [Erik D. Demaine, Fermi Ma, Ariel Schvartzman, Erik Waingarten, Scott Aaronson（2018年の雑誌版）](SOURCES.md#p4)、§2.1 | 解を表す座標の一部を固定して、一意な完成を保証するという定式化。 |
| FCPの困難性の証明 | [Kei Kimura（2020）](SOURCES.md#p20)、命題3.1と定理4.2 | 高さ1のPicross 3Dへの帰着。解の全単射に加え、立方体の指定を元のSAT変数の指定に戻しても予算を超えないことが、どこで示されるか。 |

別の問題や入力制限を調べるときは、[結果表](RESULTS.ja.md)で定理を探し、[帰着元索引](REDUCTIONS.ja.md)で帰着元と保存される条件を確認できます。

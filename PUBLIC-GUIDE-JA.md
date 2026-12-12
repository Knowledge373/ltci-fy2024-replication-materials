# 図表別の再現方法

[全国納期一覧（Excel）](fy2024-insurer-payment-schedules.xlsx)　｜　[ウェブ附録](appendix/README.md)　｜　[PDF版](ltci-fy2024-supplement.pdf)　｜　[資料一覧](README.md)

納期を調べるには全国納期一覧を、収納率の分析には[本文の分析用データとプログラム（ZIP）](ltci-fy2024-data-code.zip)を使う。全国分布図とウェブ附録の追加分析には、それぞれ作図用、追加分析用のZIPを用意した。

## 本文の図表

表3Bと表4の数値は、下表からCSVで直接入手できる。表中のパスは、特に断りのない限り下記の手順で作成する `analysis-output/` からの相対パスである。

| 図表 | 内容 | 資料・出力先 |
| --- | --- | --- |
| 表1 | 納期の月配置と回数分布 | [全国納期一覧（CSV）](fy2024-insurer-payment-schedules.csv)の月別12列、年間納期回数及び研究採用分類を集計する。 |
| 図1 | [仮算定の全国分布](appendix/methods.md#s-m5) | [全国図と作図方法](NATIONAL-MAP-JA.md)。作図には国土交通省の行政区域データを用いる。 |
| 図2・[補足表S1](appendix/results.md#s1) | 収納率の分布と記述統計 | 本文用ZIPの `data/common_input_1573.csv` に保険者別の値を収録。`descriptive/` に全国と制度別の統計量を出力する。図2の画像は含まない。 |
| 図3・[補足表S4](appendix/results.md#s4) | 調整後の収納率差 | 図3Aは `cr2/TARGET12_RESULTS.csv` のうち制度に関する8係数、図3Bは `fixed_model_reconstruction/CELL16_FOUR_CONTRASTS.csv`。 |
| [補足表S2](appendix/results.md#s2) | 全国加法モデルの推定結果 | 等重みの推定値と参考区間は `cr2/TARGET12_RESULTS.csv`、年3回・年11回の係数は `cr2/ALL61_COEFFICIENTS.csv`。4種類の重み別の点推定値は `exploration/external_work/policy8_points.csv` の `target` が `all` の行。 |
| [補足表S3](appendix/results.md#s3) | 全国加法モデルの8係数の情報集中と保険者を除外したときの変化 | `fixed_model_reconstruction/` の `S3_INFLUENCE_SUMMARY.json` と `S3_ALL_DELETION_COEFFICIENTS_PP.csv`。 |
| 図4・本文Ⅲ4 | 納期回数別の調整後収納率と追加の3対比 | 下記の `run_figure4.py` で計算する。作図手順は本文用ZIPの `docs/FIGURE4_JA.md` に示した。 |
| 表2・[補足表S5](appendix/sensitivity.md#s5)・[S6](appendix/sensitivity.md#s6)・[補足S7](appendix/sensitivity.md#s7) | 比較群の選定と感度分析 | `support_selection/` に比較群を出力する。同等性検定を含む感度分析にはRを使用する。 |
| 表3A・3B | 重み別の推定と調定額上位16保険者を除いた比較 | `exploration/external_work/policy8_points.csv`。[表3Bの集計値（CSV）](table3b_common_exclusion16.csv) |
| [表4](appendix/methods.md#table4) | 仮算定ありの年12回と、仮算定なしの年9回・年10回との比較 | [表4の推定値と参考区間（CSV）](table4_additive_cell16.csv)。両対比について同等性検定は行っていない。 |

収納率の差を表す `_fraction` の列は、100倍すると本文と同じパーセントポイントになる。

## 本文の分析を実行する

本文用ZIPを展開し、`run_all.py` のあるディレクトリで次のコマンドを実行する。Pythonは3.12系を使い、出力先にはまだ存在しないディレクトリを指定する。

```bash
python -m pip install -r requirements.txt
python -B run_all.py --out ../analysis-output --scope deterministic
python -B run_figure4.py --out ../figure4-output
python -B contrast_extension/run_cell16_additional_contrasts.py --output-dir ../contrast-output
```

**表3B**　`policy8_points.csv` の `target` が `exclude_Ao_top16` の行を重み別に読む。最後の列「12回あり－8回なし」は、`annual_12` から `provisional_none` の係数を引いた値である。

**表4**　上記の最後のコマンドは実在16セルモデルの2対比を再計算し、全国加法モデルの保存値と並べて `contrast-output/ADDITIVE_CELL16_COMPARISON.csv` に出力する。全国加法モデルの点推定値を再計算した結果は `analysis-output/cr2/TWO_CONTRAST_RESULTS.csv` の `recomputed_estimate_fraction` 列にある。100倍するとパーセントポイントになる。附録の追加分析に用いた `recheck.py` でも、両モデルの推定値と参考区間を再計算できる。

**感度分析**　本文用ZIPの `sensitivity/README.md` に記載したR環境を用意し、`/path/to/R` をRの実行ファイルのパスに置き換える。次のコマンドは上記の主分析も実行する。図4と表4の比較表の作成には、それぞれ別のコマンドを用いる。

```bash
python -B run_all.py --out ../analysis-output-with-r --scope all --r-command /path/to/R
```

## ウェブ附録の追加分析

[追加分析用ZIP](ltci-fy2024-appendix-analysis.zip)には次の4表の集計値と手順を収録した。展開後の `README.md` に、表ごとに必要なファイルと実行方法を示した。

| 補足表 | 内容 | 再計算に必要な資料 |
| --- | --- | --- |
| [S-M1b](appendix/definitions.md#s-m1b) | 初回分析月別の照合 | [全国納期一覧（CSV）](fy2024-insurer-payment-schedules.csv)と[国調査の保険者別回答（CSV）](mhlw-fy2024-survey-monthly-collection-by-insurer.csv) |
| [S3a](appendix/results.md#s3a) | 仮算定の有無による収納率差の分解 | 全国納期一覧のCSVと本文用ZIP |
| [S8a](appendix/additional.md#s8a) | 月配置を区別した全国モデル | 全国納期一覧のCSVと本文用ZIP |
| [S8b](appendix/additional.md#s8b) | 分類根拠に応じて分析対象を絞った比較 | 除外対象を特定するには著者保管の分類根拠台帳が必要で、公開資料のみでは再推定できない。 |

分類方法は[附録S-M1](appendix/definitions.md)と[補足表S-M1a](appendix/definitions.md#s-m1a)に、個別照会の集計結果は[補足表S-M1c](appendix/definitions.md#s-m1c)に示した。国調査との照合に用いた資料は[国調査の回答と研究分類の違い](MHLW-SURVEY-FY2024-JA.md)にまとめた。年報原表や個別照会の原記録は同梱していない。

## 旧表番号との対応

旧本文表3は現行の表3A、旧補足表S10は表3B、旧補足表S4Aは表4に対応する。ほかの旧表番号は本文用ZIPの `docs/FIGURE_TABLE_CROSSWALK_JA.md` にまとめた。

出力の列名と単位は `OUTPUT_DICTIONARY_JA.md`、第三者の著作物と利用条件は `THIRD_PARTY_NOTICES.md` に記載した。配布ファイルの照合には [SHA256SUMS.txt](SHA256SUMS.txt)、本文用・作図用ZIPの展開後は各 `MANIFEST.sha256` を用いる。

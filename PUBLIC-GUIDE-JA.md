# 図表別の再現方法

[資料一覧](README.md)　｜　[使用データと出典](DATA-JA.md)　｜　[ウェブ附録](appendix/README.md)　｜　[旧表番号との対応](#old-tables)

本文の図表番号から、関連する資料と再計算の手順を参照できる。図2・3は元の数値を確認できるが、誌面と同じ図を描くプログラムは含めていない。

| 本文 | 参照先 |
| --- | --- |
| 表1　納期の月配置と回数分布 | [全82通りの月配置](schedules/README.md)・[集計手順](#t1) |
| 図1　仮算定の全国分布 | [島嶼を含む全国図と作図方法](NATIONAL-MAP-JA.md)・[附録S-M5](appendix/methods.md#s-m5) |
| 図2　収納率の分布 | [保険者別の値と記述統計](#f2)・[補足表S1](appendix/results.md#s1) |
| 図3　調整後の収納率差 | [全国加法モデルと実在16セルモデル](#f3)・[補足表S2](appendix/results.md#s2)・[S4](appendix/results.md#s4) |
| 図4　調整後収納率 | [図4と本文Ⅲ 4の追加3対比](#f4) |
| 表2　背景条件で絞った補助比較 | [対象の選定と推定、同等性検定](#t2)・[補足表S5](appendix/sensitivity.md#s5) |
| 表3　重み別の推定 | [全数と上位16保険者除外後](#t3)・[表3Bの数値（CSV）](table3b_common_exclusion16.csv) |
| 表4　仮算定あり年12回との比較 | [両モデルの再計算](#t4)・[表4の数値（CSV）](table4_additive_cell16.csv) |

[国調査との照合（S-M1b）](#survey-run)　｜　[共通差の分解（S3a）と月配置別の推定（S8a）](#model-run)　｜　[分類根拠別の分析（S8b）](#subset)

<a name="t1"></a>

## 表1　全国納期一覧の集計

[全国納期一覧（Excel）](fy2024-insurer-payment-schedules.xlsx)の「月別納期」シートでは、1行が1保険者に対応する。対象は全1,573保険者である。

- **表1A**　E～P列の12か月の値がすべて同じ行をまとめ、保険者数を数える。Q列の年間納期回数とR列の研究採用分類を併記し、保険者数の多い順に上位10通りを取る。割合の分母は1,573とする。
- **表1B**　Q列を列見出し、R列を行見出し、A列の研究IDの個数を値とするピボットテーブルを作る。下記の主分析を実行した場合は、`descriptive/DESCRIPTIVE_CELLS20.csv` の `n` 列でも確認できる。

<a name="main-run"></a>

## 本文の主分析

[本文用ZIP](ltci-fy2024-data-code.zip)を展開し、`run_all.py` のあるフォルダで次のコマンドを実行する。Python 3.12系を用い、各コマンドの出力先にはまだ存在しないフォルダを指定する。

```bash
python -m pip install -r requirements.txt
python -B run_all.py --out ../analysis-output --scope deterministic
```

この処理で、記述統計、全国加法モデル、重み別の推定、実在16セルモデルの4対比、比較群の選定までを実行する。以下では主分析の出力先 `analysis-output/` を起点にファイル名を示す。図4、表4の比較表、Rを用いる分析には別のコマンドを使う。

出力の単位は列名で区別する。収納率の差を比率で示す `_fraction` の値を100倍すると、論文で用いたパーセントポイント（pp）になる。`_pp` の列はそのまま読む。

<a name="f2"></a>

### 図2・補足表S1　収納率の分布

- 保険者別の収納率は本文用ZIPの `data/common_input_1573.csv` にある。[列の定義と年報の参照箇所](DATA-JA.md#model-input)を参照。
- 仮算定別の平均、中央値、分位点、収納率90％未満の保険者数は `exploration/external_work/rate_distributions.csv` の `provisional_yes`（あり）と `provisional_no`（なし）の行にある。
- [補足表S1](appendix/results.md#s1)には `descriptive/DESCRIPTIVE_NATIONAL1.csv` の全国値と、`descriptive/DESCRIPTIVE_CELLS20.csv` のうち保険者数が1以上の16区分を用いる。

<a name="f3"></a>

### 図3・補足表S2～S4　調整後の収納率差

| 対応箇所 | 主分析の出力 |
| --- | --- |
| 図3A・[S2](appendix/results.md#s2) | `cr2/TARGET12_RESULTS.csv` の12係数のうち、納期回数の7係数と仮算定の1係数を図示。年3回と年11回の係数は `cr2/ALL61_COEFFICIENTS.csv` に収録。 |
| [S3](appendix/results.md#s3) | `fixed_model_reconstruction/` の `S3_INFLUENCE_SUMMARY.json` と `S3_ALL_DELETION_COEFFICIENTS_PP.csv` で、情報の集中と、都道府県又は保険者を一つずつ除いた場合の変化を確認する。 |
| 図3B・[S4](appendix/results.md#s4) | `fixed_model_reconstruction/CELL16_FOUR_CONTRASTS.csv` の4対比。 |

S2の重み別点推定は[表3A](#t3)、S3aの納期回数別の寄与は[追加分析用ZIPの計算手順](#model-run)を参照。

<a name="f4"></a>

### 図4・本文Ⅲ 4　調整後収納率と追加の3対比

```bash
python -B run_figure4.py --out ../figure4-output
```

`figure4-output/` に次の3ファイルを出力する。画像の作成には本文用ZIPの `docs/FIGURE4_JA.md` に従い、日本語フォントを指定して `plot_figure4.py` を実行する。

| ファイル | 内容 |
| --- | --- |
| `FIGURE4_POINTS.csv` | 図4Aの16点と図4Bの2点の調整後収納率 |
| `FIGURE4_CONTRAST_LABELS.csv` | 図中の差、標準誤差、自由度、95％参考区間 |
| `CELL16_EXTRA_THREE_CONTRASTS.csv` | 仮算定なしの年10回－8回、年10回－9回、仮算定ありの年12回－10回 |

<a name="t2"></a>

### 表2・補足表S5～S6・補足S7　補助比較と感度分析

比較群の選定結果は `support_selection/RETAINED_SETS.csv` で確認できる。推定と同等性検定では、本文用ZIPに収録した対象保険者のIDを用いる。`sensitivity/README.md` に従ってR環境を用意し、`/path/to/R` にR本体又は起動スクリプトを指定する。次のコマンドは主分析も実行する。

```bash
python -B run_all.py --out ../analysis-output-with-r --scope all --r-command /path/to/R
```

結果は `analysis-output-with-r/sensitivity/` に出力される。比較群の選定で許容する背景条件の差は標準偏差（SD）、同等性検定の判定幅は収納率の差（pp）で表す。

- [S5A](appendix/sensitivity.md#s5a)の推定値は `points/` と `tost/` にある。**出力がD1－D0の場合、P1はそのまま、P2・P3は符号を反転**すると本文表2と同じ向きになる。両側の境界の対応は `OUTPUT_DICTIONARY_JA.md` を参照。
- [S5B](appendix/sensitivity.md#s5b)・[S5C](appendix/sensitivity.md#s5c)は群別の背景構成と予測範囲、[S6](appendix/sensitivity.md#s6)は同等性検定、[S7](appendix/sensitivity.md#s7)はfractional logitの計算診断を示す。判定幅ごとの結果は `tost/` の各比較の `THRESHOLDS.csv` にある。

<a name="t3"></a>

### 表3　重み別の推定

主分析の `exploration/external_work/policy8_points.csv` で、`target` が `all` の行を表3A、`exclude_Ao_top16` の行を[表3B（CSV）](table3b_common_exclusion16.csv)に用いる。表3Bではどの重みでも普通徴収現年度調定額（Ao）が上位の同じ16保険者を除く。

重みごとに `estimate_pp` の値を読む。最終列の「12回あり－8回なし」は、`annual_12` から `provisional_none` を引いて求める。差を取った後に丸める。

<a name="t4"></a>

### 表4　仮算定ありの年12回と、仮算定なしの年9回・年10回との比較

[表4のCSV](table4_additive_cell16.csv)では、仮算定なしの年9回又は年10回から、仮算定ありの年12回を引いた。年9回には6月開始と7月開始の両方を含む。この2対比は同等性検定の対象外である。

```bash
python -B contrast_extension/run_cell16_additional_contrasts.py --output-dir ../contrast-output
```

`contrast-output/ADDITIVE_CELL16_COMPARISON.csv` には、実在16セルモデルを再推定した値と全国加法モデルの保存値が並ぶ。

全国加法モデルの再計算値は、主分析の `cr2/TWO_CONTRAST_RESULTS.csv` の `recomputed_estimate_fraction` を100倍して確認する。参考区間の中心には保存値を、幅の計算には再推定した標準誤差と自由度を用いる。[附録の照合手順](appendix/methods.md#table4)に沿って両モデルの点推定値と参考区間を再計算する場合は、以下の `recheck.py` を使う。

## ウェブ附録の追加分析

[追加分析用ZIP](ltci-fy2024-appendix-analysis.zip)を別のフォルダに展開し、その中に `inputs/` を作る。以下のコマンドは追加分析用ZIPの展開先で実行する。入力ファイルは元の名前と形式のまま使う。

<a name="survey-run"></a>

### S-M1b　国調査との照合

[全国納期一覧（CSV）](fy2024-insurer-payment-schedules.csv)と[国調査の保険者別回答（CSV）](mhlw-fy2024-survey-monthly-collection-by-insurer.csv)を `inputs/` に置く。Pythonの標準ライブラリだけで実行できる。

```bash
python match_fy2024.py --input inputs --out survey_results
```

`survey_results/first_month_table.csv` が[補足表S-M1b](appendix/definitions.md#s-m1b)に対応する。表では初回分析月が8月と9月の保険者を合算している。名称の対応と照合対象外の扱いは[国調査の説明](MHLW-SURVEY-FY2024-JA.md#matching)に示した。

<a name="model-run"></a>

### S3a・S8a　共通差の分解と月配置別の比較

[全国納期一覧（CSV）](fy2024-insurer-payment-schedules.csv)と[本文用ZIP](ltci-fy2024-data-code.zip)を `inputs/` に置く。ここでは本文用ZIPを展開せずに使う。Pythonのパッケージは本文の主分析と共通である。

```bash
python recheck.py --zip inputs/ltci-fy2024-data-code.zip --schedule inputs/fy2024-insurer-payment-schedules.csv --out model_results
```

[補足表S3a](appendix/results.md#s3a)には `model_results/decomposition.csv` のうち仮算定の両区分がある年4・6・7・8・9・10回の行を用いる。`model_results/contrasts.csv` の「18セル」の2行が[補足表S8a](appendix/additional.md#s8a)に対応する。同じファイルの「加法」と「16セル」には本文表4の2対比も含まれる。

<a name="subset"></a>

### S8b　分類根拠に応じて対象を絞った場合

[補足表S8b](appendix/additional.md#s8b)では、仮算定の分類を固定したまま、[補足表S-M1a](appendix/definitions.md#s-m1a)の分類根拠に応じて分析対象を変えた。追加分析用ZIPには `S8b_sensitivity_aggregates.csv` と計算手順 `routes.py` を収録した。除外後の推定には公開していない分類根拠台帳が必要である。

<a name="old-tables"></a>

## 旧表番号と配布ファイルの照合

プログラムや出力に残る旧番号のうち、旧本文表3は表3A、旧補足表S10は表3B、旧補足表S4Aは表4に対応する。全体の対応は本文用ZIPの `docs/FIGURE_TABLE_CROSSWALK_JA.md` に示す。

[SHA256SUMS.txt](SHA256SUMS.txt)はこのファイル自身を除く配布ファイルの照合用である。一式を展開したフォルダで `sha256sum -c SHA256SUMS.txt` を実行する。本文用・作図用ZIPの展開後は、それぞれの `MANIFEST.sha256` で内容を照合できる。

[資料一覧](README.md)　｜　[使用データと出典](DATA-JA.md)　｜　[ウェブ附録の目次](appendix/README.md)

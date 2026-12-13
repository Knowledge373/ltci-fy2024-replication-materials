# 図表別の再現方法

[資料一覧](README.md)　｜　[使用データと出典](DATA-JA.md)　｜　[ウェブ附録](appendix/README.md)　｜　[旧図表番号との対応](#old-tables)

| 本文 | 計算手順と配布資料 |
| --- | --- |
| 表1　定例納期の月配置と回数分布 | [集計方法](#t1)・[全82通りの月配置](schedules/README.md#patterns) |
| 図1　仮算定の全国分布 | [島嶼を含む全国図と作図方法](NATIONAL-MAP-JA.md)・[補足S-M5](appendix/methods.md#s-m5) |
| 表2　介護保険事務調査との照合 | [照合と個別照会](#t2)・[保険者別回答の出所と名称の対応](MHLW-SURVEY-FY2024-JA.md) |
| 図2　仮算定の有無・納期回数と調整後収納率の差 | [全国加法モデルと実在16セルモデル](#f2)・[作図](#figures) |
| 図3　仮算定の有無・納期回数別の調整後収納率 | [16通りの組合せ](#f3)・[作図](#figures) |
| 表3　重み別の推定 | [4通りの重みによる7対比](#t3)・[調定額上位16保険者を除いた場合との比較](#s2c) |
| 表4　仮算定ありの年12回・年6回との比較 | [両モデルの再計算](#t4)・[表4の数値（CSV）](table4_additive_cell16.csv)・[比較群の保険者数と都道府県数](appendix/methods.md#table4) |

[補足図S1と補足表S1](#s1)　｜　[補足表S2～S4](#f2)　｜　[補足表S5・S6と補足S7](#s5)　｜　[月配置別の比較（S8a）](#monthly)　｜　[分類根拠別の分析（S8b）](#subset)

<a name="t1"></a>

## 表1　全国納期一覧の集計

[全国納期一覧（Excel）](fy2024-insurer-payment-schedules.xlsx)の「月別納期」シートでは、1行が1保険者に対応する。対象は全1,573保険者である。

- **表1A**　E～P列の12か月の値がすべて同じ行をまとめ、保険者数を数える。Q列の年間納期回数とR列の研究採用分類（仮算定の有無）を併記し、保険者数の多い順に上位10通りを取る。割合の分母は1,573とする。上位10通りの合計は1,358保険者である。
- **表1B**　Q列を列見出し、R列を行見出し、A列の研究IDの個数を値とするピボットテーブルを作る。下記の主分析を実行した場合は、`descriptive/DESCRIPTIVE_CELLS20.csv` の `n` 列でも確認できる。

<a name="t2"></a>
<a name="survey-run"></a>

## 表2　国調査との照合と個別照会

[追加分析用ZIP](ltci-fy2024-appendix-analysis.zip)を展開し、`match_fy2024.py` のあるフォルダに `inputs/` を作る。[全国納期一覧（CSV）](fy2024-insurer-payment-schedules.csv)と[国調査の保険者別回答（CSV）](mhlw-fy2024-survey-monthly-collection-by-insurer.csv)を元の名前で `inputs/` に置き、次のコマンドを実行する。照合にはPythonの標準ライブラリだけを使う。

```bash
python match_fy2024.py --input inputs --out survey_results
```

| `survey_results/` 内のファイル | 対応する集計 |
| --- | --- |
| `insurer_crosswalk.csv` | [都道府県と保険者名の照合](MHLW-SURVEY-FY2024-JA.md#matching)。1対1で対応する1,570保険者が対象。 |
| `classification_table.csv` | 表2A。国調査の月割徴収と本研究の仮算定の有無を集計。判定が異なるのは99保険者と12保険者の計111保険者。 |
| `first_month_table.csv` | [補足表S-M1b](appendix/definitions.md#s-m1b)。CSVでは初回分析月が8月と9月の保険者を分けて示し、附録では合算。 |

表2Bと[補足表S-M1c](appendix/definitions.md#s-m1c)の回答75・未回答36は、著者が保管する個別照会記録の集計である。国への回答を収めたCSVからは集計できない。

<a name="main-run"></a>

## 本文用ZIPによる主分析

[本文用ZIP](ltci-fy2024-data-code.zip)を追加分析用ZIPと別のフォルダに展開する。Python 3.12系を用い、`run_all.py` のあるフォルダで次のコマンドを実行する。各コマンドの出力先にはまだ存在しないフォルダを指定する。

```bash
python -m pip install -r requirements.txt
python -B run_all.py --out ../analysis-output --scope deterministic
```

この処理で、記述統計、全国加法モデル、重み別の推定、実在16セルモデルの固定4対比、比較群の選定までを実行する。以下では主分析の出力先 `analysis-output/` を起点にファイル名を示す。図2Cと図3の数値、画像の作成、表3・表4の比較表、Rを用いる分析にはそれぞれ別のコマンドを使う。

収納率の差は、列名の末尾が `_fraction` のときは比率で表している。100倍すると、論文で用いたパーセントポイント（pp）になる。`_pp` の列はそのまま読む。差は丸め前の値から求め、最後に表示桁数に丸める。

<a name="figures"></a>

### 図2・図3の作図と基礎数値

本文用ZIPの展開先で次のコマンドを実行する。1行目で図2C・図3等の数値をCSVに出力する。2行目は配布データから直接計算し、`figures/` に `figure2.png` と `figure3.png` を作成する。図2Bは固定4対比の組合せを読み込み、再推定した結果を保存値と照合して描く。

```bash
python -B run_figure4.py --out ../figure4-output
python -B plot_figures.py --out ../figures
```

`run_figure4.py` と一部の出力ファイル名には旧図番号が残っている。作図にはNoto Sans CJK JPの標準と太字を用いる。フォントを自動で検出できない場合は、2行目に `--regular /path/NotoSansCJK-Regular.ttc --bold /path/NotoSansCJK-Bold.ttc` を加え、実際のファイルの場所を指定する。詳しくは本文用ZIP内の `docs/FIGURE4_JA.md` を参照。

<a name="f2"></a>

### 図2　調整後収納率の差

| 対応箇所 | 推定した内容 | 出力ファイル |
| --- | --- | --- |
| 図2A・[補足表S2](appendix/results.md#s2) | 全国加法モデルの仮算定なし－あり | 主分析の `cr2/TARGET12_RESULTS.csv` の `provisional_none` |
| 図2B・[補足表S4A](appendix/results.md#s4a) | 実在16セルモデルで計算前に固定した4対比 | 主分析の `fixed_model_reconstruction/CELL16_FOUR_CONTRASTS.csv` |
| 図2C・[補足表S4B](appendix/results.md#s4b) | 既存の結果を見た後に選択した3対比 | `figure4-output/CELL16_EXTRA_THREE_CONTRASTS.csv` |

図2Cは、仮算定なしの年10回－8回、年10回－9回、仮算定ありの年12回－10回の順に並ぶ。補足表S4の両群都道府県数は `overlap_prefectures`、両群がある都道府県内の保険者数は `positive_overlap_n` と `negative_overlap_n` で確認できる。

- **補足表S2**　A1の重み別点推定は主分析の `exploration/external_work/policy8_points.csv` で、`target` が `all` の行を用いる。A2・Bの制度8係数と背景4係数は `cr2/TARGET12_RESULTS.csv`、年3回と年11回の係数は `cr2/ALL61_COEFFICIENTS.csv` にある。
- **[補足表S3](appendix/results.md#s3)**　主分析の `fixed_model_reconstruction/` 内の `S3_INFLUENCE_SUMMARY.json` と `S3_ALL_DELETION_COEFFICIENTS_PP.csv` で、情報の集中と、都道府県又は保険者を一つずつ除いた場合の係数の変化を確認する。
- **[補足表S3a](appendix/results.md#s3a)**　[追加分析の手順](#model-run)に従って、仮算定の共通差を納期回数別に分解する。

<a name="f3"></a>
<a name="f4"></a>

### 図3　仮算定の有無と納期回数の16通りの組合せ

`figure4-output/FIGURE4_POINTS.csv` の `panel` が `a` の16行を用いる。`adjusted_rate_percent` は調整後収納率（％）、`offset_pp` は仮算定なし・年8回の調整後収納率（95.1703％）との差、`insurer_count` は各組合せの保険者数である。保険者がいない4区分は図中に点を置かない。

`panel` が `b` の2行は[補足S-M2](appendix/methods.md#s-m2)の全国加法モデルによる仮算定あり・なしの調整後収納率である。`figure4-output/FIGURE4_CONTRAST_LABELS.csv` の `no10_minus_yes12` は本文表4Aの実在16セルモデルの差、`no_minus_yes` は本文図2Aの共通差に対応する。

<a name="s1"></a>

### 補足図S1・補足表S1　調整前の収納率

- [補足図S1](appendix/results.md#figure-s1)の各点は、本文用ZIPの `data/common_input_1573.csv` の `collection_ratio_fraction` を100倍した値である。分布の集計では各保険者を等しく扱う。[列の定義と年報の参照箇所](DATA-JA.md#model-input)も参照。
- 仮算定別の平均、中央値、分位点、収納率90％未満の保険者数は主分析の `exploration/external_work/rate_distributions.csv` の `provisional_yes`（あり）と `provisional_no`（なし）の行にある。調整前の平均の差（なし－あり）は＋0.111ppで、図2Aの調整後の差は＋0.591ppである。
- [補足表S1](appendix/results.md#s1)には `descriptive/DESCRIPTIVE_NATIONAL1.csv` の全国値と、`descriptive/DESCRIPTIVE_CELLS20.csv` のうち保険者数が1以上の16区分を用いる。

<a name="model-run"></a>

## 追加分析用ZIPによる再計算

[追加分析用ZIP](ltci-fy2024-appendix-analysis.zip)の展開先で、`inputs/` に[全国納期一覧（CSV）](fy2024-insurer-payment-schedules.csv)と[本文用ZIP](ltci-fy2024-data-code.zip)を置く。ここでは本文用ZIPを展開せずに使う。[主分析](#main-run)と同じPython環境で次のコマンドを実行する。

```bash
python recheck.py --zip inputs/ltci-fy2024-data-code.zip --schedule inputs/fy2024-insurer-payment-schedules.csv --out model_results
```

本文表3・表4と補足表S3a・S8aの結果を `model_results/` に出力する。補足表S3aには `decomposition.csv` のうち仮算定の両区分がある年4・6・7・8・9・10回の行を用いる。

<a name="t3"></a>

### 表3　全国加法モデルの重み別の推定

`table3_weights.csv` には7対比を4通りの重みで推定した結果が並ぶ。列は左から保険者等重み、普通徴収現年度調定額、年度末第1号被保険者数、代理量の順である。[重みの定義と原資料](DATA-JA.md#annual)も参照。

上3行は仮算定なし－あり、年9回－8回、年10回－8回の共通係数である。下4行は、仮算定なしの年9回・年10回から、仮算定ありの年12回又は年6回を引いた差である。等重み列の下4行は本文表4の全国加法モデルの点推定に一致する。

<a name="s2c"></a>

### 補足表S2C　調定額上位16保険者を除いた場合との比較

[補足表S2C](appendix/results.md#s2c)では、[主分析](#main-run)の `exploration/external_work/policy8_points.csv` の `target` が `all` の行を全数、`exclude_Ao_top16` の行を[除外後の推定（CSV）](table3b_common_exclusion16.csv)に用いる。どの重みでも、普通徴収現年度調定額の上位16保険者を除いた。

各重みで `estimate_pp` の値を読む。補足表S2Cの最終列「12回あり－8回なし」は、`annual_12` から `provisional_none` を引いて求める。本文表3の下4行と差を取る向きが異なる。

<a name="t4"></a>

### 表4　仮算定ありの年12回・年6回との比較

`table4_additive_cell16.csv` が[表4のCSV](table4_additive_cell16.csv)に対応する。Aは仮算定ありの年12回（168保険者）、Bは年6回（169保険者）を比較対象とした。年9回は開始月を問わず、年6回の仮算定ありには11通りの月配置を含めた。

- 各段で、仮算定なしの年9回（167保険者）又は年10回（268保険者）から比較対象を引く。各対比につき全国加法モデルと実在16セルモデルの2行、合わせて8行である。4対比は事後に選択し、多重性の調整や同等性検定は行っていない。
- `table4_groups.csv` には両群の保険者数、都道府県数、両群がある都道府県数とその中の保険者数を収録した。[標準誤差・自由度と比較群の集計](appendix/methods.md#table4)に詳しい計算方法を記した。

表4Aの2対比は本文用ZIPでも確認できる。次のコマンドを本文用ZIPの展開先で実行する。

```bash
python -B contrast_extension/run_cell16_additional_contrasts.py --output-dir ../contrast-output
```

`contrast-output/ADDITIVE_CELL16_COMPARISON.csv` には、実在16セルモデルを再推定した値と全国加法モデルの保存値が並ぶ。全国加法モデルの再計算値は主分析の `cr2/TWO_CONTRAST_RESULTS.csv` にある。`recomputed_estimate_fraction` を100倍して確認する。両モデルの点推定と区間を一括して再計算するには、上記の [`recheck.py`](#model-run) を用いる。

<a name="monthly"></a>

### 補足表S8a　納期の月配置を区別した場合

`S8a_monthly_contrasts.csv` の5行が[補足表S8a](appendix/additional.md#s8a)の5対比に対応する。全国18セルモデルでは、仮算定なしの年8回と年9回をそれぞれ7月開始の毎月納付とそれ以外に分けた。いずれも事後分析である。

例えば、仮算定なしの年10回から年9回を引いた差は、[図2C](#f2)では年9回の全167保険者を比較対象として＋0.096pp、補足表S8aでは7月開始の毎月納付の157保険者を比較対象として＋0.097ppとなる。

<a name="subset"></a>

### 補足表S8b　分類根拠に応じて対象を絞った場合

[補足表S8b](appendix/additional.md#s8b)では、仮算定の分類を固定したまま、[補足表S-M1a](appendix/definitions.md#s-m1a)の分類根拠に応じて分析対象を変えた。追加分析用ZIPには `S8b_sensitivity_aggregates.csv` と計算手順 `routes.py` を収録した。除外後の推定には公開していない分類根拠台帳が必要である。

<a name="s5"></a>

## 補足表S5・S6と補足S7　補助比較と感度分析

比較群の選定結果は[主分析](#main-run)の `support_selection/RETAINED_SETS.csv` で確認できる。推定と同等性検定では、本文用ZIPに収録した対象保険者のIDを用いる。`sensitivity/README.md` に従ってR環境を用意し、`/path/to/R` にR本体又は起動スクリプトを指定する。次のコマンドは本文用ZIPの展開先で実行する。主分析も実行される。

```bash
python -B run_all.py --out ../analysis-output-with-r --scope all --r-command /path/to/R
```

結果は `analysis-output-with-r/sensitivity/` に出力される。比較群の選定で許容する背景条件の差は標準偏差（SD）、同等性検定の判定幅は収納率の差（pp）で表す。

- [補足表S5A](appendix/sensitivity.md#s5a)の推定値は `points/` と `tost/` にある。出力がD1－D0の場合、P1はそのまま、P2・P3は符号を反転すると補足表S5Aと同じ向きになる。両側の境界の対応は本文用ZIPの `OUTPUT_DICTIONARY_JA.md` を参照。
- [補足表S5B](appendix/sensitivity.md#s5b)・[S5C](appendix/sensitivity.md#s5c)は群別の背景構成と予測範囲、[S6](appendix/sensitivity.md#s6)は同等性検定、[補足S7](appendix/sensitivity.md#s7)はfractional logitの計算診断を示す。判定幅ごとの結果は `tost/` の各比較の `THRESHOLDS.csv` にある。

<a name="old-tables"></a>

## 旧図表番号と配布ファイルの照合

| 旧番号・ファイル名 | 現在の掲載箇所 |
| --- | --- |
| 旧図2、旧図3 | 調整前の分布は補足図S1、調整後の差は本文図2。 |
| 旧図4、`FIGURE4_POINTS.csv` | 16通りの組合せは本文図3、全国加法モデルの調整後収納率は補足S-M2。 |
| 旧表2の補助比較 | 補足表S5A。本文表2は国調査との照合と個別照会。 |
| 旧表3A、旧表3B（旧補足表S10） | 重み別の比較は本文表3。上位16保険者の除外前後は補足表S2C。 |
| 旧表4（旧補足表S4A） | 本文表4A。年6回との比較を本文表4Bに掲載。 |

本文用ZIPの `docs/FIGURE_TABLE_CROSSWALK_JA.md` にも旧図表番号と各分析の対応を記した。

[SHA256SUMS.txt](SHA256SUMS.txt)はこのファイル自身を除く配布ファイルの照合用である。一式を展開したフォルダで `sha256sum -c SHA256SUMS.txt` を実行する。本文用・作図用ZIPの展開後は、それぞれの `MANIFEST.sha256` で内容を照合できる。

[資料一覧](README.md)　｜　[使用データと出典](DATA-JA.md)　｜　[ウェブ附録の目次](appendix/README.md)

# 図表別の再現方法

[ウェブ附録トップ](README.md)　｜　[使用データと出典](DATA-JA.md)　｜　[分析方法と補足図表](appendix/README.md)　｜　[配布ファイルと旧図表番号の照合](#old-tables)

| 本文 | 計算手順と配布資料 |
| --- | --- |
| 表1　定例納期の月配置と回数分布 | [集計方法](#t1)・[全82通りの月配置](schedules/README.md#patterns) |
| 図1　仮算定の全国分布 | [島嶼を含む全国図と作図方法](NATIONAL-MAP-JA.md)・[補足S-M5](appendix/methods.md#s-m5) |
| 表2　介護保険事務調査との照合 | [照合と個別照会](#t2)・[保険者別回答の出所と名称の対応](MHLW-SURVEY-FY2024-JA.md) |
| 図2　仮算定の有無・納期回数と調整後収納率の差 | [全国加法モデルと実在16セルモデル](#f2)・[作図](#figures) |
| 図3　仮算定の有無・納期回数別の調整後収納率差（仮算定なし・年8回基準） | [16通りの組合せと基準との差](#f3)・[作図](#figures) |
| 表3　重み別の推定 | [4通りの重みによる7対比](#t3)・[調定額上位16保険者を除いた場合との比較](#s2c) |
| 表4　仮算定ありの年12回・年6回との比較 | [両モデルの再計算](#t4)・[表4の数値（CSV）](table4_additive_cell16.csv)・[比較群の保険者数と都道府県数](appendix/methods.md#table4) |

[補足図S1と補足表S1](#s1)　｜　[補足表S2～S4](#f2)　｜　[補助比較（S5）](#s5)　｜　[同等性検定（S6）](#s6)　｜　[数値診断（S7）](#s7)　｜　[月配置別の比較（S8a）](#monthly)　｜　[分類根拠別の分析（S8b）](#subset)　｜　[調整対象別の比較（S8c）](#s8c)

実行手順　[主分析](#main-run)　｜　[図2・図3の作図](#figures)　｜　[表3・表4、補足表S3a・S8aの追加分析](#model-run)　｜　[補足表S8c](#s8c)　｜　[Rを用いる分析](#s5)

<a name="t1"></a>

## 表1　全国納期一覧の集計

[全国納期一覧（Excel）](fy2024-insurer-payment-schedules.xlsx)の「月別納期」シートでは、1行が1保険者に対応する。対象は全1,573保険者である。

- **表1A**　E～P列の12か月の並びが一致する行をまとめ、保険者数の多い順に上位10通りを選ぶ。年間納期回数（Q列）と研究採用分類（仮算定の有無、R列）を併記する。割合の分母は1,573保険者で、上位10通りの合計は1,358保険者である。
- **表1B**　Q列を列見出し、R列を行見出し、A列の研究IDの個数を値とするピボットテーブルを作る。下記の主分析を実行した場合は、`descriptive/DESCRIPTIVE_CELLS20.csv` の `n` 列でも確認できる。

<a name="t2"></a>
<a name="survey-run"></a>

## 表2　国調査との照合と個別照会

**表2A・補足表S-M1b**　[追加分析用ZIP](ltci-fy2024-appendix-analysis.zip)を展開し、`match_fy2024.py` のあるフォルダに `inputs/` を作る。[全国納期一覧（CSV）](fy2024-insurer-payment-schedules.csv)と[国調査の保険者別回答（CSV）](mhlw-fy2024-survey-monthly-collection-by-insurer.csv)を元の名前で `inputs/` に置き、Python 3.12系で次のコマンドを実行する。照合には標準ライブラリだけを使う。出力先には新しいフォルダ名を指定する。

```bash
python match_fy2024.py --input inputs --out survey_results
```

| `survey_results/` 内のファイル | 対応する集計 |
| --- | --- |
| `insurer_crosswalk.csv` | 見出しを除く全1,574行のうち、表2Aの集計対象は[1対1で照合](MHLW-SURVEY-FY2024-JA.md#matching)した1,570保険者（一致1,459、不一致111）。旧くすのき広域連合と構成3市の4行は「照合結果」が空欄である。 |
| `classification_table.csv` | 表2A。国調査で該当・本研究で仮算定なしが99保険者、国調査で非該当・本研究で仮算定ありが12保険者。 |
| `first_month_table.csv` | [補足表S-M1b](appendix/definitions.md#s-m1b)。CSVでは初回分析月が8月と9月の保険者を分けて示し、附録では合算。 |

**表2B・[補足表S-M1c](appendix/definitions.md#s-m1c)**　111保険者への個別照会の[集計表](MHLW-SURVEY-FY2024-JA.md#inquiries)に、回答77保険者と未確認34保険者の内訳を示す。照会の原記録は非公開のため、配布資料からは再集計できない。

<a name="main-run"></a>

## 主分析用ZIPの実行方法

[主分析用ZIP](ltci-fy2024-data-code.zip)を追加分析用ZIPと別のフォルダに展開する。Python 3.12系を用い、`run_all.py` のあるフォルダで次のコマンドを実行する。各コマンドの出力先にはまだ存在しないフォルダを指定する。

```bash
python -m pip install -r requirements.txt
python -B run_all.py --out ../analysis-output --scope deterministic
```

主分析の出力先 `analysis-output/` には、記述統計、全国加法モデル、重み別の推定、実在16セルモデルの固定4対比、比較群の選定結果を保存する。以下、主分析のファイル名はこのフォルダを起点に示す。図2C・図3の数値の出力、作図、表3・表4の比較表の作成、Rを用いる分析は別途実行する。

収納率差の列名が `_fraction` で終わる場合は100倍してパーセントポイント（pp）に換算する。`_pp` で終わる場合はそのまま読む。差は丸め前の値から求め、最後に表示桁数に丸める。

<a name="figures"></a>

### 図2・図3の作図と基礎数値

主分析用ZIPの展開先で次のコマンドを実行する。1行目は図2C・図3等の数値をCSVに出力する。2行目は配布データから直接計算し、`../figures/` に `figure2.png` と `figure3.png` を作成する。図2Bは固定4対比の組合せを読み込み、再推定した結果を保存値と照合して描く。

```bash
python -B run_figure4.py --out ../figure4-output
python -B plot_figures.py --out ../figures
```

`run_figure4.py` と一部の出力ファイル名には旧図番号が残っている。作図にはNoto Sans CJK JPの標準と太字を用いる。フォントを自動で検出できない場合は、2行目に `--regular /path/NotoSansCJK-Regular.ttc --bold /path/NotoSansCJK-Bold.ttc` を加え、実際のファイルの場所を指定する。詳しくは主分析用ZIP内の `docs/FIGURE4_JA.md` を参照。

<a name="f2"></a>

### 図2　仮算定の有無・納期回数と調整後収納率の差

| 対応箇所 | 推定した内容 | 出力ファイル |
| --- | --- | --- |
| 図2A・[補足表S2](appendix/results.md#s2) | 全国加法モデルの仮算定なし－あり | 主分析の `cr2/TARGET12_RESULTS.csv` の `provisional_none` |
| 図2B・[補足表S4A](appendix/results.md#s4a) | 実在16セルモデルで計算前に固定した4対比 | 主分析の `fixed_model_reconstruction/CELL16_FOUR_CONTRASTS.csv` |
| 図2C・[補足表S4B](appendix/results.md#s4b) | 既存の結果を見た後に選択した3対比 | `figure4-output/CELL16_EXTRA_THREE_CONTRASTS.csv` |

図2Aの差は、[主分析](#main-run)で得た `provisional_none` 行の `estimate_fraction`（0.005908365…）を100倍し、小数第3位に丸めた＋0.591ppである。

図2Cの最初の2対比は仮算定なしの年10回－8回と年10回－9回、最後は仮算定ありの年12回－10回である。補足表S4の両群都道府県数は `overlap_prefectures`、両群がある都道府県内の保険者数は `positive_overlap_n` と `negative_overlap_n` で確認できる。

- **補足表S2**　A1の重み別点推定は主分析の `exploration/external_work/policy8_points.csv` で、`target` が `all` の行を用いる。A2・Bの制度8係数と背景4係数は `cr2/TARGET12_RESULTS.csv`、年3回と年11回の係数は `cr2/ALL61_COEFFICIENTS.csv` にある。
- **[補足表S3](appendix/results.md#s3)**　主分析の `fixed_model_reconstruction/` 内の `S3_INFLUENCE_SUMMARY.json` と `S3_ALL_DELETION_COEFFICIENTS_PP.csv` で、情報の集中と、都道府県又は保険者を一つずつ除いた場合の係数の変化を確認する。
- **[補足表S3a](appendix/results.md#s3a)**　[追加分析の手順](#model-run)に従って、仮算定の共通差を納期回数別に分解する。

<a name="f3"></a>
<a name="f4"></a>

### 図3　仮算定の有無・納期回数別の調整後収納率差（仮算定なし・年8回基準）

[作図用の数値を出力](#figures)し、`figure4-output/FIGURE4_POINTS.csv` の `panel` が `a` の16行を用いる。各点の値は `offset_pp`、保険者数は `insurer_count` にある。保険者がいない4区分には点を置かない。

`offset_pp` は、各組合せの調整後収納率（`adjusted_rate_percent`）から仮算定なし・年8回の調整後収納率（`origin_percent`）を引いた値である。基準の収納率は図注に95.170％と示し、差の計算には丸め前の値を用いた。

`panel` が `b` の2行は[補足S-M2](appendix/methods.md#s-m2)の全国加法モデルによる仮算定あり・なしの調整後収納率である。`figure4-output/FIGURE4_CONTRAST_LABELS.csv` の `no10_minus_yes12` は本文表4Aの実在16セルモデルの差、`no_minus_yes` は本文図2Aの共通差に対応する。

<a name="s1"></a>

### 補足図S1・補足表S1　調整前の収納率

- [補足図S1](appendix/results.md#figure-s1)の各点は、主分析用ZIPの `data/common_input_1573.csv` の `collection_ratio_fraction` を100倍した値である。分布の集計では各保険者を等しく扱う。[列の定義と年報の参照箇所](DATA-JA.md#model-input)も参照。
- 仮算定別の平均、中央値、分位点、収納率90％未満の保険者数は主分析の `exploration/external_work/rate_distributions.csv` の `provisional_yes`（あり）と `provisional_no`（なし）の行にある。調整前の平均の差（なし－あり）は＋0.111ppで、図2Aの調整後の差は＋0.591ppである。
- [補足表S1](appendix/results.md#s1)には `descriptive/DESCRIPTIVE_NATIONAL1.csv` の全国値と、`descriptive/DESCRIPTIVE_CELLS20.csv` のうち保険者数が1以上の16区分を用いる。

<a name="model-run"></a>

## 追加分析用ZIPによる再計算

[追加分析用ZIP](ltci-fy2024-appendix-analysis.zip)の展開先で、`inputs/` に[全国納期一覧（CSV）](fy2024-insurer-payment-schedules.csv)と[主分析用ZIP](ltci-fy2024-data-code.zip)を置く。ここでは主分析用ZIPを展開せずに使う。[主分析](#main-run)と同じPython環境で次のコマンドを実行する。

```bash
python recheck.py --zip inputs/ltci-fy2024-data-code.zip --schedule inputs/fy2024-insurer-payment-schedules.csv --out model_results
```

[補足表S8c](#s8c)は同じ入力を使い、別のコマンドで再計算する。上のコマンドは本文表3・表4と補足表S3a・S8aの結果を `model_results/` に出力する。補足表S3aには、出力ファイル `decomposition.csv`（追加分析用ZIPの `S3a_decomposition.csv`）のうち仮算定の両区分がある年4・6・7・8・9・10回の行を用いる。保険者数は「あり／なし」の順に示し、同じ納期回数での差は「なし－あり」で求めた。

<a name="t3"></a>

### 表3　全国加法モデルの重み別の推定

[追加分析](#model-run)で出力する `table3_weights.csv` には、7対比を4通りの重みで推定した結果が並ぶ。推定値の列は左から保険者等重み、普通徴収の現年度調定額（Ao）、年度末第1号被保険者数（N）、代理量（N×Ao/T）の順である。Tは普通徴収と特別徴収の現年度調定額の合計である（[重みの定義](DATA-JA.md#weights)・[原資料](DATA-JA.md#annual)）。

上3行は仮算定なし－あり、年9回－8回、年10回－8回の共通係数である。下4行は、仮算定なしの年9回・年10回から、仮算定ありの年12回又は年6回を引いた差である。等重み列の下4行は本文表4の全国加法モデルの点推定に一致する。

本文Ⅲの7で示した保険者規模別の調定額と調整前の収納率差は、[主分析](#main-run)の次の出力にある。

| 本文の数値 | 出力ファイル | 行と列 |
| --- | --- | --- |
| 年度末第1号被保険者数が上位4分の1の393保険者で、全国の普通徴収現年度調定額の81.72％を占めた。 | `exploration/institution_size/size_quartiles.csv` | `size_quartile` が `Q4` の行の `n` と `ordinary_assessed_share_national_pct` |
| 普通徴収現年度調定額で重み付けした調整前の収納率差（仮算定なし－あり）は−0.034ppであった。 | `exploration/weights/RAW_COMPARISONS8.csv` | `scheme` が `ordinary_current_assessment`、`contrast` が `no_minus_yes` の行の `raw_difference_pp` |

<a name="s2c"></a>

### 補足表S2C　調定額上位16保険者を除いた場合との比較

[補足表S2C](appendix/results.md#s2c)では、[主分析](#main-run)の `exploration/external_work/policy8_points.csv` の `target` が `all` の行を全数、`exclude_Ao_top16` の行を[除外後の推定（CSV）](table3b_common_exclusion16.csv)に用いる。普通徴収の現年度調定額が多い順（同額の場合は研究IDの昇順）に上位1％に当たる16保険者を除き、4通りの重みすべてで同じ1,557保険者を対象とした。

各重みで `estimate_pp` の値を読む。補足表S2Cの最終列「12回あり－8回なし」は、`annual_12` から `provisional_none` を引いて求める。本文表3の下4行と差を取る向きが異なる。

<a name="t4"></a>

### 表4　仮算定ありの年12回・年6回との比較

[追加分析](#model-run)の出力ファイル `table4_additive_cell16.csv` は[表4のCSV](table4_additive_cell16.csv)と照合できる。比較対象は、表4Aが仮算定ありの年12回（168保険者）、表4Bが仮算定ありの年6回（169保険者、月配置11通り）である。

- 仮算定なしの年9回（開始月を問わず167保険者）又は年10回（268保険者）の調整後収納率から比較対象の調整後収納率を引く。4対比を全国加法モデルと実在16セルモデルで推定した計8行を収録した。4対比は事後に選び、多重性の調整や同等性検定は行っていない。
- `table4_groups.csv` には両群の保険者数、都道府県数、両群がある都道府県数とその中の保険者数を収録した。[標準誤差・自由度と比較群の集計](appendix/methods.md#table4)に詳しい計算方法を記した。

表4Aの2対比は主分析用ZIPでも確認できる。次のコマンドを主分析用ZIPの展開先で実行する。

```bash
python -B contrast_extension/run_cell16_additional_contrasts.py --output-dir ../contrast-output
```

`contrast-output/ADDITIVE_CELL16_COMPARISON.csv` には、実在16セルモデルを再推定した値と全国加法モデルの保存値が並ぶ。全国加法モデルの再計算値は主分析の `cr2/TWO_CONTRAST_RESULTS.csv` にある。`recomputed_estimate_fraction` を100倍して確認する。両モデルの点推定と区間を一括して再計算するには、上記の [`recheck.py`](#model-run) を用いる。

<a name="monthly"></a>

### 補足表S8a　納期の月配置を区別した場合

[追加分析](#model-run)で出力する `S8a_monthly_contrasts.csv` の5行が[補足表S8a](appendix/additional.md#s8a)の5対比に対応する。全国18セルモデルでは、仮算定なしの年8回と年9回をそれぞれ7月から毎月納期を設ける保険者とそれ以外に分けた。いずれも事後分析である。

例えば、仮算定なしの年10回から年9回を引いた差は、[図2C](#f2)では開始月を問わず年9回の167保険者と比較した＋0.096ppである。補足表S8aでは、7月から毎月納期を設ける年9回の157保険者との比較で＋0.097ppとなる。

<a name="subset"></a>

### 補足表S8b　分析対象と仮算定の分類を変えた場合

[補足表S8b](appendix/additional.md#s8b)の表中では、仮算定の分類を固定したまま、[補足表S-M1a](appendix/definitions.md#s-m1a)の分類根拠に応じて分析対象を変えた。追加分析用ZIPで対象別の集計値（`S8b_sensitivity_aggregates.csv`）と計算手順（`routes.py`）を確認できる。除外対象の特定と再推定には、著者が保管する非公開の分類根拠台帳が必要である。

電話とメールで回答が一時異なった1件については、①該当行のみを除外した場合、②全1,573件を残して該当行の `provisional_none` を1（なし）から0（あり）に変更した場合のそれぞれで、全国加法モデルと実在16セルモデルを再推定した。該当行の特定には著者保管の照会記録が必要である。この2通りの結果は補足表S8bの表下に示し、上記CSVには含めていない。

<a name="s8c"></a>

### 補足表S8c　調整に用いる保険者の範囲と収納率差

[追加分析の準備](#model-run)と同じ2ファイルを `inputs/` に置く。[追加分析用ZIP](ltci-fy2024-appendix-analysis.zip)の展開先で次のコマンドを実行する。出力先には新しいフォルダ名を指定する。

```bash
python compare_s8c.py --input inputs --out s8c_results
```

`s8c_results/S8c.md` は[補足表S8c](appendix/additional.md#s8c)の表本体である。`s8c_results/comparisons.csv` の18行は対比ごとに表の上から6行ずつ並ぶ。表の左列から順に年9回－年12回、年10回－年12回、年10回－年9回の推定値を収録した。全国18セルの3対比は[補足表S8a](#monthly)の第2・5・4行に順に対応する。

「前者数」「後者数」は比較する各群の保険者数、「保険者総数」は調整に用いた全保険者数である。差・標準誤差・参考区間の単位はパーセントポイント。表には等重みの推定値を用いた。CSV末列の調定額加重差は点推定のみで、等重みの参考区間を適用できない。

<a name="s5"></a>

## 補足表S5・S6と補足S7　補助比較と感度分析

同じ都道府県で背景の近い保険者を選び、3通りの比較（P1～P3）を行った。比較相手を選ぶ際に許容する背景変数の差を「支持幅」といい、各変数の標準偏差（SD）を単位とする。同等性検定の「判定幅」は収納率差について設定し、単位はパーセントポイント（pp）である。[主分析](#main-run)の `support_selection/RETAINED_SETS.csv` に選定結果を示す。以下の推定と検定には主分析用ZIPに収録した対象保険者のIDを使う。

### Rを用いる分析の実行方法

[主分析用ZIP](ltci-fy2024-data-code.zip)の `sensitivity/README.md` に従って、R・stats 4.6.1、fwildclusterboot 0.14.3、dqrng 0.4.1を用意する。主分析用ZIPの展開先で次のコマンドを実行する。`/path/to/R` にはR本体又はその起動スクリプトを指定する。`Rscript` は使用できない。

```bash
python -B run_all.py --out ../analysis-output-with-r --scope all --r-command /path/to/R
```

このコマンドは主分析も実行する。以下のファイル名は `analysis-output-with-r/sensitivity/` を起点とする。

### 補足表S5　補助比較の結果

- [S5A](appendix/sensitivity.md#s5a)のOLS差は `tost/`（0.5SDのP1・P3は `points/`）の各条件の `OLS_COEFFICIENTS.csv` で、`term` が `D` の行の `estimate_pp` を読む。fractional logitの差は `points/` の `FRACTIONAL_FIT_DIAGNOSTICS.csv` の `delta_pp` を用いる。出力上の差（D＝1の群－D＝0の群）は、P1ではそのまま、P2・P3では符号を反転して掲載した。
- [S5B](appendix/sensitivity.md#s5b)の群別の背景構成は `SUPPORT_COMPOSITION_FRESH.json` にある。
- [S5C](appendix/sensitivity.md#s5c)のD＝0・D＝1は、他の変数を固定し、対象保険者全員の制度群指標Dをそれぞれ0・1に置き換えた場合を示す。P1～P3の予測範囲と100％超の件数は `tost/` の各条件の `FIT_DIAGNOSTICS.csv`（0.5SDのP1・P3は `points/` の各条件の `OLS_PREDICTION_DIAGNOSTICS.csv`）にある。[補足S-M3](appendix/methods.md#s-m3)に比較ごとのDの定義を記した。

<a name="s6"></a>

### 補足表S6　同等性検定の判定と片側p値

[上記のコマンド](#s5)で、支持幅1SDのP1・P2・P3と0.5SDのP2について両片側検定を行う。収納率差の判定幅は±0.01～±2.00ppを0.01pp刻みとした。4条件で各200幅、計800幅について、下側と上側の計1,600境界を検定する。

`RUN_SUMMARY.json` の `status` が `COMPLETE_FULL_FIXED_SUPPORT`、`fresh_TOST_widths` が800、`fresh_TOST_boundaries` が1,600であることを確認する。出力先は順に `tost/P1/`、`tost/P2/`、`tost/P3/`、`tost/P2_k0p5/` である。

| [補足表S6](appendix/sensitivity.md#s6)の項目 | 各条件のファイル | 読み方 |
| --- | --- | --- |
| 判定幅と判定 | `THRESHOLDS.csv`（200行） | `delta_pp` が判定幅、`tost_status` が通過（PASS）・非通過（NONPASS）・保留（HOLD）を示す。 |
| 下側・上側の片側p値 | `BOUNDARIES.csv`（400行） | `j` は判定幅（pp）の100倍、`side` は下側（lower）又は上側（upper）。代表6幅は `j` が5、10、25、50、100、200の行から `official_p_unchanged` を読む。 |
| 実使用数と保留の理由 | 同上 | `actual_M` は実使用数、`diagnostic_hold` は保留の有無、`hold_reasons` はその理由を示す。 |

P2・P3は差の向きを反転するため、掲載時に上下の境界を入れ替え、対応する側のp値をそのまま用いる。どちらかの境界で診断上の保留があれば保留を優先する。保留がなければ、丸め前の片側p値が両境界とも1/60未満のときに通過とし、その他は非通過とする。詳細は[補足S-M3](appendix/methods.md#s-m3)・[S-M4](appendix/methods.md#s-m4)と主分析用ZIPの `OUTPUT_DICTIONARY_JA.md` を参照。

<a name="s7"></a>

### 補足S7　fractional logitの数値診断

[補足S7](appendix/sensitivity.md#s7)では、[Rを用いる分析](#s5)の出力のうち、`points/` 内の6条件（P1～P3の各1SD・0.5SD）を用いる。例えばP2のフォルダ名は `P2_k1` と `P2_k0p5` である。

各条件の `FRACTIONAL_FIT_DIAGNOSTICS.csv` で収束と正規化スコアを、`FRACTIONAL_PREDICTION_DIAGNOSTICS.csv` で観測制度下・D＝0・D＝1の予測値を確認できる。推定した係数から収納率差を再計算した検算結果は `FRACTIONAL_RECONSTRUCTION_FRESH.json` にある。

<a name="old-tables"></a>

## 旧図表番号と配布ファイルの照合

`FIGURE4_POINTS.csv` のパネルaは本文図3、パネルbは補足S-M2に対応する。配布資料に残る旧図表番号と現行の掲載箇所は、主分析用ZIPの `docs/FIGURE_TABLE_CROSSWALK_JA.md` で照合できる。

[SHA256SUMS.txt](SHA256SUMS.txt)はこのファイル自身を除く配布ファイルの照合用である。一式を展開したフォルダで `sha256sum -c SHA256SUMS.txt` を実行する。主分析用ZIPと全国図作図用ZIPの展開後は、それぞれの `MANIFEST.sha256` で内容を照合できる。

[ウェブ附録トップ](README.md)　｜　[使用データと出典](DATA-JA.md)　｜　[分析方法と補足図表の目次](appendix/README.md)

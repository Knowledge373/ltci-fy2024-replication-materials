# ウェブ附録（スマホ版）

**介護保険料の普通徴収における仮算定・納期回数と現年度収納率の関連**  
―2024年度の全1,573介護保険者の納期一覧と横断分析―

[通常版](../README.md)　｜　[全国納期一覧](#find)　[補足図表](#more)  
[本文の図表から探す](#figures)　[データと再現手順](#files)

[補足表S8c　納期の比較](appendix/additional.md#s8c)  
[補足表S8d　都道府県除外感度分析](appendix/additional.md#s8d)  
[補足表S8d　都道府県除外感度分析](appendix/additional.md#s8d)  
[補足表S9　納期変更と所得照会の10事例](appendix/cases.md#s9)

[通読・印刷用PDF（全16頁）](../ltci-fy2024-supplement.pdf)　｜　[補足図表の目次](appendix/README.md)　｜　[全国図](NATIONAL-MAP-JA.md)　｜　[図表別の再現方法](PUBLIC-GUIDE-JA.md)

<a name="find"></a>

## 全国納期一覧

2024年度の第1号被保険者の普通徴収について、全1,573保険者の仮算定の有無と定例納期の回数・月配置を一覧にした。納期の月配置は82通りであった。

**市区町村ごとの納期**  
[保険者名から探す](../schedules/insurers.md)  
[広域保険者の構成市町村から探す](../schedules/areas.md)

**納期回数と月配置の組合せ**  
[納期回数別の月配置](schedules/README.md#patterns)  
[分析月と実際の納期限の関係](schedules/README.md#months)

**保険者別のデータ**  
[Excel](../fy2024-insurer-payment-schedules.xlsx)　[CSV](../fy2024-insurer-payment-schedules.csv)　[各列の定義](DATA-JA.md#schedule-columns)

<a name="more"></a>

## 分析方法と補足図表

[仮算定の判定基準](appendix/definitions.md#s-m1)　｜　[初回分析月が6月の359保険者の分類根拠](appendix/definitions.md#s-m1a)

国の介護保険事務調査への回答と本研究の分類が異なった111保険者に照会し、2026年12月25日までに83保険者について文書により定例納期の仮算定の有無を確認し、83保険者すべてで本研究の分類と一致した。残る28保険者は未確認である。

[国調査との照合](MHLW-SURVEY-FY2024-JA.md#comparison)　｜　[照会事項と回答の数え方](appendix/definitions.md#inquiry-method)　｜　[回答状況の内訳](appendix/definitions.md#s-m1c)

**[S8a](appendix/additional.md#s8a)**　毎月納期を設ける場合の年8回・年9回・年10回・年12回の比較

**[S8b](appendix/additional.md#s8b)**　分類根拠に応じて対象を絞った分析と、電話とメールで回答が一時異なった1件の除外・再分類

**[S8c](appendix/additional.md#s8c)**　仮算定なしの7月開始・年9回と6月開始・年10回、仮算定ありの4月開始・年12回の比較（各対比で調整対象を6通りに変更）

**[S8d](appendix/additional.md#s8d)**　年9回－年12回の都道府県除外感度分析（113通り）

**[S9](appendix/cases.md#s9)**　納期の変更と所得照会に関する10事例と出典

**年9回の比較対象**　本文図2・表4では、仮算定なしの年9回は開始月を問わず167保険者とした。補足表S8a・S8cでは、このうち[7月から翌3月まで毎月納期を設ける157保険者](schedules/README.md#filter)に限った。S8cでは比較条件に応じて対象をさらに絞った。

<a name="figures"></a>

## 本文の図表から探す

[表1](#fig-t1)　[図1](#fig-f1)　[表2](#fig-t2)　[図2](#fig-f2)　[図3](#fig-f3)　[表3](#fig-t3)　[表4](#fig-t4)

<a name="fig-t1"></a>

### 表1　定例納期の主な月配置と仮算定の有無別にみた納期回数

[全82通りの内訳](schedules/README.md#patterns)  
集計・推定手順　[月別・回数別の集計](PUBLIC-GUIDE-JA.md#t1)

<a name="fig-f1"></a>

### 図1　普通徴収における仮算定の全国分布（2024年度）

[島嶼を含む全国図](NATIONAL-MAP-JA.md)・[A2判PDF](../national_map_fy2024_print.pdf)  
集計・推定手順　[作図方法と出所](NATIONAL-MAP-JA.md#map-source)

<a name="fig-t2"></a>

### 表2　介護保険事務調査への回答と定例納期の仮算定の有無

[A　国調査との照合](MHLW-SURVEY-FY2024-JA.md#comparison)・[B　個別照会への回答状況](MHLW-SURVEY-FY2024-JA.md#inquiries)  
集計・推定手順　[照合と個別照会](PUBLIC-GUIDE-JA.md#t2)

<a name="fig-f2"></a>

### 図2　仮算定の有無・納期回数と調整後収納率の差

[調整前の分布](appendix/results.md#figure-s1)・[全国加法モデル](appendix/results.md#s2)・[実在16セルモデル](appendix/results.md#s4)  
集計・推定手順　[各対比の推定](PUBLIC-GUIDE-JA.md#f2)

<a name="fig-f3"></a>

### 図3　仮算定の有無・納期回数別の調整後収納率差（仮算定なし・年8回基準）

[16通りの組合せと保険者数](appendix/results.md#s1)  
集計・推定手順　[基準との差と作図](PUBLIC-GUIDE-JA.md#f3)

<a name="fig-t3"></a>

### 表3　重み別にみた全国加法モデルの調整後収納率差

[年4～7回と年8回の比較](appendix/results.md#s2a1)・[調定額上位16保険者を除いた場合](appendix/results.md#s2c)  
集計・推定手順　[4通りの重みによる推定](PUBLIC-GUIDE-JA.md#t3)

<a name="fig-t4"></a>

### 表4　仮算定なしの年9回・年10回と仮算定ありの年12回・年6回の比較

[推定値](appendix/methods.md#table4)・[比較群の内訳](appendix/methods.md#table4-groups)・[CSV](../table4_additive_cell16.csv)  
集計・推定手順　[両モデルの推定](PUBLIC-GUIDE-JA.md#t4)

<a name="files"></a>

## データと再現手順

[使用データと出典](DATA-JA.md)　｜　[公開資料で確認できる範囲](appendix/sources.md#materials)　｜　[ファイルの照合（SHA-256）](PUBLIC-GUIDE-JA.md#checksums)

**表1**　展開不要

[全国納期一覧（Excel）](../fy2024-insurer-payment-schedules.xlsx)から[月配置と納期回数を集計する](PUBLIC-GUIDE-JA.md#t1)。

**図1**　[全国図作図用ZIP](../ltci-fy2024-map-reproduction.zip)

国土交通省の[行政区域データ](NATIONAL-MAP-JA.md#map-source)を別途取得する。

**図2・図3、補足表S1～S4（S3aを除く）**　[主分析用ZIP](../ltci-fy2024-data-code.zip)

[主解析](PUBLIC-GUIDE-JA.md#main-run)と[図2・図3の作図](PUBLIC-GUIDE-JA.md#figures)を別々に実行する。

**補足表S5・S6、補足S7**　[主分析用ZIP](../ltci-fy2024-data-code.zip)

[Rを用いる分析](PUBLIC-GUIDE-JA.md#s5)の手順に従う。

**表2A・補足表S-M1b**　[追加分析用ZIP](../ltci-fy2024-appendix-analysis.zip)

[全国納期一覧CSV](../fy2024-insurer-payment-schedules.csv)と[国調査の保険者別回答CSV](../mhlw-fy2024-survey-monthly-collection-by-insurer.csv)を用いる。[照合手順](PUBLIC-GUIDE-JA.md#survey-run)

**表3・表4、補足表S3a・S8a・S8c・S8d**　[追加分析用ZIP](../ltci-fy2024-appendix-analysis.zip)

[全国納期一覧CSV](../fy2024-insurer-payment-schedules.csv)と[主分析用ZIP](../ltci-fy2024-data-code.zip)（未展開）を使う。[表3・表4・S3a・S8a](PUBLIC-GUIDE-JA.md#model-run)・[S8c](PUBLIC-GUIDE-JA.md#s8c)・[S8d](PUBLIC-GUIDE-JA.md#s8d)は別々に実行する。

[表2B・補足表S-M1c](appendix/definitions.md#s-m1c)の再集計には個別照会の原記録が、[補足表S8b](PUBLIC-GUIDE-JA.md#subset)の除外・再分類を再現するには分類根拠台帳や照会記録が必要である。これらの原資料は公開していない。

[引用と利用上の注意](DATA-JA.md#use)　｜　[SHA-256一覧](../SHA256SUMS.txt)

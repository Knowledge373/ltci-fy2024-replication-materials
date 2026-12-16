# ウェブ附録

**介護保険料の普通徴収における仮算定・納期回数と現年度収納率の関連**  
―2024年度の全1,573介護保険者の納期一覧と横断分析―

## 全国納期一覧

[保険者名から探す](schedules/insurers.md)　｜　[納期回数から探す](schedules/README.md#patterns)　｜　[広域保険者の構成市町村から探す](schedules/areas.md)

2024年度の第1号被保険者の普通徴収について、全国1,573保険者の定例納期を月配置別にまとめた（全82通り）。[Excel](fy2024-insurer-payment-schedules.xlsx)・[CSV](fy2024-insurer-payment-schedules.csv)には、保険者ごとに仮算定の有無、年間の納期回数、納期を設けた月を収録した。[一覧の見方](DATA-JA.md#schedule-columns)

一覧には主解析で用いた分類を示す。[仮算定の判定根拠と照会結果](appendix/definitions.md#s-m1a)と、[分析対象や分類を変えた場合の推定結果](appendix/additional.md#s8b)を併せて掲載した。

## 分析方法と補足図表

[節・図表番号から探す](appendix/README.md)　｜　[通読・印刷用PDF（全16頁）](ltci-fy2024-supplement.pdf)

- [仮算定の判定基準](appendix/definitions.md#s-m1)と[初回分析月が6月の359保険者の分類根拠](appendix/definitions.md#s-m1a)
- 介護保険事務調査との[照合結果（本文表2A）](MHLW-SURVEY-FY2024-JA.md#comparison)と[111保険者への個別照会（本文表2B）](MHLW-SURVEY-FY2024-JA.md#inquiries)
- [仮算定なしの年9回・年10回と、仮算定ありの年12回・年6回との比較（本文表4）](appendix/methods.md#table4)
- [毎月納期を設ける場合の年8回・9回・10回・12回の比較（補足表S8a）](appendix/additional.md#s8a)
- [分類根拠に応じた対象の絞り込みと、回答が一時異なった1件の除外・再分類（補足表S8b）](appendix/additional.md#s8b)
- [年9回・年10回・年12回の比較で調整に用いる保険者の範囲を変えた結果（補足表S8c）](appendix/additional.md#s8c)
- [納期の変更と所得照会に関する10事例（補足表S9）](appendix/cases.md#s9)

## 本文の図表から探す

| 本文 | 関連資料 | 集計・推定手順 |
| --- | --- | --- |
| 表1　納期の月配置 | [全82通りの内訳](schedules/README.md#patterns) | [月別・回数別の集計](PUBLIC-GUIDE-JA.md#t1) |
| 図1　仮算定の全国分布 | [島嶼を含む全国図](NATIONAL-MAP-JA.md)・[A2判PDF](national_map_fy2024_print.pdf) | [作図方法と出所](NATIONAL-MAP-JA.md#map-source) |
| 表2　国調査との照合 | [設問と保険者別回答](MHLW-SURVEY-FY2024-JA.md)・[個別照会の回答状況](appendix/definitions.md#s-m1c) | [保険者の照合](PUBLIC-GUIDE-JA.md#t2) |
| 図2　調整後収納率差 | [調整前の分布](appendix/results.md#figure-s1)・[全国加法モデル](appendix/results.md#s2)・[実在16セルモデル](appendix/results.md#s4) | [各対比の推定](PUBLIC-GUIDE-JA.md#f2) |
| 図3　仮算定なし・年8回との差 | [16通りの組合せと保険者数](appendix/results.md#s1) | [基準との差と作図](PUBLIC-GUIDE-JA.md#f3) |
| 表3　重み別の推定 | [年4～7回と年8回の比較](appendix/results.md#s2a1)・[調定額上位16保険者を除いた場合](appendix/results.md#s2c) | [4通りの重みによる推定](PUBLIC-GUIDE-JA.md#t3) |
| 表4　仮算定ありとの比較 | [推定値](appendix/methods.md#table4)・[比較群の内訳](appendix/methods.md#table4-groups)・[CSV](table4_additive_cell16.csv) | [両モデルの推定](PUBLIC-GUIDE-JA.md#t4) |

## データと再現手順

[使用データと出典](DATA-JA.md)　｜　[図表別の再現方法](PUBLIC-GUIDE-JA.md)　｜　[ファイルの照合（SHA-256）](SHA256SUMS.txt)

- [主分析用ZIP](ltci-fy2024-data-code.zip)　分析用データ、図2・図3の作図、主分析と補助比較
- [追加分析用ZIP](ltci-fy2024-appendix-analysis.zip)　国調査との照合（表2A）、表3・表4と補足表S3a・S8a・S8cの再計算
- [全国図作図用ZIP](ltci-fy2024-map-reproduction.zip)　行政区域と保険者の対応表、作図用コード

表3・表4と補足表S3a・S8a・S8cを再計算するには、追加分析用ZIPを展開し、主分析用ZIP（未展開）と全国納期一覧のCSVを入力に使う。[必要なファイルと実行手順](PUBLIC-GUIDE-JA.md#model-run)　｜　[補足表S8cの再計算](PUBLIC-GUIDE-JA.md#s8c)

本文表2Bの再集計には個別照会の原記録が必要である。補足表S8bで対象を絞るには分類根拠台帳、回答が一時異なった1件を特定するには照会記録を要する。いずれも著者が保管し、公開していない。[図表ごとに公開資料で確認できる範囲](appendix/sources.md#materials)

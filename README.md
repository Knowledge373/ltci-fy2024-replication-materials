# 論文補足資料

**介護保険料の普通徴収における仮算定・納期回数と現年度収納率の関連**  
―2024年度の全1,573介護保険者の納期一覧と横断分析―

[全国納期一覧（Excel）](fy2024-insurer-payment-schedules.xlsx)　｜　[CSV](fy2024-insurer-payment-schedules.csv)　｜　[ウェブ附録（PDF・全13頁）](ltci-fy2024-supplement.pdf)　｜　[附録の目次](appendix/README.md)

## 保険者ごとの納期を調べる

第1号被保険者の介護保険料について、全国1,573保険者の普通徴収の定例納期と仮算定の有無をまとめた。対象は2024年4月から2025年3月まで。Excelの「月別納期」シートでは、1は納期あり、0は納期なしを示す。

[保険者名から探す](schedules/insurers.md)　｜　[納期回数から探す（全82通りの月配置）](schedules/README.md#patterns)　｜　[市町村名から広域保険者を調べる](NATIONAL-MAP-JA.md#areas)

[補足表S8a](appendix/additional.md#s8a)で比較した仮算定なしの代表的な日程には、[7月～翌2月の年8回](schedules/insurers.md#p-000111111110)、[7月～翌3月の年9回](schedules/insurers.md#p-000111111111)、[6月～翌3月の年10回](schedules/insurers.md#p-001111111111)がある。

## 本文の図表と関連資料

| 本文 | 附録・資料 | 集計・推定の手順 |
| --- | --- | --- |
| 表1　定例納期の月配置と回数 | [仮算定の判定方法](appendix/definitions.md#s-m1)・[全国納期一覧の読み方](DATA-JA.md#schedule-columns) | [月別・回数別の集計](PUBLIC-GUIDE-JA.md#t1) |
| 図1　仮算定の全国分布 | [島嶼を含む全国図](NATIONAL-MAP-JA.md) | [作図方法と出所](NATIONAL-MAP-JA.md#map-source) |
| 表2　介護保険事務調査との照合 | [国調査の保険者別回答](MHLW-SURVEY-FY2024-JA.md)・[著者による個別照会の集計](appendix/definitions.md#s-m1c) | [1対1の照合](PUBLIC-GUIDE-JA.md#t2) |
| 図2　仮算定の有無・納期回数と調整後収納率の差 | [調整前の分布](appendix/results.md#figure-s1)・[全国加法モデル](appendix/results.md#s2)・[実在16セルモデル](appendix/results.md#s4) | [各対比の推定](PUBLIC-GUIDE-JA.md#f2) |
| 図3　仮算定の有無・納期回数別の調整後収納率差（仮算定なし・年8回基準） | [16通りの組合せと保険者数](appendix/results.md#s1)・[基準の収納率](appendix/methods.md#s-m2) | [基準との差と作図](PUBLIC-GUIDE-JA.md#f3) |
| 表3　重み別の推定 | [調定額上位16保険者を除いた場合との比較](appendix/results.md#s2c) | [4通りの重みによる推定](PUBLIC-GUIDE-JA.md#t3) |
| 表4　仮算定ありの年12回・年6回との比較 | [推定値と比較対象](appendix/methods.md#table4)・[表4の数値（CSV）](table4_additive_cell16.csv)・[月配置を区別した追加分析](appendix/additional.md#s8a) | [両モデルの再計算](PUBLIC-GUIDE-JA.md#t4) |

[補助比較と感度分析](appendix/sensitivity.md)　｜　[同等性検定の結果](appendix/sensitivity.md#s6)　｜　[同等性検定の再現方法](PUBLIC-GUIDE-JA.md#s6)

## 分析の再現

[使用データと出典](DATA-JA.md)　｜　[図表別の再現方法](PUBLIC-GUIDE-JA.md)　｜　[ファイルの照合（SHA-256）](SHA256SUMS.txt)

- [本文の分析用データとコード（ZIP）](ltci-fy2024-data-code.zip)　全国の主分析、図2・図3の作成、補助比較、感度分析
- [照合と追加分析（ZIP）](ltci-fy2024-appendix-analysis.zip)　表2A・表3・表4と補足表S-M1b・S3a・S8aの再計算
- [全国図の作図資料（ZIP）](ltci-fy2024-map-reproduction.zip)　行政区域と保険者の対応表、作図用コード

主分析は公開データから再計算できる。表2Bの回答・未回答の集計には照会記録を、補足表S8bで分析対象を絞る際には分類根拠台帳を用いた。これらの原記録と論文本文は収録していない。詳しくは[公開資料と著者保管資料](appendix/sources.md#materials)を参照。

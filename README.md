# 論文補足資料

**介護保険料の普通徴収における仮算定・納期回数と現年度収納率の関連**  
―2024年度の全1,573介護保険者の納期一覧と横断分析―

[全国納期一覧（Excel）](fy2024-insurer-payment-schedules.xlsx)　｜　[CSV](fy2024-insurer-payment-schedules.csv)　｜　[ウェブ附録（PDF・全13頁）](ltci-fy2024-supplement.pdf)　｜　[附録の目次](appendix/README.md)

## 全国納期一覧

第1号被保険者の介護保険料について、2024年4月から2025年3月までの普通徴収の定例納期と、仮算定の有無を保険者別に収録した。Excelの「月別納期」シートでは、1は納期あり、0は納期なしを表す。

[保険者名から探す](schedules/insurers.md)　｜　[納期の月配置から探す（全82通り）](schedules/README.md#patterns)　｜　[市町村と保険者の対応](NATIONAL-MAP-JA.md#areas)

## 本文の図表と関連資料

| 本文 | 関連資料 |
| --- | --- |
| 表1・図1　定例納期と仮算定の全国分布 | [判定方法](appendix/definitions.md#s-m1)・[島嶼を含む全国図](NATIONAL-MAP-JA.md) |
| 表2　介護保険事務調査との照合 | [国調査の保険者別回答](MHLW-SURVEY-FY2024-JA.md)・[著者による個別照会の集計](appendix/definitions.md#s-m1c) |
| 図2・図3　調整後の収納率差と制度別の収納率 | [調整前の分布](appendix/results.md#figure-s1)・[全国の推定結果](appendix/results.md#s2)・[補助比較と感度分析](appendix/sensitivity.md) |
| 表3　重み別の推定 | [調定額上位16保険者を除いた場合との比較](appendix/results.md#s2c) |
| 表4　仮算定ありの年12回・年6回との比較 | [推定値と比較対象](appendix/methods.md#table4)・[表4の数値（CSV）](table4_additive_cell16.csv)・[月配置を区別した追加分析](appendix/additional.md#s8a) |

## 分析の再現

[使用データと出典](DATA-JA.md)　｜　[図表別の再現方法](PUBLIC-GUIDE-JA.md)　｜　[ファイルの照合（SHA-256）](SHA256SUMS.txt)

- [本文の分析用データとコード（ZIP）](ltci-fy2024-data-code.zip)　全国の主分析、図2・図3の作成、補助比較、感度分析
- [照合と追加分析（ZIP）](ltci-fy2024-appendix-analysis.zip)　表2A・表3・表4と補足表S-M1b・S3a・S8aの再計算
- [全国図の作図資料（ZIP）](ltci-fy2024-map-reproduction.zip)　行政区域と保険者の対応表、作図用コード

公開データから主分析を再計算できる。表2Bの回答・未回答の内訳は著者保管の照会記録、補足表S8bの一部の保険者を除いた推定は分類根拠台帳を用いた。これらの原記録と論文本文は収録していない。[公開資料と著者保管資料](appendix/sources.md#materials)に再現できる範囲を示した。

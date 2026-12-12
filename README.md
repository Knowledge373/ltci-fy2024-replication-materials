# 論文補足資料

**介護保険料の普通徴収における仮算定・納期回数と現年度収納率の関連**  
―2024年度の全1,573介護保険者の納期一覧と横断分析―

第1号被保険者の介護保険料について、2024年度（2024年4月～2025年3月）の全国納期一覧、ウェブ附録、分析の再現に用いるデータとコードを掲載する。

## 全国納期一覧

[保険者別の一覧（Excel）](fy2024-insurer-payment-schedules.xlsx)　｜　[CSV](fy2024-insurer-payment-schedules.csv)　｜　[保険者名を画面で探す](schedules/insurers.md)

Excelの「月別納期」シートで都道府県と保険者名を選ぶと、4月から翌3月までの定例納期と仮算定の有無を確認できる。月別の欄は **1が納期あり、0が納期なし** を表す。

本文表1Aには、採用する保険者が多い上位10通りの月配置を示した。[月配置の一覧（全82通り）](schedules/README.md#patterns)で年間の納期回数を選び、各行の保険者数を押すと、同じ月に納期を設けた保険者を都道府県別に確認できる。

## ウェブ附録

[PDFを開く（全12頁）](ltci-fy2024-supplement.pdf)　｜　[節・表番号から読む](appendix/README.md)

| 本文の参照箇所 | 関連資料 |
| --- | --- |
| Ⅱ 1・2　資料と定義 | [仮算定の判定基準](appendix/definitions.md#s-m1)・[6月に初回納期を設けた保険者の分類根拠](appendix/definitions.md#s-m1a) |
| Ⅲ 1　全国分布 | [図1で省略した島嶼を含む全国図](NATIONAL-MAP-JA.md)・[行政区域と保険者の対応](NATIONAL-MAP-JA.md#areas) |
| Ⅲ 2　国調査との照合 | [介護保険事務調査の保険者別回答](MHLW-SURVEY-FY2024-JA.md)・[著者による個別照会の集計](appendix/definitions.md#s-m1c) |
| Ⅲ 3～7　収納率の分析 | [推定方法](appendix/methods.md)・[全国の集計と推定値](appendix/results.md)・[感度分析と同等性検定](appendix/sensitivity.md)・[追加分析](appendix/additional.md) |

## 分析の再現

[使用データと出典](DATA-JA.md)　｜　[図表別の再現方法](PUBLIC-GUIDE-JA.md)　｜　[配布ファイルの照合用一覧（SHA-256）](SHA256SUMS.txt)

- [本文の分析用データとコード（ZIP）](ltci-fy2024-data-code.zip)には、保険者別の収納率、調定額、背景変数などを収録した。全国納期一覧の「研究ID」で照合できる。
- [ウェブ附録の追加分析（ZIP）](ltci-fy2024-appendix-analysis.zip)には、補足表S-M1b・S3a・S8a・S8bの集計値と計算手順を収録した。
- [全国図の作図資料（ZIP）](ltci-fy2024-map-reproduction.zip)には、行政区域と保険者の対応表と作図コードを収録した。

全1,573保険者を対象とする主分析と補足表S-M1b・S3a・S8aは公開資料から再計算できる。補足表S8bのうち、一部の保険者を除いた推定には、対象を特定するために著者保管の分類根拠台帳が必要となる。

論文本文、分類根拠台帳、個別照会の原記録は収録していない。資料の収集から各保険者の分類に至る過程をどこまで確認できるかは、[ウェブ附録の最終頁](appendix/sources.md#materials)に記した。

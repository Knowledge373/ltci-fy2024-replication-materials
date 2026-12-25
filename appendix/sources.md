# 資料と文献

**[スマホ版](../mobile/appendix/sources.md)**　｜　[ウェブ附録トップ](../README.md)　｜　[分析方法と補足図表の目次](README.md)　｜　[図表別の再現方法](../PUBLIC-GUIDE-JA.md)　｜　[PDF（該当箇所 14頁）](../ltci-fy2024-supplement.pdf)

<a name="materials"></a>

## 公開資料と著者保管資料

[全国納期一覧](../fy2024-insurer-payment-schedules.xlsx)、[分析用の固定入力データ](../DATA-JA.md#model-input)（1,573保険者・15列）、変数辞書、コードを公開した。[図表別の再現方法](../PUBLIC-GUIDE-JA.md)に必要なファイルと手順を示す。

| 対象 | 公開資料で確認できる範囲 |
| --- | --- |
| 全数の主解析、本文[表3](../PUBLIC-GUIDE-JA.md#t3)・[表4](../PUBLIC-GUIDE-JA.md#t4)、補足表[S3a](results.md#s3a)・[S8a](additional.md#s8a)・[S8c](additional.md#s8c) | 分析データとコードから再計算できる。 |
| [本文表2A](../PUBLIC-GUIDE-JA.md#survey-run)・[補足表S-M1b](definitions.md#s-m1b) | [国調査の保険者別回答](../mhlw-fy2024-survey-monthly-collection-by-insurer.csv)と全国納期一覧から再集計できる。 |
| [本文表2B](../MHLW-SURVEY-FY2024-JA.md#inquiries)・[補足表S-M1c](definitions.md#s-m1c) | 個別照会の集計を掲載した。原記録は非公開で、公開資料だけでは再集計できない。 |
| [補足表S8b](additional.md#s8b) | 144保険者を除いた場合と334保険者を除いた場合の集計値と計算手順を公開した。除外対象の特定には分類根拠台帳が、電話とメールで回答が一時異なった1件の特定には照会記録が必要である。 |

著者は分類根拠台帳と個別照会の原記録を保管している。公開資料から分類根拠を直接確認できない保険者もあるため、資料収集から分類までの全工程を公開資料だけで再現することはできない。[補足表S-M1a](definitions.md#s-m1a)の電話照会12件は著者の確認記録に基づき、回答内容の独立検証は行っていない。照会先の数は、送信履歴、フォームの記録、返信等を保険者単位で照合して集計した。

[主分析用ZIP](../ltci-fy2024-data-code.zip)にソフトウェアの版と数値設定を、[追加分析用ZIP](../ltci-fy2024-appendix-analysis.zip)に本文表2A・表3・表4等のコードを収録した。全国加法モデルのCR2は、clubSandwich 0.7.0〔[Pustejovsky（2026）](#references)〕の計算法をPythonに移植した。実在16セルモデルの推定と全国加法モデルの8係数の診断では、計算手順の一部を当時の分析仕様から再構成した。計算方法と照合範囲は主分析用ZIPの `PROVENANCE_JA.md` に示す。

[年報の参照箇所](../DATA-JA.md#annual)は変数ごとに示した。年報第14・17・2表のIDは順に[000040491696](https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040491696&fileKind=0)、[000040491699](https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040491699&fileKind=0)、[000040491650](https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040491650&fileKind=0)である。

以下に条例参考例と分析方法・ソフトウェアに関する文献を示す。その他の引用文献は本文に掲げた。

<a name="references"></a>

## ウェブ附録の引用文献

厚生労働省老健局介護保険計画課（2024）「[介護保険条例参考例について](https://www.mhlw.go.jp/content/001194252.pdf#page=23)」『介護保険最新情報』Vol.1199，2024年1月19日，参考例第18条，p.11（PDF p.23）。

Djogbenou, A. A., MacKinnon, J. G. and Nielsen, M. Ø. (2019) “Asymptotic theory and wild bootstrap inference with clustered errors,” Journal of Econometrics, 212(2), 393–412.

Fischer, A. and Roodman, D. (2021) fwildclusterboot: Fast Wild Cluster Bootstrap Inference for Linear Regression Models, v0.14.3.

Lakens, D. (2017) “Equivalence Tests: A Practical Primer for t Tests, Correlations, and Meta-Analyses,” Social Psychological and Personality Science, 8(4), 355–362.

MacKinnon, J. G., Nielsen, M. Ø. and Webb, M. D. (2023) “Leverage, influence, and the jackknife in clustered regression models: Reliable inference using summclust,” The Stata Journal, 23(4), 942–982.

Papke, L. E. and Wooldridge, J. M. (1996) “Econometric methods for fractional response variables with an application to 401(k) plan participation rates,” Journal of Applied Econometrics, 11(6), 619–632.

Pustejovsky, J. E. (2026) clubSandwich: Cluster-Robust (Sandwich) Variance Estimators with Small-Sample Corrections, v0.7.0.

R Core Team (2026a) “binom.test: Exact Binomial Test,” R 4.6.1付属文書。

R Core Team (2026b) “glm: Fitting Generalized Linear Models; glm.control: Auxiliary for Controlling GLM Fitting; family: Family Objects for Models,” R 4.6.1付属文書。

---

[前へ　月配置と分類根拠に着目した追加分析](additional.md)　｜　[分析方法と補足図表の目次](README.md)　｜　[次へ　納期の変更と所得照会に関する10事例](cases.md#s9)

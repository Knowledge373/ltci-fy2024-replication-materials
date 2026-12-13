# 資料と文献

[ウェブ附録トップ](../README.md)　｜　[分析方法と補足図表の目次](README.md)　｜　[図表別の再現方法](../PUBLIC-GUIDE-JA.md)　｜　[PDF（該当箇所 13頁）](../ltci-fy2024-supplement.pdf)

<a name="materials"></a>

## 公開資料と著者保管資料

このウェブ附録には、[全国納期一覧](../fy2024-insurer-payment-schedules.xlsx)、[分析用の固定入力データ](../DATA-JA.md#model-input)（1,573件・15列）、変数辞書、解析コードを収録した。本文・附録の図表と各資料の対応、旧図表番号との対応は、[図表別ガイド（PUBLIC-GUIDE-JA.md）](../PUBLIC-GUIDE-JA.md)に示す。

国調査の保険者別回答は[CSV形式](../mhlw-fy2024-survey-monthly-collection-by-insurer.csv)で公開した。[本文表2B](../MHLW-SURVEY-FY2024-JA.md#inquiries)と[補足表S-M1c](definitions.md#s-m1c)は、著者が各保険者に個別に照会した記録の集計である。

統計解析に用いたソフトウェアの版と数値設定は[主分析用ZIP](../ltci-fy2024-data-code.zip)に示す。全国加法モデルのCR2は、clubSandwich 0.7.0〔[Pustejovsky（2026）](#references)〕の計算法をPythonに移植した。実在16セルモデルの推定と全国加法モデルの8係数の診断では、計算手順の一部を当時の分析仕様から再構成した。計算方法と照合範囲は[主分析用ZIP](../ltci-fy2024-data-code.zip)の`PROVENANCE_JA.md`に示す。

全数の主解析と補足表[S-M1b](definitions.md#s-m1b)・[S3a](results.md#s3a)・[S8a](additional.md#s8a)は公開資料から再計算できる。[追加分析用ZIP](../ltci-fy2024-appendix-analysis.zip)には、[本文表2Aの集計](../PUBLIC-GUIDE-JA.md#survey-run)と[本文表3](../PUBLIC-GUIDE-JA.md#t3)・[表4の推定](../PUBLIC-GUIDE-JA.md#t4)に用いるコードも収録した。補足表[S8b](additional.md#s8b)は除外後の集計値と手順を公開した。除外する保険者の特定には分類根拠台帳が必要なため、除外後の結果は公開資料だけでは再推定できない。

分類根拠台帳と個別照会の原記録は著者が保管し、公開していない。保険者によっては分類根拠を直接確認できる公開URLがなく、資料収集から分析用データの作成までの全工程は公開資料だけでは再現できない。

[年報原表との照合先](../DATA-JA.md)は再現資料に示す。年報第14・17・2表のIDは順に[000040491696](https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040491696&fileKind=0)、[000040491699](https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040491699&fileKind=0)、[000040491650](https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040491650&fileKind=0)である。

附録で用いたソフトウェアの文献を以下に示す。条例参考例は参照条文を示すために再掲した。その他の文献は本文の引用文献に示す。

<a name="references"></a>

## ウェブ附録の引用文献

厚生労働省老健局介護保険計画課（2024）『[介護保険条例参考例について](https://www.mhlw.go.jp/content/001194252.pdf#page=23)』介護保険最新情報 Vol.1199，2024年1月19日，参考例第18条，p.11（PDF p.23）。

Pustejovsky, J. E. (2026) clubSandwich: Cluster-Robust (Sandwich) Variance Estimators with Small-Sample Corrections, v0.7.0.

R Core Team (2026a) “binom.test: Exact Binomial Test,” R 4.6.1付属文書。

R Core Team (2026b) “glm: Fitting Generalized Linear Models; glm.control: Auxiliary for Controlling GLM Fitting; family: Family Objects for Models,” R 4.6.1付属文書。

---

[前へ　月配置と分類根拠に着目した追加分析](additional.md)　｜　[分析方法と補足図表の目次](README.md)　｜　[図表別の再現方法](../PUBLIC-GUIDE-JA.md)

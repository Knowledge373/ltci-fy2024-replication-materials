# 資料と文献

**[スマホ版](../mobile/appendix/sources.md)**　｜　[ウェブ附録トップ](../README.md)　｜　[分析方法と補足図表の目次](README.md)　｜　[図表別の再現方法](../PUBLIC-GUIDE-JA.md)　｜　[PDF（該当箇所 14頁）](../ltci-fy2024-supplement.pdf)

<a name="materials"></a>

## 公開資料と著者保管資料

[全国納期一覧](../fy2024-insurer-payment-schedules.xlsx)、[分析用の固定入力データ](../DATA-JA.md#model-input)（1,573保険者・15列）、変数辞書、コードを公開した。[図表別の再現方法](../PUBLIC-GUIDE-JA.md)に必要なファイルと手順を示す。

| 対象 | 公開資料で確認できる範囲 |
| --- | --- |
| 全数の主解析、本文[表3](../PUBLIC-GUIDE-JA.md#t3)・[表4](../PUBLIC-GUIDE-JA.md#t4)、補足表[S3a](results.md#s3a)・[S8a](additional.md#s8a)・[S8c](additional.md#s8c)・[S8d](additional.md#s8d) | 分析データとコードから再計算できる。 |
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


<a name="body-references"></a>

## 本文に引用した公的資料へのリンク

以下のリンクと最終確認日は、本研究で参照した当時の記録である。最終確認日は現在のリンクの到達性を保証するものではない。

- 伊野町・吾北村・本川村合併協議会（2004）『合併協定書関係資料』，p.15（PDF p.17）。[PDF](https://www.town.ino.kochi.jp/igh/siryo/kyoteisiryo.pdf#page=17)（2026年12月26日確認）。
- 会計検査院（2024）『マイナンバー制度における地方公共団体による情報照会の実施状況について』2024年5月，図表2-10，別図表3。[報告書](https://report.jbaudit.go.jp/org/r05/ZUIJI1/2023-r05-Z1000-0.htm)（2026年12月13日最終確認）。
- 柏市（2026）「介護保険料の通知と納付方法（特別徴収・普通徴収）」2026年4月1日更新。[公表資料](https://www.city.kashiwa.lg.jp/kourei/kaigo/kaigohoken/hokenryo/hokenryo.html)（2026年12月15日最終確認）。
- 熊本市オンブズマン（2021）「苦情申立ての趣旨に一部沿った事例（全文）」『令和2年度（2020年度）熊本市オンブズマン運営状況の報告』別掲資料，（4）「介護保険料の特別徴収」市からの回答，p.27。[PDF](https://www.city.kumamoto.jp/ombudsman/kiji00335991/5_35991_277717_up_NV8Q6IBC.pdf)（2026年12月15日最終確認）。
- 甲賀市（2021）「国民健康保険税・介護保険料の納付回数が変わります」『広報こうか』第354号，2021年3月1日，p.26。[PDF](https://www.city.koka.lg.jp/secure/27384/P26-27.pdf)（2026年12月13日最終確認）。
- 厚生労働省（2021）「意見照会の集約結果について」介護保険システム等標準化検討会（第1回）資料2，2021年8月18日，p.17（PDF p.18）。[PDF](https://www.mhlw.go.jp/content/12512000/000993747.pdf)（2026年12月12日最終確認）。
- 厚生労働省老健局（2024）『介護保険システム標準仕様書』第3.0版，p.14，別紙1，pp.8–9。[本体](https://www.mhlw.go.jp/content/001233156.pdf#page=16)・[別紙1（業務フロー）](https://www.mhlw.go.jp/content/001233157.pdf#page=11)（2026年12月26日確認）。
- 厚生労働省老健局（2026）「補足給付の現状について」介護保険制度における預貯金等の把握等に係る検討の場（第1回）資料2，2026年5月27日，p.6（PDF p.7）。[PDF](https://www.mhlw.go.jp/content/12303500/001704801.pdf)（2026年12月12日最終確認）。
- 国土交通省（2024）「国土数値情報（行政区域データ）」N03（2024年1月1日時点）。[行政区域データ](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-N03-2024.html)（2026年10月22日最終確認）。
- 新宿区（2021）『介護保険料について大切なお知らせ』，p.1。[PDF](https://www.city.shinjuku.lg.jp/content/000307128.pdf)（2026年12月13日最終確認）。
- 世田谷区（2024）「世田谷区介護保険条例の一部を改正する条例」2024年11月12日委員会資料，pp.1–3。[PDF](https://www.city.setagaya.lg.jp/documents/20894/1-1.pdf)（2026年12月12日最終確認）。
- 世田谷区（2025）「令和7年度介護保険料額決定通知書の発送時期が6月から7月に変わります」区のおしらせ「せたがや」2025年6月15日号，2面。[広報誌](https://www.city.setagaya.lg.jp/kuhou/oshirase20250615/p02.html)（2026年12月12日最終確認）。
- 野口真一（2017）『平成28年度 甲賀市包括外部監査報告書 市税等歳入の賦課及び徴収に関する事務の執行について』2017年3月，pp.109–110。[PDF](https://www.city.koka.lg.jp/secure/17545/28gaibukansa_houkoku.pdf)（2026年12月13日最終確認）。

<a name="tax-information"></a>

## 中間サーバーの税情報照会時期（本文注9）

会計検査院（2024）[別図表3、通番5](https://report.jbaudit.go.jp/org/r05/ZUIJI1/2023-r05-Z1086-0.htm)は、新年度分税情報の解禁が通常6月中旬であることを示している。各年6月改版後データ標準レイアウトに基づく情報連携の運用開始日は、次の通知等で確認した（2026年12月25日確認）。

| 年 | 運用開始日 | 根拠資料 |
|---|---|---|
| 2022 | 6月20日 | 厚生労働省、2022年7月7日事務連絡「令和4年6月改版データ標準レイアウトの新型コロナ予防接種情報の副本登録が完了していない自治体における対応について」[PDF 1頁](https://www.mhlw.go.jp/content/001117405.pdf#page=1)。本文注9の元の参照URL：[沖縄県後期高齢者医療広域連合掲載資料](https://www.kouiki-okinawa.jp/member/data/soumu/R405tantousyakaigi/03-kanrihokenryo.pdf#page=19) |
| 2023 | 6月19日 | 厚生労働省、2023年6月16日連名事務連絡「令和5年6月改版後データ標準レイアウトに基づく情報連携の運用開始日以降に情報連携が可能な事務手続及び省略可能な書類並びに試行運用の対象とする事務手続の一覧、運用開始日等について」[PDF 1頁（こども家庭庁掲載）](https://www.cfa.go.jp/assets/contents/node/basic_page/field_ref_resources/4dfcd1bb-0eda-4838-9ea6-778ba380f04c/4db24f34/20230401_policies_boshihoken_tsuuchi_2023_39%20.pdf#page=1) |
| 2024 | 6月17日 | 厚生労働省保険局高齢者医療課、2024年3月11日「令和6年度における情報連携による所得照会について（照会）」[印刷20頁、PDF 21頁（沖縄県後期高齢者医療広域連合掲載）](https://www.kouiki-okinawa.jp/member/data/soumu/R605tantousyakaigi/03kanri%20hokenryou.pdf#page=21)（デジタル庁2023年6月30日事務連絡を引用） |
| 2025 | 6月16日 | デジタル庁、2025年6月6日付デ社第335号、6月改版後の情報連携運用開始日等に関する通知 [PDF 4頁（国保協会掲載）](https://www.kokuhokyo.or.jp/OSHIRASE/KAIIN/NEWS/r07/1476.pdf#page=4) |
| 2026 | 6月15日 | 厚生労働省、2026年6月17日事務連絡、6月改版後の情報連携運用開始日等に関する通知 [PDF 1頁（水戸市掲載）](https://www.city.mito.lg.jp/uploaded/attachment/70473.pdf#page=1) |

運用開始日はすべての自治体から新年度分の税情報が当日中に必ず取得できることまで保証するものではない。

<a name="historical-s9"></a>

## 補足表S9の過年度資料

事例の年次は原資料のままとし、2026年度版へ書き換えていない。URLの変更・消失に伴い、参照先を整理した（2026年12月25日）。

- **大和市（2025年度）**『介護保険の保険料（令和7年度版）』8頁。2026年12月15日の確認時のURL：`https://www.city.yamato.lg.jp/material/files/group/37/kaigohokenno-hokenryouR07.pdf#page=8`。現在は原URLからPDFを取得できない。旧版の検索キャッシュで該当頁における所得情報未確認者の第6段階での賦課と7月の更正通知の記述を確認したが、原PDFの再取得は未確認である。 なお、[令和8年度版8頁](https://www.city.yamato.lg.jp/material/files/group/37/kaigohoken-hokenryouR08.pdf#page=8)に翌年度も同様の取扱いが記載されている（旧版とは別の資料）。
- **蕨市（2025年6月改定）**『介護保険賦課事務要領』17～19、21～22頁（PDF同頁）。2026年12月15日の確認時のURL：`https://www.city.warabi.saitama.jp/_res/projects/default_project/_page_/001/001/981/fuka2025.pdf#page=19`。旧版原PDFは[Internet Archiveの2026年3月6日保存版](https://web.archive.org/web/20260306001144id_/https://www.city.warabi.saitama.jp/_res/projects/default_project/_page_/001/001/981/fuka2025.pdf#page=17)から再取得し、表紙と該当頁を照合した（2026年12月26日に追加箇所を確認）。SHA-256：`32b20f37c5dab80273de9a9acb1f3fddb6bf9023b6ecbde427a58db133f6ce75`。原本は著者保管とし、ここではリンクを掲載する。

---

[前へ　月配置と分類根拠に着目した追加分析](additional.md)　｜　[分析方法と補足図表の目次](README.md)　｜　[次へ　納期の変更と所得照会に関する10事例](cases.md#s9)

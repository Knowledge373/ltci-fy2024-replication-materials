# 使用データと出典（スマホ版）

[通常版](../DATA-JA.md)　｜　[ウェブ附録トップ](README.md)　｜　[全国納期一覧](schedules/README.md)　｜　[分析方法と補足図表](appendix/README.md)　｜　[図表別の再現方法](PUBLIC-GUIDE-JA.md)

保険者ごとの納期と仮算定の有無は[全国納期一覧](#schedule-columns)で、収納率・調定額・被保険者数は[分析用データ](#model-input)で確認できる。両資料は研究IDで照合できる。

厚生労働省「令和6年度介護保険事務調査」（以下「国調査」）には研究IDがないため、全国納期一覧の作成後に都道府県と保険者名で照合した（[本文表2の集計方法](PUBLIC-GUIDE-JA.md#t2)）。

**全国納期一覧（[Excel](../fy2024-insurer-payment-schedules.xlsx)・[CSV](../fy2024-insurer-payment-schedules.csv)）**<br>
収録単位　1,573保険者<br>
照合に使う項目　研究ID

**[主分析用ZIP](../ltci-fy2024-data-code.zip)内の `data/common_input_1573.csv`**<br>
収録単位　1,573保険者<br>
照合に使う項目　`insref_id`

**[行政区域と保険者の対応表](NATIONAL-MAP-JA.md#areas)**<br>
収録単位　行政区域<br>
照合に使う項目　`insref_id`。複数の区域が同じ保険者に対応する場合がある。

**[介護保険事務調査の保険者別回答](MHLW-SURVEY-FY2024-JA.md#matching)**<br>
収録単位　1,571保険者<br>
照合に使う項目　都道府県と保険者名。1対1で対応する1,570保険者を照合した。

**研究ID**は、2024年度の資料を照合するために著者が付した番号である。公的な保険者番号や市区町村コードとは体系が異なる。他年度の同じ番号が同じ保険者を指すとは限らない。

<a name="schedule-columns"></a>

## 全国納期一覧の19列

Excelの「月別納期」シートとCSVは同じ列構成である。定例納期の回数と月配置は条例、納期表、住民向けの案内等で調べ、必要に応じて他年度の資料や保険者への照会で補った。

**A～D列**　研究ID、都道府県、保険者名、対象年度<br>
広域連合等は構成市町村をまとめて1保険者とした。

**E～P列**　`2024-04`～`2025-03`<br>
分析月ごとの定例納期の数。1は納期あり、0は納期なし。欠測はない。

**Q列**　年間納期回数<br>
E～P列の合計。

**R列**　研究採用分類<br>
主解析に用いた定例納期の仮算定の有無（本文表1）。

**S列**　`provisional_none`<br>
**1は仮算定なし、0は仮算定あり。**

「研究採用分類」では、定例納期に仮額を賦課し、年額確定後に残りの納付額を調整する取扱いを仮算定とした。転入時などの個別の暫定措置は除いた。

**「0」の読み方**　全国納期一覧のE～P列ではその月に納期がないこと、S列では仮算定があることを示す。[国調査の回答欄](MHLW-SURVEY-FY2024-JA.md)の「0」は、地方税確定前の月割徴収を実施していないという回答を表す。

[分析月と実際の納期限の関係](schedules/README.md#months)　｜　[仮算定の判定方法](appendix/definitions.md#s-m1)　｜　[国調査への回答と本研究の分類との違い](MHLW-SURVEY-FY2024-JA.md)

<a name="model-input"></a>

## 分析用データの15列

全国納期一覧のA列で調べたい保険者の研究IDを確認し、主分析用ZIPの `data/common_input_1573.csv` で同じIDの行を探す。第6列の `collection_ratio_fraction` を100倍すると、現年度普通徴収収納率（％）が得られる。

本文図2・図3と表3・表4の推定には、全1,573保険者のデータを用いた。月配置を区別する[補足表S8a](appendix/additional.md#s8a)・[S8c](appendix/additional.md#s8c)・[S8d](appendix/additional.md#s8d)では、全国納期一覧のE～P列も使用する。

### 保険者と制度

**全国納期一覧の研究ID**<br>
`insref_id`

**対象年度（2024）**<br>
`fiscal_year`

**都道府県コード（01～47、文字列）**<br>
`prefecture_code`

**年間納期回数**<br>
`annual_installments`

**仮算定なし＝1、あり＝0**<br>
`provisional_none`

<a name="annual"></a>

### 収納率と背景変数

出所は厚生労働省「令和6年度介護保険事業状況報告（年報）」の保険者別の表である。年報の参照箇所に示した英字は原表の列を指す。

**現年度普通徴収収納率**<br>
`collection_ratio_fraction`<br>
年報の参照箇所　第14表　J÷I

**標準所得段階第1～3段階の者の割合**<br>
`income_low3_share`<br>
年報の参照箇所　第17表　（C＋D＋E）÷BF

**75～84歳の割合**<br>
`age_75_84_share`<br>
年報の参照箇所　第2表　E÷C

**85歳以上の割合**<br>
`age_85plus_share`<br>
年報の参照箇所　第2表　F÷C

**年度末第1号被保険者数の自然対数**<br>
`ln_insured_end_fy_count`<br>
年報の参照箇所　第2表　ln（C）

全国納期一覧の対象は定例納期である。年報第14表では、年度途中の65歳到達・転入・徴収方法の変更等による普通徴収分を区別できないため、収納率はこれらを含む現年度の普通徴収全体で算出した。

年齢別の割合の分母は2025年3月31日現在の第1号被保険者数で、特別徴収の対象者を含む。所得段階別の割合には第17表の報告合計人数を分母に用いた。第2表と第17表で分母が異なる理由は[補足S-M1](appendix/definitions.md#variables)に示す。

<a name="weights"></a>

### 人数・金額と重み

**年度末第1号被保険者数（N、人）**<br>
`insured_count_end_of_fiscal_year`<br>
年報の参照箇所　第2表　C

**普通徴収の現年度調定額（Ao、円）**<br>
`ordinary_current_assessment_yen`<br>
年報の参照箇所　第14表　I

**普通徴収の現年度収納額（円）**<br>
`ordinary_current_collected_yen`<br>
年報の参照箇所　第14表　J

**特別徴収の現年度調定額（円）**<br>
`special_current_assessment_yen`<br>
年報の参照箇所　第14表　C

**現年度調定額の合計（T、円）**<br>
`total_current_assessment_yen`<br>
年報の参照箇所　第14表　C＋I

金額は原表の千円単位の値を1,000倍して円に換算した。Tは普通徴収と特別徴収の現年度調定額の合計で、滞納繰越分は含まない。

[本文表3](PUBLIC-GUIDE-JA.md#t3)と[補足表S2C](appendix/results.md#s2c)では、各保険者を等しく扱う場合と、Ao、N、代理量（N×Ao/T）でそれぞれ重み付けする場合を比較した。代理量は年度末第1号被保険者数に普通徴収の調定額割合を掛けた値で、普通徴収対象者の実人数とは異なる。

原表（e-Stat）　[第14表　保険料収納額](https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040491696&fileKind=0)　｜　[第17表　所得段階別第1号被保険者数](https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040491699&fileKind=0)　｜　[第2表　第1号被保険者数](https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040491650&fileKind=0)

<a name="use"></a>

## 引用と利用上の注意

本研究の再現資料のうち、著者が権利を有する部分は、研究結果の検証及び再分析のために利用できる。利用結果を公表する場合は、本研究及び使用した資料の出典を明記されたい。第三者の資料・コードについては、それぞれの利用条件に従うものとする。本記載は、法令又は既存のライセンス等により認められる利用を制限するものではない。

全国納期一覧を引用する際は、論文名、資料名、対象年度と参照した版が分かるようにする。参照したファイルの履歴から該当する版を開き、コミットを特定できるURLを記載すると、同じ版を参照できる。

研究IDと都道府県コードは文字列として扱う。表計算ソフトでCSVを上書きすると、コードの先頭の0や数値の精度が失われる場合がある。再計算には配布時のファイルを用いる。

国調査の出所は[保険者別回答の説明](MHLW-SURVEY-FY2024-JA.md#survey-source)、地図の原資料と利用条件は[全国図の出所](NATIONAL-MAP-JA.md#map-source)、第三者のコードとライセンスは主分析用ZIPの `THIRD_PARTY_NOTICES.md` に記載した。

[ウェブ附録トップ](README.md)　｜　[資料と文献](appendix/sources.md)　｜　[図表別の再現方法](PUBLIC-GUIDE-JA.md)

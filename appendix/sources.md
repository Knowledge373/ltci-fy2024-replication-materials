# 資料と文献

[附録目次](README.md)　｜　[資料一覧](../README.md)　｜　[図表別の再現方法](../PUBLIC-GUIDE-JA.md)　｜　[PDF（該当箇所 13頁）](../ltci-fy2024-supplement.pdf)

<a name="materials"></a>

## 公開資料と著者保管資料

GitHubには、[全国一覧](../fy2024-insurer-payment-schedules.xlsx)、固定入力（1,573件・15列）、変数辞書および解析コードを収録した。本文・附録の図表と各資料の対応、旧図表番号との対応は、GitHubの[図表別ガイド（PUBLIC-GUIDE-JA.md）](../PUBLIC-GUIDE-JA.md)に示す。

国調査の保険者別回答は、[CSV形式](../mhlw-fy2024-survey-monthly-collection-by-insurer.csv)でGitHubに公開した。本文表2Bと[補足表S-M1c](definitions.md#s-m1c)は、著者保管の照会記録を集計した。

統計解析の実装・版・数値設定はGitHubの[再現用データ・コード](../ltci-fy2024-data-code.zip)に示す。全国加法モデルのCR2はclubSandwich 0.7.0〔Pustejovsky（2026）〕の計算法をPythonに移植した。16セルモデルと全国8係数の診断は固定仕様から再構成した。実行・照合の範囲はGitHubの[README.md](../README.md)に示す。

全数の主解析と補足表[S-M1b](definitions.md#s-m1b)・[S3a](results.md#s3a)・[S8a](additional.md#s8a)は公開資料から再計算できる。[追加分析用ZIP](../ltci-fy2024-appendix-analysis.zip)には、[本文表2A](../PUBLIC-GUIDE-JA.md#t2)の集計と、[本文表3](../PUBLIC-GUIDE-JA.md#t3)・[表4](../PUBLIC-GUIDE-JA.md#t4)の推定に用いるコードも収録した。補足表[S8b](additional.md#s8b)は除外後の集計値と手順を公開したが、除外対象の特定には著者保管の分類根拠台帳が必要で、公開資料だけでは再推定できない。

[年報原表との照合先](../DATA-JA.md)は再現資料に示す。公開資料からは、資料収集から分析用データの作成に至るすべての工程を再現することはできない。分類根拠台帳と個別照会の原記録は著者が保管し、GitHubでは公開していない。保険者によっては、分類の根拠を直接確認できる公開URLがない。補足固有の文献は末尾、その他は本文の引用文献に示す。

年報第14・17・2表のIDは順に[000040491696](https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040491696&fileKind=0)、[000040491699](https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040491699&fileKind=0)、[000040491650](https://www.e-stat.go.jp/stat-search/file-download?statInfId=000040491650&fileKind=0)。

<a name="references"></a>

## ウェブ附録の引用文献

厚生労働省老健局介護保険計画課（2024）『介護保険条例参考例について』介護保険最新情報 Vol.1199，2024年1月19日，参考例第18条，p.11（PDF p.23）。

---

[前へ　月配置と分類根拠に着目した追加分析](additional.md)　｜　[附録目次](README.md)　｜　[図表別の再現方法](../PUBLIC-GUIDE-JA.md)

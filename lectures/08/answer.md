# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：合格　→　不合格　→　合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：citation_rate と　pass_rate　のValueが１から０になった。search_materialsの変化はない。
- 気づき・疑問：MLflowのrunのMetricで数字として変更が表示されると非常にわかりやすい。返答は変更がなくても変わるのでこの個所の監視はとてもつらい。MLfowが便利だと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：gemini-3.1-flash-liteで３回回してみる。
- 結果：
「ベースラインから変わったもの: モデル」の表示になる。
pass_rate、citation_rate、expected_lecture_rateの値がSTPEP１で１だったのに0.77になった。
`latency_sec`、`latency_sec_median`、`latency_sec_max`の値は半分から三分の一になった。
`requests_per_question`は２で変わらず・
`input_tokens`は3倍に増加。
`output_tokens`は3.5倍になった。
`model_version`はgemini-3.5-flash-liteからgemini-3.1-flash-lite。
- 気づき・疑問：今回はより軽いモデルとの比較を行った。処理時間は早くなったが2回不合格となったので使用できない。しかしトークンは同等以上消費するのでコスト面での優位性もない。

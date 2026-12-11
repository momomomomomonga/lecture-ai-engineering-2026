# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

STEP 1〜3 の判定（合格/不合格）：

STEP1：合格
STEP2：不合格
STEP3：合格
STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：

agent.py の INSTRUCTIONS から「根拠ごとに『第N回・PDF p.N』を付ける」という指示を削除した。
run を比較すると、citation_rate が低下していた。
トレースを見ると search_materials は lecture と page を含む検索結果を返しており、検索機能自体には問題がなかった。
そのため、不合格の原因は検索ではなく、出典を付ける指示を削除したことによって回答に出典が付かなくなったためだと分かった。
気づき・疑問：

テストはすべて通っていても、実際の回答品質は低下している場合があることが分かった。
通常のテストだけでは見つからない品質低下を、評価セットとゲートで検知できることが分かった。
検索結果に必要な情報が含まれているかをトレースで確認することで、原因が検索なのか指示なのかを切り分けられると分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：予備のモデル（gemini-3.1-flash-lite）で同じゲートを 3 回まわし、ベースラインと比べます。障害のときの切り替え先として使えるかを、記録をもとに判断します。コードは書きません(宿題資料から抜粋)

ーーーーーー最初ーーーーーーー

pass_rate
1
citation_rate
1
expected_lecture_rate
1
search_error_rate
0
requests_per_question
2.3333333333333335
searches_per_question
1.3333333333333333
latency_sec
5.066666666666666
latency_sec_median
5.47
latency_sec_max
6.56
input_tokens
10884
output_tokens
663
cost_usd
0.0049227






--------予備モデル---------
Metric
Value
pass_rate
1
citation_rate
1
expected_lecture_rate
1
search_error_rate
0
requests_per_question
2
searches_per_question
1
latency_sec
84.07444444444445
latency_sec_median
42.53
latency_sec_max
284.92
input_tokens
21846
output_tokens
2020
cost_usd
0.008491499999999999
pass_rate_std
0
citation_rate_std
0

- 結果：
予備モデル（gemini-3.1-flash-lite）で品質ゲートを3回実行した。退行ケースの合格率（pass_rate）、出典付与率（citation_rate）、根拠の回の判定はいずれも1.0で、ベースラインと同じ結果だった。そのため、品質面では大きな問題は見られなかった。一方で、応答時間はベースラインの平均約5秒に対して平均約84秒、最大では約285秒となり、大幅に長くなった。また、入力・出力トークン数やコストもベースラインより増加していた。


- 気づき・疑問：
品質の指標はベースラインと同等だったため、障害時の切り替え先として利用できる可能性はあると感じた。ただし、応答時間がかなり長くなっており、特に最大で4分以上かかるケースがあったのが気になった。今回は退行ケースが少なかったため、より多くの質問でも同じような結果になるのか確認してみたいと思った。また、なぜ予備モデルの方が処理時間やトークン数が増えたのか、その理由も少し気になった。
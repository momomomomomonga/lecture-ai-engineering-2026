# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]： aws_aws___search_documentation({'search_phrase': 'Amazon S3 Versioning overview', 'topics': ['general']})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：演習で使った用語集の MCP サーバーに、ツールをもう 1 つ公開します（get_lecture_summary）。書き換えるのはサーバー側の app/mcp_server.py だけです。エージェント側を変えなくても、一覧にツールが増え、質問で呼ばれることを確かめます←これをマニュアルに従って実行しました。
- 結果：

[glossary_search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
  
  AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  引数: {"query": {"title": "Query", "type": "string"}}

[glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。
  
  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}

[fetch_fetch]
  Fetches a URL from the internet and optionally extracts its contents as markdown.


  ### 主な内容
- **事前学習とファインチューニングの違い・適性**: どのような場面でファインチューニングが必要で、逆にどのような場面には向かないのかを学びます。
- **SFT（教師あり微調整）**: 入力と望ましい出力のペアを用いた学習の仕組みを理解します。
- **PEFTとLoRA**: 全パラメータを更新するのではなく、小さな低ランク行列だけを効率よく学習する手法（LoRA）の考え方を学びます。
- **QLoRAとの関係**: 重みを4bitに量子化して保持しながらLoRAで学習させるアプローチについても触れます。
- **演習**: Google Colab上で小さなモデルを用いたLoRA学習を実際に体験し、学習前後での出力の変化や注意点を確かめます。

関係する回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,942 tokens / 出力 216 tokens / モデル応答 2 回
.....................                                                                                                                                                                             [100%]
21 passed in 4.31s


- 気づき・疑問：最初は設定用のJSONをターミナルで実行しようとしてエラーになったが、JSONファイルは編集対象であってコマンドではないことが分かった。また、サーバー側でツールを追加するだけでエージェント側を変更せずに機能拡張できる点が、MCPの大きな利点だと感じた。一方で、ツール数が増えたときにエージェントがどのような基準でツールを選択しているのか疑問に思った。

# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：glossary_search_glossary({'query': 'Model Context Protocol'})
- STEP 4 の [tool call]：glossary_search_glossary({'query': 'S3'})
- 気づき・疑問：
  MCPを利用することで、エージェントがツールの実装を直接持たなくても、外部のサーバーを通じてツールを利用できることが分かった。また、ツールの名前・説明文・引数がモデルに渡され、モデル自身が質問に応じて呼び出すツールや引数を決定する仕組みを理解した。STEP 3とSTEP 4では、外部ツールが登録されていなくても、モデルが回答を生成できることが確認できた。そのため、回答内容だけでなく、traceを確認して実際にどのツールが使用されたのかを検証することが重要だと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
- 結果：
- 気づき・疑問：

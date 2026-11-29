# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：toolと同様の利用ができることが分かった．モデルに見えるのは第5回と同じ名前・説明文・引数で、画面上は関数を直接登録するのとの違いが分からなかった。違いはツールの届け方にあり、fetch や aws はコードを書かず設定だけで使え、aws は自分の環境の外で動いていた。エージェントにはコードは届かず、docstring（説明文）と引数の型だけを手がかりにモデルがツールを選んで呼んでいる。そのため説明文の書き方で呼ばれ方が変わると考えられ、外部のサーバーを足すときは提供元の信頼性を確認する必要があると感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：

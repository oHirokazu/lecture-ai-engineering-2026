# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：設定ファイルに接続先を追加するだけで、異なるMCPサーバーのツールを利用できることが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に get_lecture_summary を公開する処理を追加した。
- 結果：ツールが7個から8個に増えた。第2回の講義内容について質問したところ、追加したツールが呼び出された。テストも21件すべて成功した。
- 気づき・疑問：エージェント側のコードを変更しなくても、MCPサーバー側の変更だけで利用できるツールを増やせることが分かった。

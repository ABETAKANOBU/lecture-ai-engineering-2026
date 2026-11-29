# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： `search_materials`（`app.agent`）、`glossary_search_glossary`（`app.mcp_agent`）
- STEP 2 の [tool call]： `[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]： `[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  - `[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})`
  - `[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning S3 developer guide'})`
- 気づき・疑問：
MCPを使うことで、エージェント本体のコードを変更せずに、設定ファイルへの追記だけで外部のツールを利用できることが分かった。また、STEP 4では一つの質問に対してツールが複数回呼び出されていたため、モデルが必要に応じて追加の情報を取得していることが分かった。ツールの数が増えた場合、モデルがどのように適切なツールを選択するのか気になった。
## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に1行追加し、既存の `get_lecture_summary` をMCPツールとして利用できるようにした。
- 結果：ツール一覧に `glossary_get_lecture_summary` が追加された。第2回では何を学びますか？と質問したところ、`[tool call]   glossary_get_lecture_summary({'lecture': 2})` が表示され、第2回のファインチューニングとLoRAに関する要約が返された。また、テスト結果は `21 passed in 4.30s` となり、すべてのテストに成功した。
- 気づき・疑問：サーバー側に1行追加するだけで、エージェント側を変更せずに新しいツールを利用できることが分かった。MCPを利用することで、ツールの追加や管理がしやすくなると感じた。一方で、似た機能を持つツールが複数ある場合、モデルは何を基準に使うツールを判断するのか気になった。
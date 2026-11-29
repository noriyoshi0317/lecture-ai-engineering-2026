
# 第6回 解答

## 演習

- STEP 1 のツールの名前：
  - 従来のエージェント：search_materials
  - MCPエージェント：glossary_search_glossary

- STEP 2 の [tool call]：
  glossary_search_glossary({'query': '3レベル'})

- STEP 3 の [tool call]：
  fetch_fetch({'url': 'https://modelcontextprotocol.io/'})

- STEP 4 の [tool call]：
  aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})

- 気づき・疑問：
  MCPを利用することで、エージェント側のコードを変更せずに、外部ツールを追加できることを学んだ。ローカルの用語集サーバー、fetchサーバー、AWSのリモートサーバーを利用し、接続方式の違いを確認した。ツールの名前や引数が共通の仕組みでモデルに渡される点が印象的だった。

## 宿題

- 取り組んだレベル：基礎

- やったこと：
  app/mcp_server.py に以下の1行を追加し、講義の要点を返すツールを公開した。

  `server.tool()(tools.get_lecture_summary)`

- 結果：
  エージェント側のコードを変更せずに、ツール一覧へ glossary_get_lecture_summary が追加されたことを確認した。「第2回では何を学びますか？」という質問に対し、講義のねらいを含む回答が返された。

  uv run pytest -q を実行した結果、21件すべてのテストが成功した（21 passed in 4.15s）。

- 気づき・疑問：
  MCPサーバー側でツールを公開するだけで、エージェントから利用できる仕組みを理解した。ツールの追加時にエージェント本体を変更する必要がない点は、機能拡張や保守の面で有用だと感じた。今後は、ツールごとの権限管理やエラー処理についても検証したい。

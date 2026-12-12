# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
 aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})

 aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning S3 bucket Amazon Simple Storage Service'})
- 気づき・疑問：今まで行っていたツールの呼び出し方とほとんど同じ操作だと気づいた。また、MCPサーバーを扱う際は信頼できるものであることを確認することが大事だと理解した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：エージェントを変えずに、`glossary_get_lecture_summary`のツールを足した。
- 結果：uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"を入力したらしっかりtool callされた。
- 気づき・疑問：サーバー側を変えることでもツールを増やすことができると知った。どちらも呼び出す手順は同じだった。

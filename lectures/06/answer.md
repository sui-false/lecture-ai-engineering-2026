# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
[tool call]   glossary_search_glossary({'query': 'Model Context Protocol'})
- STEP 3 の [tool call]：
[tool call]   glossary_search_glossary({'query': 'Model Context Protocol'})
[tool return] glossary_search_glossary -> [{"term": "MCP（Model Context Protocol）", "lecture": 3, "definition": "AIアプリと外部のツールやデータソースをつなぐためのオープンな標準プロトコル。MCPサーバーとして公…
- STEP 4 の [tool call]：

[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
[tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
> ## Documentation Index
> Fetch the complete documentation index at: http…
[tool call]   glossary_search_glossary({'query': 'MCP'})
[tool return] glossary_search_glossary -> [{"term": "MCP（Model Context Protocol）", "lecture": 3, "definition": "AIアプリと外部のツールやデータソースをつなぐためのオープンな標準プロトコル。MCPサーバーとして公…
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装 
- やったこと：make_quizに関して，MCPから使えるようにした
- 結果：
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app\mcp_servers.json）
                 pydantic-ai v2.57.0 • Python 3.12.3
      / \
     /   \       agent: target • model: google:gemini-3.5-flash-lite • tools: 8 • capabilities: 0
   /___.___\
  /    |    \    observability: off — see every model and tool call live, with cost
/      |      \    set it up free with Logfire and a GitHub login: https://pydantic.dev/ai-setup.md
`---.._|_..---'    or use any OpenTelemetry backend: https://pydantic.dev/docs/ai/logfire/#otel

                 goes away once observability is on — or PYDANTIC_AI_NO_BANNER=1
第99回という回は講座（AIE2026）の範囲（第1〜6回）に含まれていないため、用語集やクイズを作成することができません。

対応しているのは第1回から第6回までとなります。復習をご希望の回（第1回〜第6回）があれば、その回を指定してクイズや要約をお申し付けください！

--- trace ---
[usage] 入力 2,711 tokens / 出力 84 tokens / モデル応答 1 回

- 気づき・疑問：
MCP,RAG，ハーネス，skillなどLLM系のツールはどのようにすみわけすべきか，気になった．
# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：ツールが増えすぎたとき、モデルはどうやって使うツールを選ぶのか。docstring の書き方で、ツールの選ばれやすさは変わるのかが疑問に思った。  

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと： app/mcp_server.py の TODO の下に server.tool()(tools.get_lecture_summary) を1行追加し、get_lecture_summary を MCP のツールとして公開した。エージェント側（mcp_agent.py）は変更していない。
- 結果： uv run python -m app.mcp_agent --list-tools で「モデルに見えているツール: 2 個」となり、glossary_get_lecture_summary が増えた。uv run pytest -q は 21 passed
 さらに uv run python -m app.mcp_agent --trace "第2回では何を学びますか？" で、[tool call] glossary_get_lecture_summary({'lecture': 2}) が呼ばれ、[tool return] に第2回の要点（ファインチューニングと LoRA）が返った。[usage] はモデル応答 2 回。
- 気づき・疑問： エージェント（mcp_agent.py）は1行も変えていないのに、ツールが1個から2個に増えた。エージェントは起動のたびにサーバーへ tools/list でツール一覧を問い合わせるので、サーバー側に足すだけで使えるようになる。また、glossary_get_lecture_summary の説明文は tools.py の docstring から、引数の型（integer）は型ヒント lecture: int から自動で作られていた。
サーバーに1行足すだけで済むのは便利だと思った。さらに、docstring がそのままモデルへの説明になるので、丁寧に書く必要があると感じた。
 また、モデルはツールが2つある中から自分で glossary_get_lecture_summary を選び、「第2回」を整数 2 に直して渡していた。型ヒント lecture: int が引数の説明としてモデルに渡っているからだと考えた。
# 出典

- 提供会社のサーバーで動くモデルの公式説明では、シード、入力条件、実行環境を示す値が一致しても、応答の完全な一致は保証されない。
  https://developers.openai.com/cookbook/examples/reproducible_outputs_with_the_seed_parameter
- 重要な操作の承認はサーバー側で判定し、必要な手順の飛ばしを防ぎ、実行直前にも正しく承認されたか確認することが推奨されている。
  https://cheatsheetseries.owasp.org/cheatsheets/Transaction_Authorization_Cheat_Sheet.html
- Langflowは画面で既存の部品をつないで試作でき、個々の部品を単独で検査できる。既存の部品で表せない処理にはPythonで独自の部品を作れる。
  https://docs.langflow.org/
- LangflowのIf-Else部品は文字列の完全一致を指定でき、一致と不一致を別々の処理につなげられる。繰り返し回数と上限到達後の行き先も指定可能。
  https://docs.langflow.org/if-else
- LangflowのHuman Input部品は人の判断を待つ場所で保存地点を作り、承認または却下後に完了済みの段階を繰り返さず再開できる。任意の障害からの復旧とは区別する。
  https://docs.langflow.org/human-in-the-loop
- LangGraphは状態、作業をする関数、次の行き先を決める接続をコードで定義し、実行前に組み立てる。条件分岐の関数には現在の状態が渡る。構造の検査だけでは業務上の条件漏れをすべて検出できない。
  https://docs.langchain.com/oss/python/langgraph/graph-api
- LangGraphでは保存の仕組みと仕事を識別する番号を用意して中断・再開する。再開時には中断した処理の先頭から実行されるため、中断前に行う操作の重複を防ぐ必要がある。
  https://docs.langchain.com/oss/python/langgraph/interrupts
- 2026年12月24日確認。Codexの公式料金表では、APIキーは共用環境での自動化に適し、利用量に応じて別途課金。Businessは管理機能と業務データの学習除外が標準で、Enterpriseは監査記録やデータ保存の管理に対応。利用枠の消費はモデル、履歴、処理内容などに依存し、問い合わせ件数に一律換算できない。
  https://developers.openai.com/codex/pricing/

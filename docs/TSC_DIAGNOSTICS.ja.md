# TSC 検査・ドキュメント API

[中文](TSC_DIAGNOSTICS.zh.md) | [English](TSC_DIAGNOSTICS.en.md) | [Русский](TSC_DIAGNOSTICS.ru.md) | [日本語](TSC_DIAGNOSTICS.ja.md)

[ドキュメント一覧へ戻る](README.ja.md) · [TSC 命令リファレンス](GSC_OPCODE_REFERENCE.ja.md)

エディターや周辺ツール開発者向けに、内蔵コンパイラと同一の構文・文字コード検査および構造解析インターフェースを定義します。外部ツール側で独自の TSC パーサーやコンパイラを再実装しないでください。一般利用の CLI オプションは `liarsofttool -h` を参照してください。

## 構文・文字コード検査（`--check-tsc`）

`--check-tsc` は内蔵 TSC コンパイラをメモリ上で実行し、`.gsc` を書き出さずに検証します。

- 複数ファイルを指定でき、現在はファイルごとに最初のエラーを報告します。
- `-e` で対象文字コードを明示指定する必要があり（`auto` 不可）、出力パス・通常変換・更新確認オプションと併用できません。
- **終了コード**：すべて正常なら `0`、診断エラーまたは引数エラー時は `1`。引数エラーは標準エラーへ出力され、JSON 出力は保証されません。

### JSON 診断形式（`--diagnostics=json`）

診断結果を標準出力へ書き出します（エラーがない場合 `diagnostics` は空配列）。

```json
{"diagnostics":[{"file":"scene.tsc","severity":"error","message":"line 3: unknown command: missing","line":3,"column":null}]}
```

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `file` | `string` | 入力ファイルパス |
| `severity` | `string` | 重大度（例：`"error"`） |
| `message` | `string` | 完全な診断メッセージ |
| `line` | `number \| null` | 1 始まりの行番号。ファイル全体のエラーや位置不明時は `null` |
| `column` | `null` | 正確な列番号は現在未報告のため、エディターは行全体を強調表示してください |

### C++ API

[include/gsc_decompiler.h](../include/gsc_decompiler.h) の `liarsoft::checkTsc(text, encoding)` を呼び出します。戻り値は `std::vector<TscDiagnostic>`（`line == 0` はファイル全体の診断）です。

## ビジュアルエディター向け解析 API（`--inspect-tsc`）

`--inspect-tsc` は単一ファイルパス、または標準入力から UTF-8 テキストを読む `-` を受け取り、常に JSON（プロトコル `version: 1`）を出力します。

- コンパイラの構文検査を流用し、対象文字コードの制約を課さず `.gsc` も出力しません。
- **終了コード**：成功時 `0`、エラー時 `1`。
- 構文エラー時は一部の行レコードのみ返る場合があるため、呼び出し側は原文を保持しビジュアル編集を無効にしてください。
- 旧バージョンの LiarsoftTool は本プロトコルを持たないため、エディターは独自解析へフォールバックせずアップデートを案内してください。

### レスポンス構造

| 階層 | フィールド | 説明 |
| --- | --- | --- |
| ルート | `version` | プロトコルバージョン（`1`） |
| ルート | `byteFormat`, `schema` | 検出されたコンテナ形式と命令スキーマ |
| ルート | `lines` | ソース順に並んだ解析済み行配列 |
| ルート | `diagnostics` | 構文診断配列 |
| 行（`lines[]`） | `kind`, `line`, `start`, `end`, `opcode`, `tokens` | 行範囲は元の改行を含む。レイアウト既知・意味不明の命令も `opcode` を保持 |
| トークン（`tokens[]`） | `value`, `quoted`, `role`, `start`, `end` | `value` はデコード済み。`role` は命令・ラベル・ジャンプ先参照・文字列・式・数値を区別 |

### オフセット規約

すべての `start` / `end` は **0 始まり・半開区間の UTF-8 バイトオフセット**（引用符を含む）であり、UTF-16 コード単位や列番号ではありません。

### C++ API

[include/gsc_decompiler.h](../include/gsc_decompiler.h) の `liarsoft::inspectTsc(text)` を呼び出します。戻り値は `TscDocument` です。

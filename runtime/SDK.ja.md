# DLL 開発ガイド

[中文](SDK.zh.md) | [English](SDK.en.md) | [Русский](SDK.ru.md) | [日本語](SDK.ja.md)

[使用ガイド](README.ja.md) · [逆アセンブル根拠](ENGINE_AUDIT.ja.md) · [ドキュメント一覧](../docs/README.ja.md)

RScript Runtime 向けの最小 C ABI 拡張インターフェース仕様です。追加 DLL 用の入口であり、汎用ゲームエンジン SDK ではありません。

- 公開ヘッダー：[rscript_plugin.h](include/rscript_plugin.h)
- 最小サンプル：[log_plugin.cpp](examples/log_plugin.cpp)

## エクスポート関数とディスクリプター

ホストおよびゲーム本体と一致する **32 ビット Windows** ツールチェーンで共有ライブラリをビルドし、名前修飾なしの `RScriptPlugin_GetDescriptor` をエクスポートします（ヘッダーに従い `RSCRIPT_EXPORT` を付け、C++ では `extern "C"` で囲みます）。

```c
RSCRIPT_EXPORT const RScriptPluginDescriptor* RSCRIPT_CALL
RScriptPlugin_GetDescriptor(uint32_t host_abi);
```

- 現行 ABI は `RSCRIPT_PLUGIN_ABI == 1` です。非対応の `host_abi` が渡された場合は `NULL` を返します。
- 返却する `RScriptPluginDescriptor` と `id`・`name` 文字列は、プロセス終了まで有効に保ってください。

### ディスクリプターの項目規約

| 項目 | 要件 |
| --- | --- |
| `size` | `sizeof(RScriptPluginDescriptor)` を設定 |
| `abi_version` | `RSCRIPT_PLUGIN_ABI`（`1`）を設定 |
| `id` | 一意かつ非空の UTF-8 識別子（重複時は起動を中止） |
| `name` | 非空の UTF-8 表示名 |
| `features` | 一般拡張は `0`。内蔵ビット（`ENGINE` / `RESOURCES` / `UNICODE`）の重複使用は不可 |
| `initialize` | 必須。成功時 `0`、失敗時は非ゼロを返し、エラー詳細は `context->log` で出力 |
| `shutdown` | 任意。初期化ロールバックまたは明示終了時のみ呼ばれ、通常の `ExitProcess` では呼ばれない場合あり |

### 初期化順序

ホストは `ENGINE`（ファイル接続）→ `RESOURCES` → `UNICODE` → 追加拡張（ローダーの選択順、汎用依存解決なし）の順で初期化します。ID 重複・内蔵機能ビット競合・ABI 不一致はいずれも起動を阻止します。

## ホストコンテキスト（`RScriptHostContext`）

`initialize(context)` では `context->abi_version` と参照項目を満たす最小 `context->size` を確認してください（同一 ABI で末尾追加される将来項目を受け入れられるよう、厳密一致は要求しないでください）。

| 項目 | 文字コード・補足 |
| --- | --- |
| `game_module` / `host_module` | ゲーム本体とホストのモジュールハンドル |
| `game_exe` / `override_root` | 借用の UTF-16 パス（初期化後も使う場合は複製） |
| `enabled_features` | 有効な内蔵機能ビットマスク |
| `log(level, message)` | UTF-8 ログ出力コールバック（`RSCRIPT_LOG_INFO` / `WARNING` / `ERROR`） |
| `set_engine_api` / `get_engine_api` | **内蔵モジュール専用の非公開ブリッジ**。外部拡張は依存禁止 |
| `kinsoku_json` | ABI 1 末尾に追加された検証済み任意 UTF-8 JSON（未読込時は `NULL`、形式は [kinsoku.json](kinsoku.json)）。参照前に `context->size >= offsetof(RScriptHostContext, kinsoku_json) + sizeof(context->kinsoku_json)` を確認し、保持する場合は複製 |

コンテキスト経由で渡されるパスや文字列はすべて呼び出し中のみの借用データです。生ポインターを保持しないでください。

## ライフサイクル・ABI・安全規約

- **呼び出し時期**：`initialize` はゲームのエントリポイント実行前に呼ばれます。`DllMain` は最小限に留め、複雑なフック設置・スレッド待機・リソース読込は行わないでください。`DllMain` は ABI 検査より先に実行されるため、ABI 検査はセキュリティサンドボックスではありません。
- **失敗時のロールバック**：初期化に失敗する DLL は自身の変更を元に戻してから非ゼロを返してください。その後ホストが初期化済み DLL の `shutdown()` を逆順に呼びます。必須データの永続化を `shutdown()` に依存させないでください。
- **動的アンロード非対応**：終了後も DLL がメモリからアンマップされる保証はありません。将来の Wiki 拡張のような ON/OFF 機能は、アンロードではなく DLL 内部の状態で切り替えてください。
- **モジュール境界の分離**：C ABI と `RSCRIPT_CALL` のみを使用し、STL オブジェクト・C++ 例外・他モジュールでの解放が必要なメモリを DLL 境界越しに渡さないでください。すべてのコールバック内で例外を捕捉してください。
- **フック競合の確認**：独自フックを行う拡張は対象バージョンを検証し、他 DLL との競合を調整してください。

## ビルドとテストチェックリスト

- 本ディレクトリの CMake に `RScriptLogExample` ターゲットを用意しています。独立プラグインは `rscript_plugin.h` のみを取り込んで 32 ビット DLL としてビルドでき、変換コア全体へのリンクは不要です。
- ローダーの **Add DLL...** から追加し、チェックを入れて動作確認します（ログ保存先は[使用ガイド](README.ja.md#ユーザーデータとログの保存先)参照）。
- 推奨検証項目：ABI 不一致、初期化失敗とロールバック、重複 ID、単独読込、内蔵モジュールとの併用。
- 現時点で提供しているのは拡張入口とログサンプルのみであり、Wiki・プラグイン自動取得・ホットリロードは未実装です。

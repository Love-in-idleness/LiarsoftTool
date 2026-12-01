# RScript Runtime（実験的）

[中文](README.zh.md) | [English](README.en.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

[ドキュメント一覧](../docs/README.ja.md) · [DLL 開発ガイド](SDK.ja.md) · [逆アセンブル根拠](ENGINE_AUDIT.ja.md)

32 ビット Windows 向け CodeX RScript ゲーム用の実験的 DLL 拡張です。ディスク上の EXE を書き換えず、公式 `RsComp.dll` を置き換えず、ゲームエンジン自体を再実装することなく、非梱包の差し替え素材と UTF-8 スクリプトを元のゲームで実行します。

- ゲーム名・EXE ハッシュのホワイトリストや固定アドレスは使わず、PE インポート名と共通機械語パターンで対象を認識します。
- `Forest` と `SevenBridge` は回帰検証用の標本であり、許可リストではありません。

## コンポーネント一覧

ビルドした `RScriptLauncher.exe`、`RScriptHost.dll`、`kinsoku.json`、必要な機能 DLL を同じフォルダーに配置します（ゲームフォルダーへ置く必要はありません）。

| ファイル | 役割 | 依存・補足 |
| --- | --- | --- |
| `RScriptLauncher.exe` | GUI/CLI ローダー兼事前検査ツール | ゲーム・差し替え先・DLL の選択と `--check` を担当 |
| `RScriptHost.dll` | プラグインホスト | ローダーが必要時に自動読込（個別選択なし） |
| `RScriptFiles.dll` | インポート名経由でゲームの同期ファイル読込を接続 | Resources / Unicode の前提モジュール |
| `RScriptResources.dll` | 非梱包素材および現行形式 TSC を優先読込 | 有効化すると Files も自動で有効化 |
| `RScriptUnicode.dll` | UTF-8 差し替えスクリプトでの CP932 外文字表示と禁則処理 | 有効化すると Files も自動で有効化 |

- `RScriptFiles.dll` を無効にすると `RScriptResources.dll` と `RScriptUnicode.dll` も同時に無効になります。すべて無効にすると DLL を注入せず元のゲームをそのまま起動します。設定変更は次回起動時から反映されます。
- **Add DLL...** で外部 DLL を追加できます（既定無効、仕様は [DLL 開発ガイド](SDK.ja.md)参照）。**信頼できる DLL のみ使用してください**：サンドボックスはなく、DLL はゲームプロセス全体を読み書きできます。
- Wiki DLL は同梱しておらず、実行中の動的アンロードには非対応です。必ず同一ビルドのファイル一式を使用し、旧 Forest 専用 DLL と混在させないでください。

## クイックスタート

> [!IMPORTANT]
> 必ずゲームのコピーで検証してください。拡張自体は元の素材を書き換えませんが、ゲーム本体がセーブデータ等を書き込む場合があります。

1. `RScriptLauncher.exe` を起動し、**Game executable** で対象ゲーム EXE を選択します。
2. **Override resources** で差し替え素材フォルダーを指定します（空欄時はゲームフォルダーを使用）。
3. 必要な DLL を選び、**Check compatibility** で事前検査を行ったうえで **Start game** を押します。

## 起動前互換性チェック

**Check compatibility**（または CLI の `RScriptLauncher --check`、全オプションは `RScriptLauncher --help`）は、ゲーム・DLL・差し替えスクリプトをバックグラウンドで読み取り専用検査します。

- ゲームを起動せず、拡張 DLL を読み込まず、グリフ辞書も作成・変更しません。**Cancel check** で途中キャンセルできます。
- ゲームパス、差し替えフォルダー、DLL 選択を変更すると、直前の検査結果は失効します。
- 各スクリプトは個別に診断されるため、1 件の破損ファイルが他のエラーを隠しません。グリフ統計は元ゲームの予約枠・履歴マッピング・新規マッピング・残り容量を分けて表示します（CP932 で無損失表現できる文字は新規枠を消費しません）。

| 状態 | 意味 | 起動を阻止するか |
| --- | --- | --- |
| **ERROR** | 修正が必要な確定エラー | はい（CLI は非ゼロ終了） |
| **PENDING** | 静的解析では確定できず DLL 初期化時の検証へ委ねる項目 | いいえ（これのみなら CLI は 0 終了） |
| **INCOMPLETE** / **CANCELLED** | 検査未完了またはキャンセル（合格ではない） | CLI は非ゼロ終了 |

- `--check` は `--wait` と併用できません。通常起動時は軽量検査のみを行い、パッチ全体を再コンパイルしません。
- 内蔵ゲームモジュールなしの単独ビルドは基本検査のみを行います。静的検査は全フォントグリフ・実インポート先・他 DLL とのフック競合までは保証しないため、実機検証が必要です。

## 非梱包素材の優先読込ルール

差し替えフォルダーは元ゲームの相対構成（例：`scr/2100.tsc`、`grpe/9001.webp`、`voice/0001.ogg`、`grps/tbox01/.meta.xml`）に従い、ゲーム全体をコピーする必要はありません。素材は必要時にメモリ上で変換され、元ファイルは変更しません。

| 種別 | 同名優先順位（高 → 低） |
| --- | --- |
| 音声 | `ogg > wav` |
| スクリプト | `tsc > gsc` |
| 画像 | `webp > png > lim > wcg` |
| 画像部品 | `.meta.xml` を含む部品フォルダー `> lwg` |

- `.meta.xml` は参照先の部品画像と一緒に配置し、位置・寸法・項目名を保持してください。
- 差し替えファイルが存在しない場合のみ元ゲームの読込経路へフォールバックします。選択された差し替えファイルが破損・欠損している場合はエラーを報告し、下位優先度へ黙ってフォールバックしません。
- 差し替え `TSC` は現行の LiarsoftTool で出力し UTF-8 で保存してください（自動生成ラベルとメタデータを保持；公式コンパイラの `#include` やマクロ等の高水準構文は非対応）。
- `TSC` は自身のコンテナ形式を維持し、元の非梱包または XFL 内の同名 `GSC` が見つかる場合はヘッダー形式を照合して不一致時にエラーにします。参照元のない新規シーンでは形式を推測しません。

## UTF-8 と行頭・行末禁則

UTF-8 訳文を使う場合は **Files**・**Resources**・**Unicode** をすべて有効にします。Resources のみの場合、TSC 内テキストは CP932 で表現可能である必要があり、元の GSC は常に CP932 として扱われます。

### 対応文字範囲とグリフマッピング

- 基本多言語面（BMP）の一般的な日中露文字などに対応します。絵文字などの補助面文字や複雑な文字組版には非対応です。
- CP932 外の文字は最大 **1880** 枠までマッピングできます（元ゲームが使用済みの枠を差し引き）。表示には該当グリフを含むフォントのインストールが必要です。
- 予約枠は差し替え優先順位に従います。差し替えフォルダー内で同名 TSC に置き換えられた非梱包 GSC は原文予約枠を消費しません。元ゲームスクリプト・EXE 静的データ・履歴辞書の予約枠は維持され、古いグリフの再割当てによる拡張は行いません。

### 行頭・行末禁則（`kinsoku.json`）

- Unicode 有効時、ローダーは同一フォルダーの [kinsoku.json](kinsoku.json)、または `--kinsoku "custom.json"` で指定されたファイルを読み込みます（明示指定時は常に検証；Unicode 無効かつ未指定時は不要）。
- `no_line_start` は行頭禁止文字（例：`。）」`）、`no_line_end` は行末禁止文字（例：`（「`）です。同梱ファイルは一般的な日中約物・小仮名・ASCII 記号・引用符を網羅しています。
- 検証条件：有効な UTF-8、最大 64 KiB、BMP 文字のみ、2 集合は重複不可。欠損や不正時は起動を阻止します。
- 禁則は元エンジンの改行判定へ直接接続され、シナリオ本文へ改行を挿入しません。完全な Unicode UAX #14 実装ではありません。

### ユーザーデータとログの保存先

ログとグリフ辞書はユーザーのローカルデータ領域に保存し、ゲームフォルダーへは書き込みません。

| ファイル | パス | 補足 |
| --- | --- | --- |
| グリフ辞書 | `%LOCALAPPDATA%\LiarsoftTool\RScriptRuntime\<key>\glyphs.bin` | 旧セーブや履歴を残す場合は削除しないでください。セーブ移行時は一緒にバックアップし、ゲームと差し替えフォルダーのパスを維持してください。パスや EXE 内容が変わると別辞書になります。同一辞書を複数インスタンスで同時使用できず、旧試作版の辞書は自動移行されません |
| ホストログ | `%LOCALAPPDATA%\LiarsoftTool\RScriptRuntime\host-<pid>.log` | ホストと拡張 DLL の初期化・実行時エラーの詳細を記録 |

## 互換範囲と制限

- **接続対象**：PE 通常インポート表の `CreateFileA`・`ReadFile`・`SetFilePointer`・`GetFileSize`・`CloseHandle`、ANSI GDI のグリフ・描画・計測 API およびゲームモジュール内限定の CP932 判定（Windows システムロケールは変更しない）、共通禁則分類器の完全な比較群（32 ビットブリッジは SSE 対応 CPU が必要）。
- **既知の制限**：必須インポート欠損、インポート表破損、フック競合、禁則分類器未検出時はエラーで有効化を拒否します。遅延読込、動的取得関数、他 DLL 自身のファイル読込、ファイル列挙、メモリマップ、非同期 I/O、MCI 動画再生は対象外です。
- DLL の初期化成功だけでは全シーン・セーブ・フォント・他プラグイン組合せの互換性を保証しません。

## ビルドと検証

リポジトリルートから GTK や `libcurl` なしで単独ビルドできます。**CMake 3.16+**、32 ビット Windows 用 MinGW ツールチェーン、および同一ターゲット・ランタイムの静的 WebP・Vorbis/Ogg・`uchardet` が必要です。

```bash
cmake -S runtime -B build/runtime-win32 \
  -DCMAKE_SYSTEM_NAME=Windows \
  -DCMAKE_C_COMPILER=i686-w64-mingw32-gcc-posix \
  -DCMAKE_CXX_COMPILER=i686-w64-mingw32-g++-posix \
  -DCMAKE_FIND_ROOT_PATH=/path/to/windows-x86-dependencies \
  -DCMAKE_FIND_ROOT_PATH_MODE_INCLUDE=ONLY \
  -DCMAKE_FIND_ROOT_PATH_MODE_LIBRARY=ONLY \
  -DCMAKE_FIND_ROOT_PATH_MODE_PROGRAM=NEVER \
  -DBUILD_TESTING=OFF
cmake --build build/runtime-win32 -j2
```

- 出力先は `build/runtime-win32/`（サンプル拡張は `RScriptLogExample.dll`）。Linux と Windows のライブラリや異なるランタイムを混在させないでください。
- ローダーと機能 DLL は Windows ビルドでのみ生成されます。主プロジェクト構成時に `-DBUILD_RUNTIME=ON` を付けると共有リソース・Unicode テストを有効にできます。
- Windows テストには Python 3 と Vorbis エンコーダーライブラリも必要です。クロスビルド時は `-DRSCRIPT_WINE=...` を指定できます。
- 自動テスト、Wine 検証、ネイティブ Windows での通しプレイは別個の検証段階です。ゲームファイルは正規に取得してください。

ライセンスと第三者コンポーネントは[メイン README](../README.ja.md#ライセンスと謝辞)および [`uchardet` ライセンス原文](../docs/THIRD_PARTY_UCHARDET_LICENSES.md)を参照してください。

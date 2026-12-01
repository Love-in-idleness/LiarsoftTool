# LiarsoftTool

[中文](README.zh.md) | [English](README.en.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

![LiarsoftTool](image.png)

CodeX RScript エンジン向けのリソースツールです。Liar-soft・raiL-soft などの作品を対象としており、対応範囲はゲームやエンジン版によって異なります。

Ren'Py プロジェクトを生成する場合は、独立プロジェクト [rscript2renpy](https://github.com/Love-in-idleness/rscript2renpy) を使用してください。

## 機能概要

| 機能領域 | 内容 | 位置づけ |
| --- | --- | --- |
| アーカイブ・メディア変換 | `XFL`/`LWG` の展開・梱包、`WCG`・`LIM`・`WAV`/`OGG`・CodeX `BMP` の変換 | 標準機能 |
| スクリプト抽出・再構築 | `GSC ↔ TSC`（既定）および会話のみの `GSC ↔ TXT` | `TSC` は実験的 |
| リソース閲覧・プレビュー | 事前展開なしでフォルダー・アーカイブ・入れ子アーカイブを閲覧（画像・音声・テキスト・読み取り専用 TSC・16 進ダンプ） | 標準機能 |
| [EXE 編集](docs/EXE_EDITOR.ja.md) | 検証済みのフォント文字セット・埋め込み文字列・禁則を編集し別 EXE へ保存 | 実験的（既定で無効） |
| [RScript Runtime](runtime/README.ja.md) | 非梱包素材の優先読込と UTF-8 対応を行う Windows ローダーおよび任意 DLL | 実験的（既定で非ビルド） |

## 導入と動作要件

[Releases](https://github.com/Love-in-idleness/LiarsoftTool/releases) から利用環境向けのプログラムを取得します。GUI と CLI は別配布です。

- **Windows**：圧縮された単一 EXE。GUI には必要なメディア実行環境を同梱しています。
- **Linux**：単体バイナリ。ダウンロード後に実行権限を付与してください。GUI には **GTK4 4.10+** と **libadwaita 1.5+** が必要で、音声プレビューには GTK メディアバックエンドと GStreamer Ogg/Vorbis プラグインも必要です。

ソースコードからのビルド方法は[ビルド・パッケージングガイド](docs/BUILDING.ja.md)を参照してください。

## クイックスタート

> [!IMPORTANT]
> 必ずゲームファイルのコピーで作業してください。既定の出力先は入力と同じフォルダーで、同名ファイルを上書きする場合があります。

### グラフィカルインターフェース（GUI）

1. **変換タスク** にファイルやフォルダーを追加するか、ウィンドウへドラッグ＆ドロップします。
2. 右側パネルで文字コード・出力先、必要に応じて再帰・梱包のみ・展開のみの各設定を確認します。
3. 変換を開始します。警告や失敗が発生した場合は、完全なエラー詳細をコピーできます。

### コマンドライン（CLI）

すべてのオプション、対応形式、変換例はプログラム内のヘルプを正とします。

```bash
liarsofttool -h
```

## 文字コードのルール

- **自動判定（既定）**：リソース文字コードの既定値は `auto` で、入力 GSC の文字コードを自動判定します。短文や混在テキストでは誤判定することがあるため、必要に応じて手動指定してください。
- **代表的な文字コード**：日本語原作は通常 `CP932`、中国語パッチは通常 `GBK` です。
- **明示指定が必要な操作**：GSC のコンパイル、ディレクトリの梱包、文字コード検査では `auto` を使えません。具体的な文字コードを選択してください。
- **アーカイブと旧形式テキスト**：`auto` はアーカイブ内のファイル名や他の旧形式テキストを判定せず、これらは `CP932` として扱われます。
- **UTF-8 の扱い**：リソース文字コードに `UTF-8` は選択できません。`TSC` などのテキスト形式および Runtime の Unicode モジュールは UTF-8 に対応しています。

## 主な機能

### リソース閲覧・プレビュー

- **リソース** 画面からフォルダー、`XFL`、`LWG`、入れ子アーカイブを事前展開なしで開けます。ファイル／フォルダー選択ダイアログはホームディレクトリから開きます。
- 選択した項目を画像（拡大縮小・透明背景）、音声（一時停止・シーク・音量）、テキスト、読み取り専用 `TSC` としての `GSC`、またはページ式 16 進バイトとして確認できます。
- テキストが文字化けする場合は文字コードを切り替えてください。`TSC` は常に UTF-8 で表示します。
- 閲覧は読み取り専用で入力を変更しません。**生バイトを書き出す** は形式変換を行わないため、アーカイブ項目を変換したい場合は書き出してから変換タスクに追加します。

### スクリプト編集（TXT / TSC）

- **TXT**：会話翻訳向けの形式です。`>` の後ろに訳文を記入します。GUI では **GSC→TXT** で抽出し、再構築時は同じフォルダーの同名 `.gsc`（例：`scene.txt` に対して `scene.gsc`）を自動参照します。
- **TSC**：GUI・CLI 双方の既定 GSC 出力形式です。全命令とテキストを UTF-8 で保持し、対象ゲームの文字コードで再コンパイルします。実験的機能のため、元の `.gsc` と自動生成されたラベル・メタデータは残してください。変換成功は全エンジン版での互換性を保証しません。命令一覧は [TSC 命令リファレンス](docs/GSC_OPCODE_REFERENCE.ja.md)を参照してください。

### 画面と設定

- 変換オプションは **変換タスク** ページの右側に常時表示されます。
- **設定** にはシステム／ライト／ダークテーマ、表示言語（中国語・英語・ロシア語・日本語、既定はシステム言語、手動変更は再起動後に反映）、独立した **実験的機能** グループ、更新確認・不具合報告・ユーザーガイドへの導線があります。
- 更新確認は手動実行のみで、リリースページを開くだけです。自動ダウンロードや自動インストールは行いません。

### 実験的機能

- **EXE 編集**：「設定 → 実験的機能」で有効にすると専用ページが表示され、フォント文字セット、ウィンドウタイトル、確認メッセージ、シーン名、禁則を編集できます。長い訳文は再配置して別 EXE として出力し、未検証項目は読み取り専用です。フォント文字セットの変更は Windows のシステムロケールを変更しません。詳細は [EXE 編集ガイド](docs/EXE_EDITOR.ja.md)、CLI オプションは `liarsofttool -h` を参照してください。
- **RScript Runtime**：主ブランチで変換器と併せて管理しており、既定ではビルドされません。Windows ローダー、任意 DLL、非梱包素材の優先読込、UTF-8 対応を提供します。詳細は [RScript Runtime ガイド](runtime/README.ja.md)を参照してください。

## ドキュメントとフィードバック

- [ドキュメント一覧](docs/README.ja.md) · [ビルドとパッケージング](docs/BUILDING.ja.md) · [ロードマップ](docs/ROADMAP.ja.md)
- 不具合報告には、プログラムのバージョン、入力形式、選択した文字コード、完全なエラー詳細を添えてください。
- 正規に所有する素材のみを使用し、ゲームファイルを公開アップロードしないでください。

## ライセンスと謝辞

LiarsoftTool は **GPLv3** ライセンスで提供されます（[COPYING](COPYING) 参照）。第三者コンポーネントには各々のライセンスが適用されます。

- [RaiLTools](https://github.com/EusthEnoptEron/RaiLTools)：アーカイブ・スクリプト形式の研究。
- [arc_unpacker](https://github.com/vn-tools/arc_unpacker)：GPLv3 の画像展開コード。
- [GARbro](https://github.com/crskycode/GARbro)：WCG エンコーダーの参考。
- [stb](https://github.com/nothings/stb)：画像の読み書き。
- [WebP](https://chromium.googlesource.com/webm/libwebp/)：可逆 WebP 対応。
- [Ogg / Vorbis](https://xiph.org/vorbis/)：音声処理。[ライセンス原文](docs/THIRD_PARTY_AUDIO_LICENSES.md)。
- [GTK4 / libadwaita](https://www.gtk.org/)：共通デスクトップ GUI。
- [GStreamer](https://gstreamer.freedesktop.org/)：GTK メディアバックエンドによる音声プレビュー。
- [libcurl](https://curl.se/libcurl/)：HTTPS による更新確認。
- [uchardet](https://www.freedesktop.org/wiki/Software/uchardet/)：GSC の文字コード判定。[ライセンス原文](docs/THIRD_PARTY_UCHARDET_LICENSES.md)。無改変の 0.0.8 [ソース](https://deb.debian.org/debian/pool/main/u/uchardet/uchardet_0.0.8.orig.tar.xz)を静的リンクし、GPLv2 以降で利用。
- [HDE32](https://github.com/TsudaKageyu/minhook/tree/v1.3.4/src/hde)：EXE 編集用の x86 命令デコーダー。[ライセンス](third_party/hde32/LICENSE.txt)。

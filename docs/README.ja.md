# ドキュメント一覧

[中文](README.zh.md) | [English](README.en.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

[メイン README へ戻る](../README.ja.md)

## ユーザーガイド

| ドキュメント | 内容 |
| --- | --- |
| [プロジェクト概要とクイックスタート](../README.ja.md) | 機能概要、導入、文字コード規則、GUI の使い方（CLI 引数は `liarsofttool -h`） |
| [TSC 命令リファレンス](GSC_OPCODE_REFERENCE.ja.md) | TSC 命令、opcode 対応表、VM 命令族、メタデータ行 |
| [EXE 編集（実験的）](EXE_EDITOR.ja.md) | 検証済み PE32/x86 フォント文字セット・埋め込み文字列・禁則の編集手順と制限 |
| [RScript Runtime](../runtime/README.ja.md) | 実験的 Windows ローダー、非梱包素材の優先読込、UTF-8 対応、独立ビルド |

## ビルド・計画・規約

| ドキュメント | 内容 |
| --- | --- |
| [ビルドとパッケージング](BUILDING.ja.md) | Linux、MSYS2 UCRT64、クロスビルド、Windows 単一 EXE 化、CI 構成 |
| [開発計画と実験ブランチ](ROADMAP.ja.md) | 現在の対象範囲、実験ブランチ、長期的な方向性 |
| [作業規約](../AGENTS.ja.md) | 変更境界、ドキュメント規則、開発時の検証手順 |

## 開発者向けリファレンス

| ドキュメント | 内容 |
| --- | --- |
| [TSC 検査・ドキュメント API](TSC_DIAGNOSTICS.ja.md) | `--check-tsc --diagnostics=json` / `--inspect-tsc` の機械可読プロトコルと C++ 入口 |
| [Runtime DLL 開発ガイド](../runtime/SDK.ja.md) | RScript Runtime の C ABI エクスポート、コンテキスト構造、ライフサイクルと安全規約 |
| [Runtime エンジン解析根拠](../runtime/ENGINE_AUDIT.ja.md) | ファイルインポート、GDI グリフ経路、Unicode マッピング、禁則ブリッジの解析結果 |

## エンジン・形式の逆アセンブル監査

以下の資料は特定ビルド・標本に対する静的解析の根拠を記録したものであり、通常利用では読む必要がありません。記載のアドレスと結論は明記されたビルドのみに適用されます。

| ドキュメント | 対象範囲 |
| --- | --- |
| [音声コンテナ監査](AUDIO_PROCESSING_AUDIT.ja.md) | WAV/OGG の抽出・再梱包ルールと CannonBall の ACM 経路 |
| [RsComp.dll とメディア命令](RSCOMP_MEDIA_AUDIT.ja.md) | 2 種類の `RsComp.dll` におけるメディア命令構造と試聴用 MP3 の検証 |
| [CannonBall エンジン監査](CANNONBALL_ENGINE_AUDIT.ja.md) | LIM、XFL/LWG の並び順と境界検証、Windows 文字コード API、未対応範囲 |
| [Evermaiden エンジン監査](EVERMAIDEN_ENGINE_AUDIT.ja.md) | Vorbis mode 3 WAV、最適化禁則表、フォント呼び出し形状、公式 EXE の GSC 末尾テーブル |
| [Khime / Albatross エンジン監査](KHIME_ALBATROSS_ENGINE_AUDIT.ja.md) | フォント呼び出し形状、LIM/WCG チャンネル分岐、アーカイブ・音声検証 |
| [Jeanne / Kagerou エンジン監査](JEANNE_KAGEROU_ENGINE_AUDIT.ja.md) | `CreateFontA` 呼び出し変種、特殊文字を含む LWG 名の XML エスケープとメディア経路 |
| [CNMI 体験版監査](CNMI_TRIAL_ENGINE_AUDIT.ja.md) | 空 LWG エントリの保持規則と LWG データ領域長フィールドの検証 |

## ライセンス

- [GPLv3 メインライセンス](../COPYING)
- [音声依存ライセンス（Ogg / Vorbis）](THIRD_PARTY_AUDIO_LICENSES.md)
- [uchardet ライセンス](THIRD_PARTY_UCHARDET_LICENSES.md)
- [HDE32 ライセンス](../third_party/hde32/LICENSE.txt)

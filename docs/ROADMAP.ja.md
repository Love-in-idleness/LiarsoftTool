# 開発計画と実験ブランチ

[中文](ROADMAP.zh.md) | [English](ROADMAP.en.md) | [Русский](ROADMAP.ru.md) | [日本語](ROADMAP.ja.md)

[ドキュメント一覧へ戻る](README.ja.md) · [メイン README](../README.ja.md)

## 主ブランチの重点領域

LiarsoftTool 本体はリソース変換、GTK4/libadwaita GUI、事前展開なしのリソース閲覧・プレビューを提供します（使い方は[メイン README](../README.ja.md)参照）。今後の重点は次のとおりです。

- さまざまな CodeX RScript エンジン変種に対する形式互換性と境界検証の拡充
- クロスプラットフォーム利用体験の改善
- 外部エディターや周辺ツール向けの機械可読な公開インターフェースの整備（[TSC 検査・ドキュメント API](TSC_DIAGNOSTICS.ja.md) など）

## 実験的コンポーネントとブランチ

| コンポーネント / ブランチ | 配置 | 内容 |
| --- | --- | --- |
| [RScript Runtime](../runtime/README.ja.md) | 主ブランチ（既定で非ビルド） | 非梱包素材の優先読込と UTF-8 対応を行う Windows ローダーおよび任意 DLL |
| [EXE 編集](EXE_EDITOR.ja.md) | 主ブランチ（既定で無効） | 検証済み PE32/x86 ゲームのフォント文字セット・埋め込み文字列・禁則編集 |
| `codex/tsc-vscode` | 実験ブランチ | [VS Code 拡張とビジュアル TSC 編集](https://github.com/Love-in-idleness/LiarsoftTool/blob/codex/tsc-vscode/tsc-vscode/README.ja.md)：構文強調、検査、コンパイル、シナリオ編集（SevenBridge / Forest 構成対応） |

実験ブランチは本体へ未統合であり、主ブランチの全機能・全形式との同期は保証されません。利用前に該当ブランチの文書を読み、対象ゲームでの実機確認を行ってください。

## 対象範囲の境界と長期目標

- セマンティクスに基づく TSC 作成およびリソース管理を継続的に強化します。
- 完全なエンジンエミュレーションや汎用ゲームランナーは LiarsoftTool の対象範囲外です。
- ネイティブ Ren'Py 生成バックエンド（`--pure-renpy`）は独立した [rscript2renpy ロードマップ](https://github.com/Love-in-idleness/rscript2renpy/blob/main/docs/ROADMAP.ja.md)で管理されており、未実装です。

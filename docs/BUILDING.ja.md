# ビルドとパッケージング

[中文](BUILDING.zh.md) | [English](BUILDING.en.md) | [Русский](BUILDING.ru.md) | [日本語](BUILDING.ja.md)

[ドキュメント一覧へ戻る](README.ja.md) · [メイン README](../README.ja.md)

すべてのコマンドはリポジトリのルートディレクトリで実行します。ビルド依存はビルド環境のみに必要であり、配布バイナリの利用者が開発環境を入れる必要はありません。

## 前提依存と CMake オプション

| 対象 | 必要な依存 |
| --- | --- |
| コア / CLI | CMake 3.10+、C++17 コンパイラ、WebP、Vorbis/Ogg、静的 `uchardet`、`libcurl` 7.85+（Unix では追加で `iconv`） |
| GUI（追加） | GTK4 4.10+、libadwaita 1.5+、`gettext`、`pkg-config` |
| 音声プレビュー（追加） | GTK メディアバックエンド、GStreamer `base` / `good` プラグイン |
| テスト（追加） | `libvorbisenc`（Linux のヘッドレス GUI テストには `xvfb-run`・`xgettext`・`msgcmp` も必要） |

| CMake オプション | 既定値 | 説明 |
| --- | --- | --- |
| `BUILD_GUI` | `ON` | GTK4/libadwaita GUI をビルドします。`OFF` にすると CLI のみビルドし GUI 依存を省けます |
| `BUILD_TESTING` | `ON` | CTest テストターゲットをビルド・登録します |
| `BUILD_RUNTIME` | `OFF` | 主プロジェクト内で共有 RScript Runtime モジュールとテストを有効にします |

## Linux

Debian / Ubuntu（上記最低バージョンを満たすパッケージリポジトリを使用）：

```bash
sudo apt install build-essential cmake pkg-config libwebp-dev libvorbis-dev libogg-dev libuchardet-dev libcurl4-openssl-dev libgtk-4-dev libadwaita-1-dev gettext gstreamer1.0-plugins-base gstreamer1.0-plugins-good
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
ctest --test-dir build --output-on-failure
```

生成されるバイナリは `build/liarsofttool` と `build/liarsofttool-gui` です。CLI のみビルドする場合は構成時に `-DBUILD_GUI=OFF` を指定します。

## Windows（MSYS2 UCRT64）

MSYS2 の **UCRT64** ターミナルで依存を導入し、リポジトリルートで実行します。

```bash
pacman -S mingw-w64-ucrt-x86_64-{gcc,cmake,make,pkgconf,libadwaita,gettext-tools,libwebp,libvorbis,libogg,uchardet,curl,gstreamer,gst-plugins-base,gst-plugins-good}
cmake -S . -B build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
bash tools/bundle_windows.sh build build/windows-bundle /ucrt64
```

- 出力先 `build/windows-bundle` は事前に存在していない必要があります。
- `windows-bundle` は中間ランタイムディレクトリです。中の `bin/liarsofttool-gui.exe` を直接起動して動作確認できます。
- 音声プレビューには GStreamer プラグインとスキャナーが必要なため、GTK ランタイムと一緒に残してください。
- CLI のみビルドする場合は `-DBUILD_GUI=OFF` を指定します。GTK4/libadwaita と `bundle_windows.sh` は不要です。

## Windows 単一 EXE パッケージ

[Enigma Virtual Box](https://www.enigmaprotector.com/en/downloads.html)、Python 3.9+、GNU `objdump` を使い、上記中間ディレクトリを CLI・GUI 別の単一 EXE へパッケージします（利用者の PC にパッカーは不要です）。

```bash
python tools/pack_windows.py build/windows-bundle build/windows-single "C:/Program Files/Enigma Virtual Box/enigmavbconsole.exe"
python tests/test_windows_pack.py
```

- 出力先 `build/windows-single` は事前に存在していない必要があります。
- `liarsofttool.exe` と `liarsofttool-gui.exe` は個別に配布し、ZIP にまとめません。
- ファイル圧縮と GUI メディアサブプロセス対応が有効化され、CLI には自身に必要な DLL のみ含まれます。
- パッケージ化後は EXE 生成の確認だけでなく、変換・4 言語 UI・画像表示・音声再生を必ず検証してください。
- Linux ホストでも Wine が入っていれば同じスクリプトを利用できます（パスは `winepath` で変換されます）。

## Linux からの Windows クロスビルド

Windows ターゲット用の WebP、Vorbis/Ogg、静的 `uchardet`、`libcurl` 7.85+、および MinGW ツールチェーンを用意し、`CMAKE_PREFIX_PATH` または対応する CMake 変数で指定してください（Linux ホストのライブラリをリンクしないこと）。

CLI ビルド例：

```bash
cmake -S . -B build/win -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_SYSTEM_NAME=Windows -DBUILD_GUI=OFF \
    -DCMAKE_CXX_COMPILER=x86_64-w64-mingw32-g++-posix \
    -DCMAKE_PREFIX_PATH=/path/to/windows-dependencies
cmake --build build/win -j2
```

- GUI のクロスビルドには、一致する Windows 用 GTK4/libadwaita 開発ライブラリと `pkg-config` 設定も必要です。
- コンパイラと全ライブラリでターゲット・ランタイム・スレッドモデルを統一し、UCRT64 と MINGW64 を混在させないでください。

## オプション：RScript Runtime

RScript Runtime は主ブランチで変換器とともに管理されており、既定ビルドには含まれません。

- 主プロジェクト構成時に `-DBUILD_RUNTIME=ON` を指定すると、共有ランタイムとテストが有効になります。
- 32 ビット Windows ローダーと機能 DLL は GTK や libcurl なしで単独ビルドできます。手順は [RScript Runtime：ビルドと検証](../runtime/README.ja.md#ビルドと検証)を参照してください。

## 自動ビルド（CI）

[GitHub Actions](../.github/workflows/ci.yml) はプッシュ、プルリクエスト、手動実行時に以下をビルド・テストします。

- Linux x64 の CLI、GUI、および共有ランタイム
- Windows x64 の CLI と GUI（MSYS2 UCRT64）
- Windows x86（32 ビット）ランタイム（ゲームモジュール有効／無効の両構成）

テストは生成フィクスチャのみを使用し、実ゲームの起動やゲーム素材のアップロードは行いません。リリース公開は自動化していません。実行ログはリポジトリの Actions ページで確認できます。

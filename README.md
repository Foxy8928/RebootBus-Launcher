![Banner](https://i.imgur.com/lrbwZ9i.png)

# RebootBus Launcher

[Reboot Launcher](https://github.com/Auties00/reboot_launcher) を日本語に対応させたフォーク版です。
ランチャーの画面やメッセージを日本語で表示できます。

## 主な変更点

- 画面のテキストをすべて日本語に翻訳
- サーバーブラウザの「並び替え」「絞り込み」も日本語で表示
- バックエンドの種類名（埋め込み／リモート／ローカル）も日本語で表示
- 新しいバージョンの Flutter でビルドできるように一部を修正

## ダウンロード

[リリースページ](https://github.com/Foxy8928/RebootBus-Launcher/releases/latest) から zip ファイルをダウンロードしてください。

## 使い方

1. ダウンロードした zip を好きな場所に展開します。
2. 中にある `reboot_launcher.exe` を起動します。
3. 表示が英語のままのときは、設定画面の「言語」で日本語を選んでください。

ゲームで使う DLL は、初回起動時にランチャーが自動でダウンロードします。

### 起動しないとき

「ドキュメント」フォルダが存在しないと、ランチャーが何も表示せずに終了することがあります。
OneDrive などでドキュメントの場所を変えている場合は、その場所にフォルダがあるか確認してください。

## 自分でビルドする

必要なもの:

- [Flutter](https://docs.flutter.dev/get-started/install/windows)
- Visual Studio 2022 Build Tools（「C++ によるデスクトップ開発」）

Windows の開発者モードを有効にするか、管理者として開いた PowerShell で次を実行します。

```powershell
cd gui
flutter build windows --release
```

完成したファイルは `gui\build\windows\x64\runner\Release` に出力されます。

## クレジット

- 元のプロジェクト: [Auties00/reboot_launcher](https://github.com/Auties00/reboot_launcher)
- 日本語化: Foxy8928

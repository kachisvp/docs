# Mac_VSCode.md

## requirements

- Mac_Terminal.md

## download

ブラウザで以下を開き、モジュールをダウンロード

- https://code.visualstudio.com/docs/setup/mac

[Download Visual Studio Code for macOS]を押下

> [Downloads]に[`VSCode-darwin-universal.zip`]がダウンロードされること

## install

[Finder] > [Downloads] > [`VSCode-darwin-universal.zip`]をダブルクリックして展開
展開された[Visual Studio Code]を[Finder]の左側の[Applications]にドラッグ＆ドロップ
[Downloads] > [`VSCode-darwin-universal.zip`]を削除
[Launchpad]または[Applications]から[Visual Studio Code]を開く
[“Visual Studio Code”はインターネットからダウンロードされたアプリケーションです。]が表示されたら、[開く]を押下

> VSCodeが起動すること

[Visual Studio Code]のアイコンを[Dock]上で右クリックし、[オプション] > [Dockに追加]を選択

## settings

### [code]コマンド

[Command + Shift + P]を押下し、[Command Palette]で以下を入力して選択

```
Shell Command: Install 'code' and optionally 'copilot' commands in PATH
```

> [Shell command 'code' successfully installed in PATH.]が表示されること

Terminalを開き直し、以下のコマンドを実行

```
code --version
which code
```

> 以下が表示されること

```
# code --version
<<_version_>>
<<_commit_id_>>
arm64
# which code
/usr/local/bin/code
```

### VSCode_Settings.md

VSCode_Settings.mdを実施する
Macでは以下の通り読み替える

| VSCode_Settings.md（Windows）                    | Mac                                   |
| ------------------------------------------------ | ------------------------------------- |
| [File] > [Preferences] > [Settings]              | [Code] > [Settings...] > [Settings]   |
| [Ctrl + K, Ctrl + S]                             | [Command + K, Command + S]            |
| ショートカット例 [Ctrl + Alt + C]                 | [Control + Option + C]                |

## notes

- Macはネイティブで開発するため、Windows_Ubuntu_VSCode_RemoteDevelopment.mdの[Remote Development]は不要
- Terminalは[Control + `]で開く（Windowsの[Ctrl + @]に相当）
- フォルダを開くには、Terminalで対象のフォルダに移動して以下を実行する

```
code .
```

# Mac.md

Macを新調した際にインストールするアプリの一覧と、開発環境構築の手順を記載する

## requirements

- Apple silicon（M1以降）のMacであること
- [Apple Account]でSignIn済みであること
- 必要であれば[Mac_AppleCare.md]でAppleCare+に加入すること

---

## settings

### Trackpad

左上の[Apple menu] > [System Settings...] > [Trackpad] > [Point & Click]タブを押下 > [Tap to click]をオン

### Keyboard

左上の[Apple menu] > [System Settings...] > [Keyboard] > [Text Input] > [Input Sources]の右側の[Edit...]を押下
[Use the Caps Lock key to switch to and from ABC]をオン
[Correct spelling automatically]をオフ
[Capitalize words automatically]をオフ
[Add period with double-space]をオフ
[Use smart quotes and dashes]をオフ

左側の[Japanese - Romaji]を押下
[Live Conversion]をオフ

### Desktop & Dock

左上の[Apple menu] > [System Settings...] > [Desktop & Dock]
[Automatically hide and show the Dock]をオン
[Show suggested and recent apps in Dock]をオフ

---

## apps

以下のアプリをinstallする

| アプリ      | 入手方法  | 入手先                               | 備考                                         |
| ----------- | --------- | ------------------------------------ | -------------------------------------------- |
| Chrome      | Webサイト | https://www.google.com/chrome/       | `googlechrome.dmg`                           |
| Discord     | Webサイト | https://discord.com/download         | `Discord.dmg`                                |
| Kindle      | App Store | [`Kindle`]で検索                     | 提供元が[AMZN Mobile LLC]であることを確認    |
| Prime Video | App Store | [`Amazon Prime Video`]で検索         | 提供元が[AMZN Mobile LLC]であることを確認    |
| YouTube     | Chrome    | https://www.youtube.com/             | 公式のMacアプリはないため、Chromeからinstall |
| SourceTree  | Webサイト | https://www.sourcetreeapp.com/       | `.zip`、Atlassianアカウントが必要            |
| Zoom        | Webサイト | https://zoom.us/download             | [Zoom Workplace]の`.pkg`                     |
| Webex       | Webサイト | https://www.webex.com/downloads.html | [Mac (Apple M1 chip)]の`.dmg`を選択          |
| Teams       | App Store | [`Microsoft Teams`]で検索            |                                              |

### App Storeからinstall

[App Store]を開き、左上の検索欄に上記の検索語を入力して[Return]を押下
対象のアプリの[入手]を押下し、[インストール]を押下

> [Launchpad]または[Applications]に対象のアプリが表示されること

### Webサイトからinstall

ブラウザで上記の入手先を開き、Apple silicon版のモジュールをダウンロード

- `.dmg`の場合：[Finder] > [Downloads] > [`<file>.dmg`]をダブルクリックし、表示されたアプリを[Applications]にドラッグ＆ドロップ
- `.pkg`の場合：[Finder] > [Downloads] > [`<file>.pkg`]をダブルクリックし、インストーラーの指示に従い[続ける] > [インストール]を押下
- `.zip`の場合：[Finder] > [Downloads] > [`<file>.zip`]をダブルクリックして展開し、展開されたアプリを[Applications]にドラッグ＆ドロップ

初回起動時に[“`<app_name>`”はインターネットからダウンロードされたアプリケーションです。]が表示されたら、[開く]を押下
[Downloads]のダウンロードしたファイルを削除

> [Launchpad]または[Applications]に対象のアプリが表示され、起動できること

### YouTube

[Chrome]で https://www.youtube.com/ を開く
アドレスバー右側の[ページをアプリとしてインストール]（または右上の[︙] > [キャスト、保存、共有] > [ページをアプリとしてインストール]）を押下し、[インストール]を押下

> [Launchpad]または[Applications] > [Chrome Apps]に[YouTube]が表示されること

---

## steps

以下の順番で実施する

| No  | ファイル名           | 内容                                    |
| --- | -------------------- | --------------------------------------- |
| 01  | Mac_Terminal.md      | Terminal・zshの確認                     |
| 02  | Mac_Homebrew.md      | Command Line Tools、Homebrew            |
| 03  | Mac_Git.md           | Git                                     |
| 04  | Mac_VSCode.md        | Visual Studio Code                      |
| 05  | VSCode_Settings.md   | VSCodeの設定、Prettier、Claude Code拡張 |
| 06  | Mac_Claude.md        | Claudeデスクトップアプリ                |
| 07  | Mac_ClaudeCode.md    | Claude Code（CLI）                      |
| 08  | Mac_Node.md          | nvm、Node.js、npm                       |
| 09  | Mac_Python.md        | pyenv、Python                           |
| 10  | Mac_AWSCLI.md        | AWS CLI                                 |
| 11  | Mac_AWSCDK.md        | AWS CDK                                 |
| 12  | Mac_PostgreSQL.md    | PostgreSQL                              |
| 13  | Mac_SpringBoot.md    | Java、SpringBoot                        |
| 14  | Mac_Postman.md       | Postman                                 |
| 15  | Mac_AndroidStudio.md | AndroidStudio                           |
| 16  | Mac_Xcode.md         | Xcode、Rosetta、CocoaPods               |
| 17  | Mac_Flutter.md       | Flutter                                 |

---

## notes

- Macのデフォルトシェルは`zsh`のため、Ubuntuで`~/.bashrc`に記述していた設定は`~/.zshrc`に記述する
- Macはネイティブで開発するため、WSLやVSCodeの[Remote Development]は不要

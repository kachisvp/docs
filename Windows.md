# Windows.md

Windowsを新調した際にインストールするアプリの一覧と、開発環境構築の手順を記載する

## requirements

- Windows 11（x64）であること
- [Microsoftアカウント]または組織のアカウントでSignIn済みであること
- WSL2を使用するため、BIOS/UEFIで仮想化支援機能（Intel VT-x / AMD-V）が有効であること

---

## settings

### ファイル名拡張子・隠しファイルの表示

[エクスプローラー]を開き、上部の[表示] > [表示]を押下
[ファイル名拡張子]、[隠しファイル]をオン

**手順書中の`.exe`・`.msi`等のファイルや、`.gitignore`等の隠しファイルを判別できるようにするため**

---

## apps

以下のアプリをinstallする

| アプリ      | 入手方法          | 入手先                                       | 備考                                         |
| ----------- | ----------------- | -------------------------------------------- | -------------------------------------------- |
| Chrome      | Webサイト         | https://www.google.com/chrome/               | `ChromeSetup.exe`                            |
| Discord     | Webサイト         | https://discord.com/download                 | `DiscordSetup.exe`                           |
| Kindle      | Webサイト         | https://www.amazon.co.jp/kindle-dbs/fd/kcp   | [Kindle for PC]の`.exe`                      |
| Prime Video | Microsoft Store   | [`Amazon Prime Video`]で検索                 | 発行元が[Amazon Development Centre]であることを確認 |
| YouTube     | Chrome            | https://www.youtube.com/                     | 公式のWindowsアプリはないため、Chromeからinstall |
| SourceTree  | Webサイト         | https://www.sourcetreeapp.com/               | `.exe`、Atlassianアカウントが必要            |
| Zoom        | Webサイト         | https://zoom.us/download                     | [Zoom Workplace]の`.exe`                     |
| Webex       | Webサイト         | https://www.webex.com/downloads.html         | [Windows (64-bit)]の`.msi`を選択             |
| Teams       | Microsoft Store   | [`Microsoft Teams`]で検索                    | 発行元が[Microsoft Corporation]であることを確認 |

### Microsoft Storeからinstall

[スタート] > [Microsoft Store]を開き、上部の検索欄に上記の検索語を入力して[Enter]を押下
対象のアプリの[入手]を押下

> [スタート] > [すべてのアプリ]に対象のアプリが表示されること

### Webサイトからinstall

ブラウザで上記の入手先を開き、Windows（x64）版のモジュールをダウンロード

- `.exe`の場合：[エクスプローラー] > [ダウンロード] > [`<file>.exe`]をダブルクリックし、インストーラーの指示に従う
- `.msi`の場合：[エクスプローラー] > [ダウンロード] > [`<file>.msi`]をダブルクリックし、インストーラーの指示に従う

[このアプリがデバイスに変更を加えることを許可しますか?]が表示されたら、発行元を確認して[はい]を押下
[ダウンロード]のダウンロードしたファイルを削除

> [スタート] > [すべてのアプリ]に対象のアプリが表示され、起動できること

### YouTube

[Chrome]で https://www.youtube.com/ を開く
アドレスバー右側の[ページをアプリとしてインストール]（または右上の[︙] > [キャスト、保存、共有] > [ページをアプリとしてインストール]）を押下し、[インストール]を押下

> [スタート] > [すべてのアプリ]に[YouTube]が表示されること

---

## steps

以下の順番で実施する

| No  | ファイル名                                 | 内容                                    |
| --- | ------------------------------------------ | --------------------------------------- |
| 01  | Windows_Ubuntu.md                          | WSL、Ubuntu、Claude Code（CLI）         |
| 02  | Windows_Ubuntu_Git.md                      | Git                                     |
| 03  | Windows_VSCode.md                          | Visual Studio Code                      |
| 04  | VSCode_Settings.md                         | VSCodeの設定、Prettier、Claude Code拡張 |
| 05  | Windows_Claude.md                          | Claudeデスクトップアプリ                |
| 06  | Windows_Ubuntu_VSCode_RemoteDevelopment.md | VSCodeからUbuntuへの接続                |
| 07  | Windows_Ubuntu_Node.md                     | nvm、Node.js、npm                       |
| 08  | Windows_Ubuntu_Python.md                   | pyenv、Python                           |
| 09  | Windows_Ubuntu_AWSCLI.md                   | AWS CLI                                 |
| 10  | Windows_Ubuntu_AWSCDK.md                   | AWS CDK                                 |
| 11  | Windows_Ubuntu_Flutter.md                  | Flutter                                 |

- ProxyServer環境下の場合、各手順の実施後にWindows_Proxy.mdの該当箇所を実施する
- AWS CLI・AWS CDKを使用する前に、AWSCDK_Bootstrap.mdでBootstrapを実施しておく

---

## notes

- 開発はWSL上のUbuntuで行い、VSCodeは[Remote Development]でUbuntuに接続して使用する
- Ubuntuのデフォルトシェルは`bash`のため、設定は`~/.bashrc`に記述する（Macでは`~/.zshrc`）
- ソースコードはWindows側（`/mnt/c/...`）ではなく、Ubuntu側（`~/dev/...`）に配置する。Windows側に配置するとファイルアクセスが遅くなるため

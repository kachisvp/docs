# Windows_Ubuntu_Flutter.md

## requirements

- Windows_Ubuntu.md
- Ubuntu上でGit / curl / unzip / zipなどが使えること

## install

Ubuntuを開き、以下のコマンドを実行

```bash
mkdir -p ~/dev
cd ~/dev
git clone https://github.com/flutter/flutter.git -b stable flutter
```

## path settings

Flutterコマンドを使えるようにPATHを追加

```bash
echo 'export PATH="$HOME/dev/flutter/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

## prerequisites

Flutterの開発に必要なパッケージをインストール

```bash
sudo apt update
sudo apt install -y git curl unzip xz-utils zip libglu1-mesa clang cmake ninja-build pkg-config libgtk-3-dev liblzma-dev
```

## verify

インストール後に以下を実行して確認

```bash
which flutter
flutter --version
flutter doctor -v
```

> 以下が表示されること

```
# which flutter
/home/<<_linux_username_>>/dev/flutter/bin/flutter
# flutter --version
Flutter <<_version_>> • channel stable • https://github.com/flutter/flutter.git
# flutter doctor -v
[✓] Flutter (Channel stable, <<_version_>>, on Ubuntu ...)
[✓] Linux toolchain - develop for Linux desktop
```

## notes

- Windows側のFlutter SDKをUbuntuから直接呼び出すと、WSL/Ubuntu環境では不安定になることがあるため、Ubuntu側にFlutter SDKを別途入れる構成を推奨する
- `flutter doctor` で追加の依存関係エラーが出た場合は、その内容に応じて必要なパッケージを追加する

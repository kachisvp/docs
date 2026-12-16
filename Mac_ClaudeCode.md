# Mac_ClaudeCode.md

## requirements

- Mac_Terminal.md
- Mac_Claude.md

## install

Terminalを開き、以下のコマンドを実行

```
curl -fsSL https://claude.ai/install.sh | bash
```

> 以下が表示されること

```
Setting up Claude Code...

✔ Claude Code successfully installed!

  Version: <<_version_>>

  Location: ~/.local/bin/claude


  Next: Run claude --help to get started

⚠ Setup notes:
  ● Native installation exists but ~/.local/bin is not in your PATH. Run:

    echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc


✅ Installation complete!
```

## settings

**[Setup notes]が表示された場合のみ**

Terminalを開き、以下のコマンドを実行

```
cat ~/.zshrc
echo -e '\n# claude settings' >> ~/.zshrc
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
cat ~/.zshrc
source ~/.zshrc
```

Terminalを開き、以下のコマンドを実行

```
claude --version
which claude
```

> 以下が表示されること

```
# claude --version
<<_version_>> (Claude Code)
# which claude
/Users/<<_mac_username_>>/.local/bin/claude
```

## login

Terminalを開き、以下のコマンドを実行

```
claude
```

[Select login method]が表示されたら、[Claude account with subscription]を選択
ブラウザで[Claude Code would like to connect to your Claude chat account]が表示されたら、[Authorize]を押下

> Terminalに[Login successful]が表示されること

## commands

Terminalを開き、以下のコマンドを実行

```
# バージョン確認
claude --version

# 環境の診断
claude doctor

# アップデート
claude update
```

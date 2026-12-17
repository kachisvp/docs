# Mac_Python.md

## requirements

- Mac_Terminal.md
- Mac_Homebrew.md
- Mac_Git.md

## install

Terminalを開き、以下のコマンドを実行

```
brew update && brew upgrade
# 後の[pyenv install 3.13.18]で失敗するため、installする
brew install openssl readline sqlite3 xz tcl-tk@8 libb2 zstd
# brew uninstall openssl readline sqlite3 xz tcl-tk@8 libb2 zstd
brew install pyenv

cat ~/.zshrc
echo -e '\n# pyenv settings' >> ~/.zshrc
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init - zsh)"' >> ~/.zshrc
cat ~/.zshrc
source ~/.zshrc

pyenv --version
```

> 以下が表示されること

```
pyenv <<_version_>>
```

Terminalを開き、以下のコマンドを実行

```
# installするPythonのversionを確認
pyenv install --list | grep -v "[a-z]"
# [3.13]系の最新をinstall
pyenv install 3.13.18
pyenv versions
pyenv global 3.13.18
which python
python --version
pip --version
```

> 以下が表示されること

```
# which python
/Users/<<_mac_username_>>/.pyenv/shims/python
# python -V
Python 3.13.18
# pip -V
pip <<_version_>> from /Users/<<_mac_username_>>/.pyenv/versions/3.13.18/lib/python3.13/site-packages/pip (python 3.13)
```

## notes

- macOSには`python3`（`/usr/bin/python3`）が同梱されているが、システム用のため使用しない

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

## commands

Terminalを開き、以下のコマンドを実行

```
# インストール済みのPythonの一覧
pyenv versions
# 新しいPythonのinstall（pyenvのアップデート後に実行）
brew upgrade pyenv
pyenv install <<_python_version_>>
pyenv global <<_python_version_>>
# プロジェクトのディレクトリでのみ使用するPythonを指定（.python-versionが作成される）
pyenv local <<_python_version_>>
# 不要になったPythonのuninstall
pyenv uninstall <<_python_version_>>

# pip自身のアップデート
python -m pip install --upgrade pip
# パッケージのinstall / uninstall
pip install <<_package_name_>>
pip uninstall <<_package_name_>>
# インストール済みのパッケージの一覧
pip list
# アップデート可能なパッケージの一覧
pip list --outdated
```

プロジェクトごとの仮想環境は、Terminalを開き、以下のコマンドを実行

```
cd <<_project_dir_>>
# 仮想環境の作成（.venvディレクトリが作成される）
python -m venv .venv
# 仮想環境の有効化
source .venv/bin/activate
which python
python --version

# 仮想環境にパッケージをinstall
pip install --upgrade pip
pip install <<_package_name_>>
# requirements.txtの出力 / requirements.txtからのinstall
pip freeze > requirements.txt
pip install -r requirements.txt

# 仮想環境の無効化
deactivate
# 仮想環境の削除（作り直す場合）
rm -rf .venv
```

> 以下が表示されること

```
# source .venv/bin/activate（プロンプトの先頭に(.venv)が表示される）
(.venv) <<_mac_username_>>@<<_hostname_>> <<_project_dir_>> %
# which python
<<_project_dir_>>/.venv/bin/python
# python --version
Python 3.13.18
```

## notes

- macOSには`python3`（`/usr/bin/python3`）が同梱されているが、システム用のため使用しない
- `.venv`はGitの管理対象外とするため、プロジェクトの`.gitignore`に`.venv/`を追記する
- 仮想環境は作成時のPythonのパスを参照するため、`pyenv uninstall`したPythonで作った`.venv`は動かなくなる。その場合は`.venv`を削除して作り直す

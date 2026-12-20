# Mac_PostgreSQL.md

## requirements

- Mac_Terminal.md
- Mac_Homebrew.md

## install

### PostgreSQL

Terminalを開き、以下のコマンドを実行

```
brew update && brew upgrade
# installできるPostgreSQLのversionを確認
brew search postgresql
# [17]系をinstall
brew install postgresql@17
# brew uninstall postgresql@17
```

`postgresql@17`はkeg-only（`/opt/homebrew/bin`にリンクされない）のため、PATHを通す

```
cat ~/.zshrc
echo -e '\n# PostgreSQL settings' >> ~/.zshrc
echo 'export PATH="/opt/homebrew/opt/postgresql@17/bin:$PATH"' >> ~/.zshrc
cat ~/.zshrc
source ~/.zshrc

which psql
psql --version
```

> 以下が表示されること

```
# which psql
/opt/homebrew/opt/postgresql@17/bin/psql
# psql --version
psql (PostgreSQL) 17.<<_version_>> (Homebrew)
```

### 起動

Terminalを開き、以下のコマンドを実行

```
# Mac起動時に自動で起動する様に登録して起動
brew services start postgresql@17
brew services list
```

> 以下が表示されること

```
Name          Status  User                   File
postgresql@17 started <<_mac_username_>> ~/Library/LaunchAgents/homebrew.mxcl.postgresql@17.plist
```

### 接続確認

Homebrewでinstallした場合、Macのユーザー名と同名のスーパーユーザーが作成されている

Terminalを開き、以下のコマンドを実行

```
psql -d postgres
```

> 以下が表示されること

```
psql (17.<<_version_>> (Homebrew))
Type "help" for help.

postgres=#
```

以下のSQLを実行し、[`\q`]で終了

```
SELECT version();
\q
```

> プロンプトが`postgres=#`から、Terminalの通常の表示（末尾が`%`）に戻ること

**`createuser`、`createdb`、`psql`はTerminalのコマンドのため、`postgres=#`や`postgres-#`が表示されている状態では実行されない。表示されている場合は、[`\q`]で終了してから実行すること**

### postgresユーザーの作成

Homebrewでinstallした場合、慣例的に使われる`postgres`ユーザーは作成されないため、スーパーユーザーとして作成する

**ローカル専用のため、パスワードは簡単な値（`postgres`）で構わない。普段使っているパスワードや、他環境（RDS等）のパスワードは使い回さないこと**

Terminalを開き、以下のコマンドを実行

```
createuser -s postgres
psql -d postgres -c "ALTER ROLE postgres WITH PASSWORD 'postgres';"
```

> [`ALTER ROLE`]が表示されること

### databaseの作成

Terminalを開き、以下のコマンドを実行

```
createdb -U postgres -h localhost fasse
createdb -U postgres -h localhost fasse_test
psql -U postgres -h localhost -l
```

> 一覧に`fasse`、`fasse_test`が表示され、Ownerが`postgres`であること

- `fasse`: ローカル起動で使うデータベース
- `fasse_test`: 自動テストで使うデータベース。テストのたびにデータを削除・投入するため、`fasse`とは分ける

以下のコマンドで接続できることを確認

```
psql -U postgres -h localhost -d fasse
```

> [`fasse=#`]が表示されること。[`\q`]で終了

## commands

Terminalを開き、以下のコマンドを実行

```
# 起動・停止・再起動
brew services start postgresql@17
brew services stop postgresql@17
brew services restart postgresql@17

# 状態確認
brew services list
pg_isready -h localhost

# アップデート（[17]系内のマイナーバージョンアップ）
brew update && brew upgrade postgresql@17
brew services restart postgresql@17
```

## notes

- 接続情報は以下の通り
  - ホスト：`localhost`
  - ポート：`5432`
  - ユーザー：`postgres`
  - パスワード：`postgres`
  - データベース：`fasse`、`fasse_test`
  - JDBC URL：`jdbc:postgresql://localhost:5432/fasse`
  - データディレクトリ：`/opt/homebrew/var/postgresql@17`
  - ログ：`/opt/homebrew/var/log/postgresql@17.log`
- installするメジャーバージョンは、本番環境（RDS等）のバージョンに合わせること。異なるメジャーバージョンを使う場合は、上記の`17`を読み替える
- Homebrewの初期設定では`localhost`からの接続はパスワードなしで許可（`trust`）されているため、パスワードを間違えても接続できる。外部からの接続は受け付けない。外部公開する設定（`listen_addresses`の変更等）は行わないこと
- メジャーバージョンアップ（例：`17`→`18`）はデータディレクトリの互換性がないため、`pg_dump`でバックアップを取得してから新バージョンをinstallし、リストアすること
- GUIクライアントが必要な場合は、VSCodeの拡張機能等を利用する

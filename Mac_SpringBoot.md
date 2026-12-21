# Mac_SpringBoot.md

SpringBoot（`fasse_back`）を開発するため、Java 21、VSCodeの拡張機能をインストールする

## requirements

- Mac_Terminal.md
- Mac_Homebrew.md
- Mac_Git.md
- Mac_VSCode.md
- Mac_PostgreSQL.md
- VSCode_Settings.md

## install

### Java 21

**`fasse_back`は`build.gradle`の`toolchain`でJava 21を指定しているため、Java 21（Eclipse Temurin）をインストールする**

Terminalを開き、以下のコマンドを実行

```
brew update && brew upgrade
# [Password:]が表示されたら、Macのログインパスワードを入力
brew install --cask temurin@21
/usr/libexec/java_home -V
```

> 以下が表示されること

```
Matching Java Virtual Machines (1):
    21.<<_version_>> (arm64) "Eclipse Adoptium" - "OpenJDK 21.<<_version_>>" /Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home
/Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home
```

### JAVA_HOME

Terminalを開き、以下のコマンドを実行

```
cat ~/.zshrc
echo -e '\n# java settings' >> ~/.zshrc
echo 'export JAVA_HOME=$(/usr/libexec/java_home -v 21)' >> ~/.zshrc
echo 'export PATH="$JAVA_HOME/bin:$PATH"' >> ~/.zshrc
cat ~/.zshrc
source ~/.zshrc

echo $JAVA_HOME
java --version
which java
```

> 以下が表示されること

```
# echo $JAVA_HOME
/Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home
# java --version
openjdk 21.<<_version_>> <<_date_>> LTS
OpenJDK Runtime Environment Temurin-21.<<_version_>> (build 21.<<_version_>>-LTS)
OpenJDK 64-Bit Server VM Temurin-21.<<_version_>> (build 21.<<_version_>>-LTS, mixed mode, sharing)
# which java
/Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home/bin/java
```

### SPRING_PROFILES_ACTIVE

**`fasse_back`をローカルで起動する際は`local`プロファイルを使用するため、環境変数に設定する**

Terminalを開き、以下のコマンドを実行

```
cat ~/.zshrc
echo -e '\n# spring boot settings' >> ~/.zshrc
echo 'export SPRING_PROFILES_ACTIVE=local' >> ~/.zshrc
cat ~/.zshrc
source ~/.zshrc

echo $SPRING_PROFILES_ACTIVE
```

> 以下が表示されること

```
local
```

**VSCodeは起動時に環境変数を読み込むため、起動中の場合は[Command + Q]で終了してから起動し直すこと**

### Gradle

**`fasse_back`はGradle Wrapper（`gradlew`）を使用するため、Gradle本体のインストールは不要**

### PostgreSQL

**ローカルの開発・自動テストでPostgreSQLを使用する。インストール、`postgres`ユーザー、`fasse`・`fasse_test`の作成はMac_PostgreSQL.mdで実施済み**

Terminalを開き、以下のコマンドを実行

```
psql -U postgres -h localhost -l
```

> 一覧に`fasse`、`fasse_test`が表示されること

## extensions

[Visual Studio Code] > [左側の Extensions]を押下
[Search Extensions in Marketplace]で以下を検索して[install]を押下

- Extension Pack for Java
- Gradle for Java
- Spring Boot Extension Pack

## settings

### VSCode Settings

[Code] > [Settings...] > [Settings]を押下 > 右上の[Open Settings (JSON)]を押下
以下の設定を追加

```
{
    "java.jdt.ls.java.home": "/Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home",
    "java.configuration.runtimes": [
        {
            "name": "JavaSE-21",
            "path": "/Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home",
            "default": true
        }
    ],
    "java.import.gradle.java.home": "/Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home"
}
```

## verify

### clone

Terminalを開き、以下のコマンドを実行

```
mkdir -p ~/dev/workspaces
cd ~/dev/workspaces
git clone <<_repository_url_>>
cd fasse_back
code .
```

### application-\*.yaml

`src/main/resources/application-*.yaml`はDBのパスワード等を直接記載するため、`.gitignore`の対象としてリポジトリに含めていない
`src/main/resources/`に以下の2ファイルを作成する

**作成したファイルはコミットしないこと**

`src/main/resources/application-local.yaml`: ローカル起動用

```
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/fasse
    username: postgres
    password: postgres

fasse:
  jwt:
    # localプロファイルでは認証を行わないため、JWTの公開鍵は設定不要
    public-key-pem: ""
  cors:
    allowed-origins: http://localhost:5000
```

`src/main/resources/application-test.yaml`: 自動テスト用

```
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/fasse_test
    username: postgres
    password: postgres

fasse:
  jwt:
    # テストではテストコード内で生成した鍵ペアの公開鍵を設定するため空とする
    public-key-pem: ""
  cors:
    allowed-origins: http://localhost:5000
```

- ユーザー・パスワードはMac_PostgreSQL.mdで作成した`postgres` / `postgres`

Terminalを開き、以下のコマンドを実行

```
git status
```

> `application-local.yaml`、`application-test.yaml`が表示されないこと（`.gitignore`の対象であること）

### build

VSCodeで[Control + `]を押下してTerminalを開き、以下のコマンドを実行

```
# ビルド（テスト・カバレッジ80%の検証を含む）
./gradlew build
```

> 以下が表示されること

```
BUILD SUCCESSFUL in <<_time_>>
```

**初回はGradle本体・依存ライブラリをダウンロードするため、時間がかかる**

### bootRun

VSCodeのTerminalで以下のコマンドを実行

```
./gradlew bootRun
```

> 以下が表示されること

```
Authentication is DISABLED (local profile)
...
Tomcat started on port 8080 (http) with context path '/'
Started FasseBackApplication in <<_time_>> seconds
```

別のTerminalを開き、以下のコマンドを実行

```
curl http://localhost:8080/items
```

> JSONが返却されること（データが空の場合は`[]`）

起動したTerminalで[Control + C]を押下して停止

**VSCodeからデバッグ実行する場合は、[左側の Run and Debug] > [fasse_back (local)] を選択して [Start Debugging] を押下**

## commands

Terminalを開き、以下のコマンドを実行

```
# PostgreSQLの起動・再起動・停止
brew services start postgresql@17
brew services restart postgresql@17
brew services stop postgresql@17

# fasse_back（プロジェクトのフォルダで実行）
# キャッシュを使用せず最新の情報に更新
./gradlew --refresh-dependencies
# ビルド（テスト・カバレッジ80%の検証を含む）
./gradlew build
# テスト（fasse_testを使用する）
./gradlew test
# カバレッジレポート（build/reports/jacoco/test/html/index.html）
./gradlew jacocoTestReport
# 開発用DB（fasse）の全データを削除してテストデータを投入
./gradlew seedLocal -Pconfirm=yes
# ローカル起動（SPRING_PROFILES_ACTIVE=localが必要）
./gradlew bootRun
```

## notes

- macOSには`/usr/bin/java`が存在するが、JDKがインストールされていない場合にインストールを促すだけのスタブのため使用しない
- `which java`が`/Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home/bin/java`となっていることを確認する
- `./gradlew seedLocal -Pconfirm=yes`は`fasse`の全データを削除してから投入するため、登録済みのデータはすべて消える
- `./gradlew test`は`fasse_test`のデータを削除・投入する。データベース名が`_test`で終わらない場合、テストデータの投入は中止される
- APIの動作確認はMac_Postman.mdで行う

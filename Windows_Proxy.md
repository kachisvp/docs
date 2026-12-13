# Windows_Proxy.md

**ProxyServer環境下の場合、以下の設定を実施すること**

## requirements

- Windows_Ubuntu.md
- Windows_Ubuntu_Git.md（[Git]の設定時）
- Windows_Ubuntu_Node.md（[npm]の設定時）
- Windows_VSCode.md, Windows_Ubuntu_VSCode_RemoteDevelopment.md（[VSCode]の設定時）

## Ubuntu

### [~/.bashrc]を修正

Ubuntuを開き、以下のコマンドを実行

```
printenv http_proxy https_proxy no_proxy HTTP_PROXY HTTPS_PROXY NO_PROXY
cat ~/.bashrc
echo -e "\n# proxy settings" >> ~/.bashrc
echo 'proxy_server=http://<<_proxy_>>:8080' >> ~/.bashrc
echo 'export http_proxy=${proxy_server}' >> ~/.bashrc
echo 'export https_proxy=$http_proxy' >> ~/.bashrc
echo 'export no_proxy=localhost,127.0.0.1,::1,169.254.169.254' >> ~/.bashrc
echo 'export HTTP_PROXY=$http_proxy' >> ~/.bashrc
echo 'export HTTPS_PROXY=$https_proxy' >> ~/.bashrc
echo 'export NO_PROXY=$no_proxy' >> ~/.bashrc
cat ~/.bashrc
source ~/.bashrc
printenv http_proxy https_proxy no_proxy HTTP_PROXY HTTPS_PROXY NO_PROXY
```

> 以下が表示されること

```
http://<<_proxy_>>:8080
http://<<_proxy_>>:8080
localhost,127.0.0.1,::1,169.254.169.254
http://<<_proxy_>>:8080
http://<<_proxy_>>:8080
localhost,127.0.0.1,::1,169.254.169.254
```

### [/etc/apt/apt.conf.d/proxy.conf]を修正

Ubuntuを開き、以下のコマンドを実行

```
su -
touch /etc/apt/apt.conf.d/proxy.conf

echo 'Acquire::http::Proxy "http://<<_proxy_>>:8080";' >> /etc/apt/apt.conf.d/proxy.conf
echo 'Acquire::https::Proxy "http://<<_proxy_>>:8080";' >> /etc/apt/apt.conf.d/proxy.conf

exit
cat /etc/apt/apt.conf.d/proxy.conf
```

> 以下が表示されること

```
Acquire::http::Proxy "http://<<_proxy_>>:8080";
Acquire::https::Proxy "http://<<_proxy_>>:8080";
```

### Git

**Windows_Ubuntu_Git.mdでGitをinstallした後に実施する**

Ubuntuを開き、以下のコマンドを実行

```
git config --global http.proxy http://<<_proxy_>>:8080
git config --global https.proxy http://<<_proxy_>>:8080
git config --global url."https://".insteadOf git://

# reset settings
# git config --global --unset http.proxy
# git config --global --unset https.proxy
# git config --global --unset url."https://".insteadOf

# confirm settings
git config --global --list
```

> 以下が表示されること

```
http.proxy=http://<<_proxy_>>:8080
https.proxy=http://<<_proxy_>>:8080
url.https://.insteadof=git://
```

### npm

**Windows_Ubuntu_Node.mdでNode.js・npmをinstallした後に実施する**

Ubuntuを開き、以下のコマンドを実行

```
npm -g config set proxy http://<<_proxy_>>:8080
npm -g config set https-proxy http://<<_proxy_>>:8080
npm -g config set registry http://registry.npmjs.org/
npm -g config set strict-ssl false

# reset settings
# npm -g config delete proxy
# npm -g config delete https-proxy
# npm -g config delete registry
# npm -g config delete strict-ssl

# confirm settings
npm -g config list
```

> 以下が表示されること

```
https-proxy = "http://<<_proxy_>>:8080"
proxy = "http://<<_proxy_>>:8080"
registry = "http://registry.npmjs.org/"
strict-ssl = false
```

## VSCode

### User settings

**Windows_VSCode.mdでVSCodeをinstallした後に実施する**

[Visual Studio Code] > [File] > [Preferences] > [Settings]を押下
[User]タブを選択し、右上の[Open Settings (JSON)]を押下
以下の設定が存在しない場合、追記する

```
  "http.proxy": "http://<<_proxy_>>:8080",
  "http.proxyStrictSSL": false,
  "http.noProxy": ["localhost", "127.0.0.1", "::1", "169.254.169.254"],
```

[Visual Studio Code]を再起動する

> [左側の Extensions]の[Search Extensions in Marketplace]で拡張機能が検索できること

### Remote settings（WSL: Ubuntu）

**Windows_Ubuntu_VSCode_RemoteDevelopment.mdでUbuntuに接続した後に実施する**

[Visual Studio Code] > [左側の Remote Explorer]を押下
[WSL TARGET] > [Ubuntu] > [右側の Connect in Current Window]を押下
[File] > [Preferences] > [Settings]を押下
[Remote [WSL: Ubuntu]]タブを選択し、右上の[Open Settings (JSON)]を押下
以下の設定が存在しない場合、追記する

```
  "http.proxy": "http://<<_proxy_>>:8080",
  "http.proxyStrictSSL": false,
  "http.noProxy": ["localhost", "127.0.0.1", "::1", "169.254.169.254"],
```

[Visual Studio Code]を再起動し、再度Ubuntuに接続する

> [左側の Extensions]で[WSL: UBUNTU - INSTALLED]に拡張機能がinstallできること

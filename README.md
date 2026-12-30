# OpenCIA APT repository

Ubuntu 24.04 (Noble) only, AMD64 and ARM64. Includes the CLI and C++ development files.
Ubuntu 24.04 の AMD64 と ARM64 用です。CLI と C++ の開発用ファイルを含みます。

The signing key fingerprint is `771818B28497D45C615ADE917163D56690DA1F76`.
The following commands check the fingerprint before adding a key scoped to this repository.
署名鍵の指紋を確認してから、このリポジトリ専用の鍵を登録します。

```sh
(
  set -eu
  url=https://raw.githubusercontent.com/KARURA-project/opencia-apt/main/noble
  key=$(mktemp)
  trap 'rm -f "$key"' EXIT
  curl -fsSL "$url/opencia.gpg" -o "$key"
  test "$(gpg --show-keys --with-colons "$key" | awk -F: '$1=="fpr" {print $10; exit}')" = 771818B28497D45C615ADE917163D56690DA1F76
  sudo install -Dm644 "$key" /etc/apt/keyrings/opencia.gpg
  echo "deb [arch=amd64,arm64 signed-by=/etc/apt/keyrings/opencia.gpg] $url ./" | sudo tee /etc/apt/sources.list.d/opencia.list
  sudo apt update
  sudo apt install opencia
  opencia_cli version
)
```

## Remove / 削除

```sh
sudo apt remove opencia
sudo rm /etc/apt/sources.list.d/opencia.list /etc/apt/keyrings/opencia.gpg
sudo apt update
```

[Source and releases](https://github.com/KARURA-project/OpenCIA)

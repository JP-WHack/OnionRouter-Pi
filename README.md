# OnionRouter-Pi

> 接続した端末の通信を、まるごと Tor に通す透過ゲートウェイ。

`Bash`&nbsp;&nbsp;`Raspberry Pi`&nbsp;&nbsp;`MIT`

───────────────

## Overview

Raspberry Pi または Debian 上に Tor 透過プロキシゲートウェイを構築するスクリプト。Ethernet で接続したすべての端末の通信を、自動的に Tor ネットワーク経由にルーティングする。プライバシーとネットワークの学習・研究用途を想定している。

## Features

- 完全自動のセットアップ
- Ethernet 経由の透過プロキシ
- DHCP サーバーの自動設定
- DNS を Tor 経由で解決
- Kill Switch（Tor 以外の通信を遮断）
- 冪等な実行と再起動後の自動起動

## Requirements

- Raspberry Pi（推奨）または Debian 11 / 12
- root または sudo 権限
- Wi-Fi 側のインターネット接続とイーサネットポート

## Usage

```bash
sudo bash tor.sh
sudo reboot
```

再起動後、端末を Ethernet で接続すると自動で IP を取得し、通信が Tor 経由になる。`https://check.torproject.org` で確認できる。

## Notice

自分が所有するシステムと、明示的に許可された環境でのみ使用すること。Tor は匿名性を提供するが、絶対的なセキュリティではない。適用される法律・規制の遵守は利用者の責任となる。

## License

MIT License — 誰でも自由に利用・改変・再配布できる。詳細は [LICENSE](LICENSE) を参照。

───────────────

<sub>MIT License · JP-WHack</sub>

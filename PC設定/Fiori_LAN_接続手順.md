# Fiori 開発サーバーに自宅のスマートフォンから接続する手順

## 1. 目的・前提

Windows PC の VS Code で起動した SAP Fiori / SAPUI5 開発用サーバーに、同じ家庭内 LAN のスマートフォンやタブレットから接続する。BTP へのデプロイやインターネットへの公開は不要。

以下ではポート 8080 を例とする。実際の起動ログに表示されるポートと URL パスを使用すること。実機未確認のため、原因はまだ特定していない。

## 2. PC の IP アドレスを確認する

コマンドプロンプトで実行する。

```cmd
ipconfig
```

Wi-Fi アダプターの IPv4 アドレスを確認する（例：192.168.1.10）。VPN や仮想アダプターのアドレスと間違えないこと。

## 3. Fiori 開発サーバーを起動する

VS Code のターミナルでプロジェクトのルートに移動し、通常の起動コマンドを実行する。

```bash
npm start
```

`package.json` の `scripts.start` を確認する。UI5 CLI を直接使用する構成の場合、次の方法で外部端末からの接続を許可できる。

```bash
npx ui5 serve --accept-remote-connections --port 8080
```

Fiori tools の `fiori run` を使用している場合は、既存の設定ファイルや起動オプションを維持し、`npx fiori run --help` で `--accept-remote-connections` の対応を確認してから追加する。CAP や別のサーバーでは設定方法が異なる。

## 4. 待ち受け状態を確認する

PowerShell で実行する。

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen
```

- `127.0.0.1` または `::1` のみ：ループバック限定。外部端末から接続できない。
- `0.0.0.0`：全 IPv4 インターフェースで待ち受け。
- `192.168.1.10`：該当 LAN アドレスで待ち受け。
- `::`：IPv6 の全インターフェース。IPv4 接続の可否は実際に確認する。

PC 自身のブラウザで `http://192.168.1.10:8080/` を試す。元の URL が `/test/flpSandbox.html` などの場合は、そのパスとクエリも維持する。

## 5. Windows ファイアウォールを設定する

信頼できる自宅 Wi-Fi がプライベートネットワークになっていることを確認する。

```powershell
Get-NetConnectionProfile
```

管理者権限の PowerShell で、必要な場合のみ受信規則を追加する。

```powershell
New-NetFirewallRule -DisplayName "Fiori Dev LAN 8080" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8080 -Profile Private -RemoteAddress LocalSubnet
```

GUI では `wf.msc` → 受信の規則 → 新しい規則 → ポート → TCP 8080 → 接続を許可 → プライベートのみ → 名前を設定。作成後、規則のプロパティの「スコープ」でリモート IP をローカルサブネットに限定する。

ファイアウォール全体を無効にしない。会社管理 PC では管理者の許可を得る。

## 6. スマートフォンからアクセスする

1. PC とスマートフォンを同じ家庭内 LAN に接続する。
2. Safari / Chrome で `http://192.168.1.10:8080/` を開く（実際の IP・ポート・パスに置換）。
3. 画面表示、検索、OData 通信などを確認する。

スマートフォン側で `localhost` を指定すると、スマートフォン自身を指すため接続できない。

## 7. 接続できない場合の切り分け

| 症状 | 確認する内容 |
|---|---|
| PC の localhost でも開かない | サーバー起動ログ、ポート、URL パス |
| localhost は開くが PC の LAN IP では開かない | 待ち受けアドレス、ホスト制限、ファイアウォール |
| PC の LAN IP では開くがスマホでは開かない | 受信規則、Wi-Fi の端末間通信、ゲスト Wi-Fi、VPN |
| HTTP 403 / Invalid Host | 開発サーバーの許可ホスト設定 |
| 画面は開くがデータが取得できない | OData URL、プロキシ、認証、CORS、バックエンド接続 |
| カメラが利用できない | HTTPS とブラウザ権限。LAN IP の HTTP は通常セキュアコンテキストではない |

別の Windows PC があれば、TCP 接続を確認できる。

```powershell
Test-NetConnection 192.168.1.10 -Port 8080
```

`TcpTestSucceeded : True` なら TCP 接続は成功。HTTP やアプリの正常動作までは保証しない。

## 8. 安全な運用・終了

- ルーターのポート転送や DMZ、公開トンネルは設定しない。
- 開発用サーバーは信頼できる LAN 内のテストに限定し、機密データを扱わない。
- PC のスリープやサーバー停止中はアクセスできない。
- テスト終了後は Ctrl+C でサーバーを停止する。
- 不要になった受信規則は管理者 PowerShell で削除する。

```powershell
Remove-NetFirewallRule -DisplayName "Fiori Dev LAN 8080"
```

## 結論

自宅 LAN 内で Fiori を複数端末から利用することは技術的に可能。まず待ち受け設定を確認し、次に Windows ファイアウォール、最後に Wi-Fi の端末間通信を確認する。

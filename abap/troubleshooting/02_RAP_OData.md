# RAP / OData サービス障害調査
| Tコード・ツール | 用途・操作・確認ポイント |
|---|---|
| /IWFND/ERROR_LOG | Gateway側エラーログ。時刻・ユーザーで検索し、HTTP状態、サービス、エラー詳細、要求情報を確認。 |
| /IWBEP/ERROR_LOG | バックエンド側エラーログ。例外・ABAP処理を確認。Hub構成ではバックエンド側で実施。 |
| /IWFND/GW_CLIENT | Gateway ClientでURL、HTTPメソッド、ヘッダーを確認。まずGETやメタデータ取得で検証。 |
| /IWFND/V4_ADMIN | OData V4サービスグループの公開・ルーティング設定を確認。 |
| /IWFND/MAINT_SERVICE | OData V2サービス登録・システムエイリアス確認。V4とは区別。 |
| /IWFND/TRACES | Gatewayのトレース。対象ユーザー・短時間に限定し、機密ペイロードに注意。 |
| SICF | HTTPサービスの有効化状態を確認。無断で設定変更しない。 |
| ST22 / STAUTHTRACE | バックエンドダンプ・権限チェック確認。 |
| ADT | Service Definition、Binding、Behavior Definition、実装クラス、CDS/DCLを確認。 |
| ブラウザ開発者ツール | Networkで要求URL、HTTPステータス、$batch内部レスポンス、エラー本文を確認。 |

## 切り分け
1. ブラウザのNetworkで失敗した要求を特定。$batchは内部応答も確認。
2. Gatewayエラーログとバックエンドログを時刻・要求IDで突合。
3. 401/403は認証・権限、404はURL・公開設定、500はバックエンド例外を優先確認。ただしHTTPコードだけで断定しない。
4. ADTでBindingの公開状態とサービスプレビューを確認。
5. Behaviorのvalidation、determination、action、save処理、FAILED/REPORTEDを確認。必要なら外部ブレークポイント。
6. CDS DCLによるデータ絞り込みとサービス開始権限エラーを区別する。
7. キャッシュ削除や再公開は原因を確認してから実施する。

環境によってGateway Tコードが使えない場合はADTや提供される監視アプリを使用する。
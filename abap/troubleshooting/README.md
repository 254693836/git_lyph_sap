# SAP 障害調査ガイド
S/4HANAオンプレミス／Private Editionを主対象とする一般的な手順。環境・権限・リリースによって利用可能なTコードは異なる。Public EditionやBTP ABAP環境ではADTや提供された監視アプリを利用する。
| 分類 | Tコード | 詳細 |
|---|---|---|
| ダンプ・RFC・更新 | ST22, SM21, SM13, SM59, SM58, SM12, SLG1 | [ABAP/BAPI/RFC](01_ABAP_BAPI_RFC.md) |
| RAP・OData | /IWFND/ERROR_LOG, /IWBEP/ERROR_LOG, /IWFND/GW_CLIENT, /IWFND/V4_ADMIN | [RAP](02_RAP_OData.md) |
| 権限 | SU53, STAUTHTRACE, SU01, PFCG, SU24 | [権限](03_Authorization.md) |
| FI拡張 | FIBF, SE37, SE18, SE19 | [Open FI](04_FI_OpenFI.md) |
| 性能 | ST12, SAT, ST05, SQLM, ST03N | [性能](05_Performance.md) |

初動：発生時刻・ユーザー・操作・サービス・エラー名を記録し、正常ケースと比較する。公開リポジトリには実データ、顧客情報、内部コード、認証情報を記載しない。
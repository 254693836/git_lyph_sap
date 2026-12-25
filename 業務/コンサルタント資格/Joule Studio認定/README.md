# Joule Studio 認定試験 学習ガイド（C_JSD）

2026-12-25 作成。試験条件・期限・言語・24時間環境は申込画面で再確認すること。現時点で個別条件の再検証は未完了。

## 公式入口
- [SAP Universal ID](https://account.sap.com/)
- [SAP Learning](https://learning.sap.com/)
- [認定資格一覧](https://learning.sap.com/certifications) — Joule Studio Developer / C_JSD を検索し、無料申請条件、期限、実習環境、受験言語を確認。
- [SAP Help Portal](https://help.sap.com/) — Joule Studio の現行版の手順を検索。
- [YouTube: SAP Joule Studio 中国語教材検索](https://www.youtube.com/results?search_query=SAP+Joule+Studio+%E4%B8%AD%E6%96%87) — 検索リンク。個別動画の品質・現行版対応は未確認。
- [YouTube: SAP Joule Studio hands-on](https://www.youtube.com/results?search_query=SAP+Joule+Studio+hands+on) — 公式SAP動画を優先。

## 事前準備
- [ ] Universal IDを一つ作成し、個人メールを確認・紐付ける。
- [ ] 認定ページで申請条件、無料枠、期限、本人確認、受験方式、中国語対応を確認する。
- [ ] 申請と実習開始が別操作か確認し、時間制限のある環境は準備完了まで開始しない。
- [ ] PC、ブラウザ、通信、マイク等を確認する。

## 環境開始前：10時間（個人向け目安）
| 項目 | 時間 |
|---|---:|
| Joule Studioの構成・AgentとSkillの違い | 2h |
| SAP Learningで現行版の開発手順・動画を学ぶ | 4h |
| Agent設計、ツール、API、入出力、認証 | 2h |
| 中国語で設計理由を説明する練習 | 2h |

## 実習環境：24時間の場合の計画
開始後に実際の期限を確認。08:00開始の例：08–09時 環境確認、09–12時 Agent開発、12–13時 休憩、13–16時 残りの課題、16–18時 テスト・修正、18–19時 休憩、19–20時 説明練習、20–22時 受験（2時間と仮定）、残りは予備。実際の試験方式・開始条件を優先する。

## 自作練習課題（実際の試験問題ではない）
1. 請求書ステータス照会Agentを設計する。入力は会社コード・伝票番号、出力は状態と説明。API呼出、権限、存在しない伝票の処理を考える。
2. AgentとSkillの役割を比較し、決定的処理と柔軟な判断を分離する理由を説明する。
3. API失敗・入力不足・権限不足・曖昧な依頼をテストし、結果を説明する。
4. 更新操作には確認と最小権限を設ける。機密情報をログに残さない。

## 中国語での説明練習
- 请说明为什么选择这个 Agent 架构。
- 如何配置工具、输入输出参数以及 API 调用？
- 如何处理权限不足、接口异常和不完整的输入？
- 如何验证测试结果并改进指令？

## 合格に向けた助言
ABAP/RAP/CAP/BTPの既存知識を活用し、製品固有の操作を優先。公式Learning Journeyの演習を中心に、旧版と現行版の画面差に注意。試験中の外部AI・資料利用は公式ルールに従う。合格基準、試験時間、出題範囲、無料キャンペーン期限、環境申請の直接URLは未再検証のため断定しない。

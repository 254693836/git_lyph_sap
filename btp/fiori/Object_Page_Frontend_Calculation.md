# Fiori Elements V4：明細の合計をフロント側だけで計算

## 要件
Object Page に「再計算」ボタンと結果表示項目を追加する。クリック時のみ全明細の数量を合計する。結果は JSONModel に保持し、DB、Draft テーブル、CDS、BDEF には追加しない。既存の OData サービスが明細を公開していることが前提。

## 構成
- webapp/manifest.json
- webapp/ext/fragment/Calculation.fragment.xml
- webapp/ext/Calculation.js

例の名前空間は demo.travel、明細ナビゲーションは _Items、数量は Quantity。実際の名前に置き換える。

## 1. manifest.json
既存 Object Page ターゲットの options.settings にマージする。既存の sections を上書きしない。

```json
{
  "content": {
    "body": {
      "sections": {
        "Calculation": {
          "title": "明細集計",
          "template": "demo.travel.ext.fragment.Calculation"
        }
      }
    }
  }
}
```

## 2. Calculation.fragment.xml
カスタムセクションにボタンと表示項目を配置する。

```xml
<core:FragmentDefinition xmlns:core="sap.ui.core" xmlns="sap.m">
  <VBox class="sapUiSmallMargin">
    <Button text="再計算"
      press="demo.travel.ext.Calculation.onCalculate"/>
    <Label text="合計数量"/>
    <Text text="{calc>/total}"/>
  </VBox>
</core:FragmentDefinition>
```

## 3. Calculation.js
OData V4 の公開 API を利用する。表示済み行だけではなく、相対ナビゲーションの全ページを取得する。結果はセクションのローカル JSONModel に設定する。

```javascript
sap.ui.define([
  "sap/ui/model/json/JSONModel",
  "sap/m/MessageBox"
], function (JSONModel, MessageBox) {
  "use strict";
  return {
    onCalculate: async function (oEvent) {
      const button = oEvent.getSource();
      const box = button.getParent();
      const ctx = button.getBindingContext();
      if (!ctx) {
        MessageBox.error("ヘッダー情報がありません");
        return;
      }
      let result = box.getModel("calc");
      if (!result) {
        result = new JSONModel({ total: "" });
        box.setModel(result, "calc");
      }
      result.setProperty("/total", "");
      button.setEnabled(false);
      let binding;
      try {
        // 前提：明細編集の PATCH/POST/DELETE が Draft に反映済み。
        binding = ctx.getModel().bindList(
          "_Items", ctx, [], [], { $select: "Quantity" }
        );
        let total = 0;
        const size = 100;
        let offset = 0;
        while (true) {
          const rows = await binding.requestContexts(offset, size);
          for (const row of rows) {
            const raw = row.getProperty("Quantity");
            if (raw == null || raw === "") {
              throw new Error("数量が未入力です");
            }
            const qty = Number(raw);
            if (!Number.isSafeInteger(qty) ||
                !Number.isSafeInteger(total + qty)) {
              throw new Error("整数数量の範囲外です");
            }
            total += qty;
          }
          offset += rows.length;
          if (binding.isLengthFinal() && offset >= binding.getLength()) {
            break;
          }
          if (!rows.length) {
            throw new Error("全明細を取得できませんでした");
          }
        }
        if (button.getBindingContext() === ctx) {
          result.setProperty("/total", total);
        }
      } catch (err) {
        MessageBox.error(err.message || "計算に失敗しました");
      } finally {
        if (binding) { binding.destroy(); }
        button.setEnabled(true);
      }
    }
  };
});
```

## 4. Draft の注意
新しい list binding はサーバー側 Draft の状態を取得する。未送信のローカル変更を自動的に含む保証はない。ボタン実行前に入力確定と既存の更新グループの処理完了を保証すること。アプリが手動 submitBatch を使う場合は対象グループの送信とエラー確認を先に行う。Active ではなく現在の Draft ヘッダーコンテキストから相対パスで読む。Draft の更新送信は Activate とは異なる。計算結果そのものは送信しない。

再計算中は明細変更を避ける。ページ遷移、Draft 取消、ヘッダー変更時には結果をクリアするライフサイクル処理を実アプリで追加する。数量は整数の例。小数や金額には適切な十進演算と単位・通貨別集計が必要。

## 5. テスト
| 操作 | 期待値 |
|---|---|
| 数量 10, 20, 30 | 60 |
| 20 を 25 に変更し Draft 反映後に再計算 | 65 |
| 30 を削除し再計算 | 35 |
| 5 を追加し再計算 | 40 |
| 101 件以上 | 全ページを集計 |
| 明細ゼロ件 | 0 |

変更・追加・削除イベントごとの計算処理は不要。ボタンを押すまで結果は更新されない。

## 6. 確認状況
Fiori Elements OData V4 向けの差分サンプル。実際の UI5 バージョンでカスタムセクションのイベント指定、Draft 更新タイミング、ページ遷移を確認すること。実機テスト未実施。

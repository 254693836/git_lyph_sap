# RAP / Fiori Elements V4：検索ヘルプ選択後のコード・名称表示

Managed Draft の Object Page を想定した既存 BO への追加例。得意先コード CustomerID と名称 CustomerName を例にする。SAP 実機での構文・動作確認は未実施。リリースによって Side Effects の対応範囲が異なる。

## 共通：検索ヘルプ用 CDS

```abap
@EndUserText.label: 'Customer Value Help'
@AccessControl.authorizationCheck: #NOT_REQUIRED
@Search.searchable: true
define view entity ZI_CustomerVH
  as select from zcustomer
{
  @Search.defaultSearchElement: true
  @ObjectModel.text.element: ['CustomerName']
  key customer_id as CustomerID,
  @Semantics.text: true
  @Search.defaultSearchElement: true
  customer_name as CustomerName
}
```

zcustomer は既存の得意先マスタ（コードが一意）とする。実業務では適切な権限チェックを設定する。

## 方法1：同一項目にコードと名称を表示

表示例：100001 (株式会社ABC)

既存のルート CDS に関連を追加する。

```abap
association [0..1] to ZI_CustomerVH as _Customer
  on $projection.CustomerID = _Customer.CustomerID
```

要素リストへの追加例：

```abap
@ObjectModel.text.element: ['CustomerName']
customer_id as CustomerID,
@Semantics.text: true
_Customer.CustomerName as CustomerName,
_Customer
```

Projection CDS の要素リスト：

```abap
@Consumption.valueHelpDefinition: [
  { entity: { name: 'ZI_CustomerVH', element: 'CustomerID' } }
]
@ObjectModel.text.element: ['CustomerName']
@UI.textArrangement: #TEXT_LAST
@UI.identification: [{ position: 10 }]
CustomerID,
@Semantics.text: true
CustomerName
```

CustomerName に identification / fieldGroup を付けなければ独立したフォーム項目としては配置しない。既存の UI 定義との重複に注意。編集時と表示時のレンダリングは UI5 バージョンに依存する。

## 方法2：コードと名称を独立した項目にする

表示例：
- 得意先コード：100001（入力可能）
- 得意先名称：株式会社ABC（読み取り専用）

方法1と同じルート CDS の関連と名称項目を利用する。Projection CDS ではコードのみを表示するため TEXT_ONLY ではなく #TEXT_SEPARATE を利用するか、コード側のテキスト関連付けを除く（継承された注釈も確認する）。

```abap
@Consumption.valueHelpDefinition: [
  { entity: { name: 'ZI_CustomerVH', element: 'CustomerID' } }
]
@UI.textArrangement: #TEXT_SEPARATE
@UI.identification: [{ position: 10, label: '得意先コード' }]
CustomerID,
@UI.identification: [{ position: 20, label: '得意先名称' }]
CustomerName
```

既存の managed behavior definition の該当 entity ブロック内に追加する例：

```abap
field ( readonly ) CustomerName;

side effects {
  field CustomerID affects field CustomerName;
}
```

Projection behavior の該当 entity ブロックに追加：

```abap
use side effects;
```

コード変更後、Fiori Elements は Side Effects に従い名称を再読込する。Side Effects 自体は名称を計算する処理ではない。ドラフト中の変更済みコードに対して関連経由の名称が正しく取得されることを確認する。環境によって取得できない場合は、ドラフトに保持する名称項目と on modify determination を利用する実装も検討する。その場合はドラフトテーブルと永続化設計を整合させる。

独立項目の表示順は identification で指定できるが、必ず同じ行の右側に配置される保証はない。厳密な横並びはフォームレイアウトや拡張を検討する。

## サービス定義への追加例

```abap
expose ZI_CustomerVH as CustomerVH;
```

既存のサービス定義に追加し、OData V4 UI Service Binding を再公開・確認する。

## 確認手順

1. ADT で CDS と Behavior を有効化。既存 BO の draft table の整合性も確認する。
2. OData V4 の $metadata で Common.ValueList、Common.Text、UI.TextArrangement、Common.SideEffects を確認する。
3. Object Page の編集モードで検索ヘルプを開き、得意先を選択する。
4. 保存前に名称が更新されるか確認する。手入力、別コードへの変更、コード消去も試す。
5. 保存後、再表示して名称が正しいか確認する。
6. 名称は原則マスタから取得するため、永続テーブルに重複保存する必要はない。ただしドラフトの派生項目の扱いは対象 BO とリリースで検証する。

参考：SAP Help Portal の ABAP RAP Side Effects、Value Help、Text Arrangement の各トピック。

# RAP Object Page 専用項目

Managed RAP / Draft / OData V4 の例。

## 要件
備考 Remarks を Object Page のみで編集・保存する。List Report の一覧、フィルター、個人設定候補には表示しない。

## DB / CDS / Behavior
既存の永続テーブルと Draft テーブルに `remarks : abap.char(100);` を追加する。Draft テーブルは ADT の生成・調整機能を利用する。Interface CDS に `remarks as Remarks`、Projection CDS に `Remarks` を追加する。BDEF の mapping が必要な場合は `Remarks = remarks;` を追加する。更新可能な項目として公開する。Managed RAP の標準保存なら追加の保存ロジックは通常不要。

## Metadata Extension
Projection に `@Metadata.allowExtensions: true` を設定する。

```abap
@Metadata.layer: #CORE
annotate entity ZC_TRAVEL with
{
  @UI.facet: [{ id: 'General', type: #IDENTIFICATION_REFERENCE,
                label: '基本情報', position: 10 }]
  @UI.lineItem: [{ position: 10 }]
  @UI.selectionField: [{ position: 10 }]
  @UI.identification: [{ position: 10 }]
  TravelId;

  @EndUserText.label: '備考'
  @UI.hiddenFilter: true
  @UI.identification: [{ position: 20 }]
  Remarks;
}
```
既存 facet があれば再利用する。Remarks に lineItem / selectionField を設定しない。継承された注釈も確認する。hiddenFilter はフィルター追加候補の除外用。UI.hidden は Object Page も隠すため使わない。

## 列の個人設定
lineItem を省略しても列追加候補から必ず消えるとは限らない。Fiori elements のバージョンとテーブル設定に依存するため実機確認し、必要ならフロント側の personalization 設定・拡張で対象列を除外する。RAP 側の注釈だけで完全に制御できるとは断定しない。

## サンプルデータと確認
TravelId=1001、Remarks=確認済み。List Report から詳細を開き、備考を変更して Draft 保存・Activate し、永続テーブルを確認する。一覧列設定とフィルター追加画面にも Remarks がないか確認する。

この例は既存 Travel BO への差分例であり、実機でのコンパイル・動作確認は未実施。

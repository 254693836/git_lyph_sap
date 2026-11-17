# RAP Custom Entity：List Report検索・加工・ページング実装例

## 目的
Fiori Elements List Reportから検索条件を受け取り、ABAPクラスでDB検索→加工→並び替え→ページング→返却する。Custom Entityは公開データ構造とクエリ実装クラスを結び付ける。通常のManaged/Unmanaged BOのREADメソッドとは別の仕組み。

## 1. Custom Entity（概念例）
```abap
@EndUserText.label: '伝票検索'
@ObjectModel.query.implementedBy: 'ABAP:ZCL_DOC_QUERY'
define custom entity ZCE_DOC {
  key DocumentNo : abap.char(10);
      CompanyCode : abap.char(4);
      Amount      : abap.dec(15,2);
}
```
実際のList ReportではUIアノテーション、Service Definition/Binding、権限等も必要。

## 2. ABAP Query Provider（学習用サンプル）
以下のZDOC_TABLE、列名は仮の名前。開発環境の実テーブルに置き換える。会社コードのEQフィルタのみ対応し、未対応条件は黙って無視せず追加実装する。

```abap
CLASS zcl_doc_query DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES if_rap_query_provider.
ENDCLASS.

CLASS zcl_doc_query IMPLEMENTATION.
  METHOD if_rap_query_provider~select.
    DATA lt_result TYPE STANDARD TABLE OF zce_doc WITH EMPTY KEY.
    DATA lt_page   TYPE STANDARD TABLE OF zce_doc WITH EMPTY KEY.
    DATA lr_bukrs  TYPE RANGE OF bukrs.

    DATA(lt_filters) = io_request->get_filter( )->get_as_ranges( ).
    LOOP AT lt_filters ASSIGNING FIELD-SYMBOL(<f>).
      IF <f>-name = 'COMPANYCODE'.
        lr_bukrs = CORRESPONDING #( <f>-range ).
      ENDIF.
    ENDLOOP.

    "実プロジェクトでは空のrangeとその他のフィルタ条件を適切に扱う
    SELECT document_no AS DocumentNo,
           company_code AS CompanyCode,
           amount       AS Amount
      FROM zdoc_table
      WHERE company_code IN @lr_bukrs
      INTO CORRESPONDING FIELDS OF TABLE @lt_result.

    "ビジネスロジックの例：不要データを除外
    DELETE lt_result WHERE Amount = 0.

    "本番では io_request->get_sort_elements( ) のソート指定も処理
    "一意なキーを末尾に含めてページ間の順序を安定させる
    SORT lt_result BY DocumentNo CompanyCode.

    IF io_request->is_total_numb_of_rec_requested( ).
      io_response->set_total_number_of_records( lines( lt_result ) ).
    ENDIF.

    IF io_request->is_data_requested( ).
      DATA(lv_top)  = io_request->get_paging( )->get_page_size( ).
      DATA(lv_skip) = io_request->get_paging( )->get_offset( ).
      DATA(lv_from) = lv_skip + 1.
      DATA(lv_to)   = lines( lt_result ).

      "page_size_unlimited の場合は全残件を返す
      IF lv_top <> if_rap_query_paging=>page_size_unlimited.
        lv_to = nmin( val1 = lv_to val2 = lv_skip + lv_top ).
      ENDIF.

      IF lv_from <= lv_to.
        LOOP AT lt_result INTO DATA(ls_result)
             FROM lv_from TO lv_to.
          APPEND ls_result TO lt_page.
        ENDLOOP.
      ENDIF.
      io_response->set_data( lt_page ).
    ENDIF.
  ENDMETHOD.
ENDCLASS.
```

## 3. ページングの考え方
- UIは必要に応じてODataで次ページを要求。Query Providerは毎回呼ばれ得る。
- `get_page_size()` は取得上限、`get_offset()` は先頭からのスキップ件数。
- **加工後**の最終結果を安定してソートし、その後にページを切り出す。
- 総件数はページ件数ではなく加工後の全件数。
- 全件読み込みは大量データで高コスト。DB側に押し込めるフィルタ・ソート・ページングを優先し、加工後ページングとの整合性を確認する。
- 例は学習用。複合条件、OR、ソート指定、認可、例外、巨大件数、型互換性、OData公開は環境に応じて追加・検証する。

## 4. 設計上の区別
- 通常のCDS View Entity: DBソースを持ち、一般的な一覧検索はフレームワークが処理。
- CDS Custom Entity: ODataに公開する構造を定義。データ取得は `IF_RAP_QUERY_PROVIDER~SELECT` に実装。
- Unmanaged BOのBehavior `READ`: Custom Entity Query Providerとは別物。
- List Reportの独自更新Actionとの組み合わせは、BO設計・サービス公開・トランザクション制約を別途検討する。

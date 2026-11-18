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


## 5. Action から Query Provider と同じ処理を呼ぶ（CLASS-METHODS）

### 結論
`IF_RAP_QUERY_PROVIDER~SELECT` は OData の Custom Entity 読み取り時に RAP が呼び出すメソッドで、`io_request` と `io_response` が必要。Action から **その SELECT メソッドを普通のデータ取得関数として直接呼ぶ設計は推奨しない**。代わりに **Query Provider の中身（DB取得・加工）を共通の静的メソッドに分離**し、両方から呼ぶ。以下は第2節の代替構成の学習例（`zdoc_table` 等は仮の名前）。

### 5.1 共通クラス：ZCL_DOC_COMMON

```abap
CLASS zcl_doc_common DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    TYPES tt_doc TYPE STANDARD TABLE OF zce_doc WITH EMPTY KEY.
    CLASS-METHODS get_data
      IMPORTING it_company_codes TYPE RANGE OF bukrs
      RETURNING VALUE(rt_docs) TYPE tt_doc.
ENDCLASS.

CLASS zcl_doc_common IMPLEMENTATION.
  METHOD get_data.
    SELECT document_no AS DocumentNo,
           company_code AS CompanyCode,
           amount       AS Amount
      FROM zdoc_table
      WHERE company_code IN @it_company_codes
      INTO CORRESPONDING FIELDS OF TABLE @rt_docs.

    " 画面・Actionで共有する加工
    DELETE rt_docs WHERE Amount = 0.
  ENDMETHOD.
ENDCLASS.
```

### 5.2 Query Provider の SELECT から呼ぶ

第2節の `IF_RAP_QUERY_PROVIDER~SELECT` 内のDB検索・加工部分を、次の呼び出しに置き換える（`lr_bukrs` は第2節と同様に `io_request` から取得済みとする）。

```abap
DATA(lt_result) = zcl_doc_common=>get_data(
  it_company_codes = lr_bukrs ).

" この後、第2節と同様に：
" ソート → 総件数設定 → ページング → io_response->set_data( lt_page )
```

### 5.3 Managed RAP Action から呼ぶ

以下は Action 実装メソッド内の抜粋。実際には `keys` から必要な条件を組み立て、`result`・`reported`・`failed` をActionの仕様に合わせて設定する。

```abap
METHOD execute_action.
  DATA lr_bukrs TYPE RANGE OF bukrs.
  lr_bukrs = VALUE #(
    ( sign = 'I' option = 'EQ' low = '1000' ) ).

  DATA(lt_docs) = zcl_doc_common=>get_data(
    it_company_codes = lr_bukrs ).

  " lt_docs を使ってActionの後続処理を実行
ENDMETHOD.
```

### 5.4 「Query Provider の SELECT メソッド自体」を呼ぶ場合は？

技術的にはインターフェースメソッドを呼び出すABAP構文はある。

```abap
DATA(lo_query) = NEW zcl_doc_query( ).

" io_request と io_response は IF_RAP_QUERY_REQUEST /
" IF_RAP_QUERY_RESPONSE に対応する実装オブジェクトが必要。
" 通常のAction内には用意されていない。
lo_query->if_rap_query_provider~select(
  io_request  = lo_request
  io_response = lo_response ).
```

**この断片はそのまま動くAction実装ではない。** `lo_request` と `lo_response` を用意する必要があり、RAPのOData要求・ページング・フィルタ・レスポンスを自前で模倣するのは複雑。**Actionから直接呼ぶべきなのは上記の `GET_DATA`。** Custom Entityの `SELECT` をRAPに自動実行させたい場合は、公開済みODataエンティティにGETリクエストを送る。

### 5.5 注意点
- `GET_DATA` の通常SQLは、Managed RAP のトランザクションバッファにある未保存変更を自動的には参照しない。
- Query Provider側ではフィルタ、ソート、ページング、件数要求、権限、例外処理を適切に扱う。上記は共通化の骨格だけを示す。
- `LEFT JOIN` と `CASE` の計算キーを含むCDSを使う場合は、`READ ENTITIES` と直接SQLのSQLトレース（ST05）を比較し、同じ結果でも実行SQLが違う可能性を確認する。


---

## 6. 追加比較：共通メソッドを置く場所による2パターン

> **区切り：パターンAはBehavior Implementation内だけで利用、パターンBはQuery ProviderとActionの両方から利用。**

### パターンA：Behavior Implementation（Behavior Pool）内に共通メソッドを置く

Actionだけで共通処理を利用する場合。次はBehavior Poolのローカルハンドラークラスの概念例。

```abap
CLASS lhc_doc DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    METHODS execute_action FOR MODIFY
      IMPORTING keys FOR ACTION Doc~execute_action.

    METHODS get_data
      IMPORTING it_company_codes TYPE RANGE OF bukrs
      RETURNING VALUE(rt_docs) TYPE zcl_doc_common=>tt_doc.
ENDCLASS.

CLASS lhc_doc IMPLEMENTATION.
  METHOD get_data.
    SELECT document_no AS DocumentNo,
           company_code AS CompanyCode,
           amount       AS Amount
      FROM zdoc_table
      WHERE company_code IN @it_company_codes
      INTO CORRESPONDING FIELDS OF TABLE @rt_docs.
    DELETE rt_docs WHERE Amount = 0.
  ENDMETHOD.

  METHOD execute_action.
    DATA lr_bukrs TYPE RANGE OF bukrs.
    lr_bukrs = VALUE #( ( sign = 'I' option = 'EQ' low = '1000' ) ).

    " 同じローカルハンドラー内なので直接呼び出せる
    DATA(lt_docs) = get_data( it_company_codes = lr_bukrs ).
    " lt_docsを利用してAction処理（必要ならresult等を設定）
  ENDMETHOD.
ENDCLASS.
```

※上記は型を簡潔に示すため、前節の公開型 `zcl_doc_common=>tt_doc` を使用している。パターンAだけを採用する場合は、Behavior Pool内に独自のテーブル型を定義してもよい。Action名・型は実際のBDEFに合わせる。

**制約：** 別の独立クラス `ZCL_DOC_QUERY` から、ローカルハンドラー `LHC_DOC` の `GET_DATA` を直接呼ぶことはできない。

### パターンB：独立した共通クラスを置く（両方から利用）

第5節の構成。共通の `ZCL_DOC_COMMON=>GET_DATA` を呼び出す。

```abap
" ZCL_DOC_QUERY（IF_RAP_QUERY_PROVIDER~SELECT）内
DATA(lt_query_data) = zcl_doc_common=>get_data(
  it_company_codes = lr_bukrs ).

" ------------------------------------------------------------
" 別クラス：Behavior PoolのActionメソッド内
" ------------------------------------------------------------
DATA(lt_action_data) = zcl_doc_common=>get_data(
  it_company_codes = lr_bukrs ).
```

**こちらが、Custom EntityのQuery ProviderとRAP Actionで取得・加工ロジックを共有したい場合の推奨構成。** Query Provider側のページング・ODataレスポンス設定はQuery Providerに残す。

| 比較 | パターンA：Behavior Pool内 | パターンB：独立共通クラス |
|---|---|---|
| Actionから呼ぶ | 可能 | 可能 |
| 独立したQuery Providerから呼ぶ | 通常不可 | 可能 |
| 適する用途 | Action内部だけで再利用 | ActionとCustom Entityで再利用 |


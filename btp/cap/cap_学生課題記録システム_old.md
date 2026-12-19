目的：学生課題記録システムの構築

■実現技術
・capの技術
・backendはjavascpirt
・クライアントはjavascpipt

■DB
・db.sqliteを使う
・table: status(ステータス)
項目：statusID(key1), statusName, delFlag
・table: course(課程)
項目：courseID(key1), courseName, delFlag
・table: category(分類)
項目：courseID(key1), categoryID(key2), categoryName, delFlag
・table: problemLst(問題一覧)
項目：problemID(key), courseID, categoryID,  commTxt, problemPath, answerPath, reviewCnt, status

■仕様
■登録画面
・一行目：ヘッダはtable「course(課程)」から、取得して、名前一覧取得して、一覧よりボータンリストを作ります
例：国語、算数、理科、社会
・二行目：ドロップダウンリスト
一行目のクリックより、categoryから取得して、categoryNameドロップダウンリストに設定する
・三行目：自由入力内容
・四行目：左は写真摂る「問題ボタン」、右は「回答ボタン」
・五行目：登録ボタン→クリックしたら、problemLst(問題一覧)を登録する
・六行目：問題写真キャプチャー
・七行目：回答写真キャプチャー

■一覧画面
ヘッダフィルタ:courseName(科目), categoryName(分類), commTxt(説明), status(ステータス), reviewCnt(復習数)
一覧項目はヘッダフィルタと同じ

■明細画面
courseName(科目)：修正できる（ドロップダウンリスト）
 categoryName(分類)：修正できる（ドロップダウンリスト）
 commTxt(説明)：修正できる
 status(ステータス)：修正できる、ドロップダウンリスト、statusから取得する
 reviewCnt(復習数)：自動+1
 問題キャプチャーを表示する
 更新ボタン：修正内容を更新する
 回答ボタン：クリックしたら、回答キャプチャーを表示します
 次のボタン：クリックしたら、次の明細を表示する






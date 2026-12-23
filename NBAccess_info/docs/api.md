### PrivacySpec
NBAccess 関数のプライバシーフィルタリングオプション。例: `PrivacySpec -> <|"AccessLevel" -> 0.5|>`。AccessLevel >= セルのプライバシーレベルのセルのみアクセス可能。0.5=クラウドLLM安全なデータのみ(既定)、1.0=ローカルLLM環境などすべてのデータ。
### Fallback / PrivacyLevel / Integrations / InputText
claudecode / github / SourceVault 等とオプション名として共有する NBAccess` 文脈の公開シンボル。値は持たない。

## グローバル変数
### $NBPrivacySpec
型: Association, 初期値: `<|"AccessLevel" -> 0.5|>`
NBAccess 関数のデフォルト PrivacySpec。ローカルLLM環境からは `$NBPrivacySpec = <|"AccessLevel" -> 1.0|>` を設定。
### $NBConfidentialSymbols
型: Association(`<|"変数名" -> privacyLevel, ...|>`), 初期値: `<||>`
秘密変数名とプライバシーレベルのテーブル。ClaudeCode パッケージが自動更新する。
### $NBSendDataSchema
型: Boolean, 初期値: True
秘密依存データのスキーマ情報をクラウドLLMに送信するかを制御。True=秘密依存 Output でもデータ型・サイズ・キー等のスキーマ情報を送信、False=秘密依存 Output のスキーマ情報を一切送信しない。非秘密 Output は常にスマート要約付きで送信される。False のとき置物セルの 1 行も列名等を省いた `[暗号化セル PL …]` だけになる。
### $NBVerbose
型: Boolean, 初期値: False
NBAccess の詳細ログ出力を制御。True=内部の詳細ログを Messages に出力、False=重大エラー以外を抑制。
### $NBAutoEvalProhibitedPatterns
型: List(RegularExpression または StringExpression), 初期値: `{}`
NBEvaluatePreviousCell で自動実行をブロックするパターンのリスト。セル内容がいずれかにマッチすると評価をスキップし警告を表示。ClaudeCode がロード時に登録する。外部パッケージは直接代入せず NBRegisterAutoEvalProhibitedPatterns を使うこと。
### $NBSeparationIgnoreList
型: List(String), 初期値: `{"NBAccess", "NotebookExtensions"}`
ClaudeCheckSeparation の分離検査で無視するファイル名・パッケージ名のリスト。
例: `AppendTo[$NBSeparationIgnoreList, "MyPackage"]`
### $NBLLMQueryFunc
型: 関数(コールバック)
非同期 LLM 呼び出し用コールバック関数。ClaudeCode が `ClaudeQueryAsync` を自動登録する(登録は NBRegisterLLMQueryFunc 経由が正規)。
シグネチャ: `$NBLLMQueryFunc[prompt, callback, nb, Model -> spec, Fallback -> bool, Integrations -> {...}]`
callback は応答文字列を受け取る関数、nb は出力先 NotebookObject、Integrations は LM Studio MCP 用(lmstudio モデル時のみ有効、Automatic なら無視)。カーネルをブロックしない。
### $NBLLMLastError
型: String, 初期値: `""`
NBCellTransformWithLLM が最後に受け取った LLM エラー文字列("Error: ..." / [ERROR]: 本文 / Failure の Message)。成功時は "" に戻る。completionFn には $Failed しか渡らないため、呼び出し側(documentation 等)がユーザーへ実エラーを示すのに使う。

## セルユーティリティ
### NBCellCount[nb] → Integer
ノートブックの全セル数を返す。
### NBCurrentCellIndex[nb] → Integer
EvaluationCell[] のセルインデックスを返す。見つからなければ 0。
### NBSelectedCellIndices[nb, opts] → List
選択中セル(セルブラケット選択またはカーソル位置)のインデックスリストを返す。
Options: "CursorFallback" -> True ("CursorFallback" -> False では、選んだセル(セルの括弧の選択か、カーソルのあるセル)だけを返し、何も選ばれていなければ {} を返す。選択を動かさない。2026-12-09)
### NBCellIndicesByTag[nb, tag] → List
指定 CellTags を持つセルのインデックスリストを返す。
### NBCellIndicesByStyle[nb, style] → List
指定 CellStyle のセルのインデックスリストを返す。style に `{style1, style2, ...}` で複数スタイル指定可。
### NBDeleteCellsByTag[nb, tag]
指定 CellTags を持つセルを全削除する。
### NBMoveAfterCell[nb, cellIdx]
セルの後ろにカーソルを移動する。
### NBCellRead[nb, cellIdx] → Cell
NotebookRead で Cell 式を返す。
### NBCellReadInputText[nb, cellIdx] → String
FrontEnd 経由で InputText 形式を取得。失敗時は NBCellExprToText にフォールバック。
### NBCellStyle[nb, cellIdx] → String
セルの CellStyle を返す。
### NBCellLabel[nb, cellIdx] → String
セルの CellLabel(例: "In[3]:=")を返す。ラベルなしなら ""。
### NBCellSetOptions[nb, cellIdx, opts]
セルに SetOptions を適用する。
### NBCellSetStyle[nb, cellIdx, style]
セルのスタイルを変更する。Cell 式の第2引数を書き換える。TaggingRules 等の属性は保持。
例: `NBCellSetStyle[nb, 3, "Input"]`
### NBCellWriteCode[nb, cellIdx, code]
既存セルにコードを BoxData + Input スタイルで書き込む。FEParser で構文カラーリング付き BoxData に変換し、Cell 式全体を置換する。暗号化したセルの置物(TaggingRules `{"SourceVault", "NBEnc"}` を持つセル)は書き換えず `Failure["EncryptedCell", …]` を返す(2026-12-06)。
例: `NBCellWriteCode[nb, 3, "Plot[Sin[x], {x, 0, 2Pi}]"]`
### NBCellWriteText[nb, cellIdx, newText]
セルのテキスト内容を newText に置換する。スタイル・TaggingRules・オプション等の属性は保持。暗号化セルの置物は書き換えず `Failure["EncryptedCell", …]` を返す(2026-12-06)。
例: `NBCellWriteText[nb, 3, "新しいテキスト"]`
### NBSelectCell[nb, cellIdx, opts]
セルブラケットを選択状態にする。ペースト操作後のセル選択復元に使用。
Options: AutoScroll -> False (True でセルの所まで窓を動かす。既定は動かさない)
例: `NBSelectCell[nb, 3, AutoScroll -> True]`
### NBResolveCell[nb, cellIdx] → CellObject
CellObject を返す。インデックスが無効なら $Failed。
### NBCellGetTaggingRule[nb, cellIdx, path] → 値
TaggingRules のネスト値を返す。
例: `NBCellGetTaggingRule[nb, 3, {"claudecode", "confidential"}]`
### NBCellSetTaggingRule[nb, cellIdx, path, value]
セルの TaggingRules にネスト値を設定する。NBCellGetTaggingRule の対のセッター。value に Inherited を渡すとキーを削除する。
例: `NBCellSetTaggingRule[nb, 3, {"documentation", "idea"}, "元のアイデア"]`
### NBCellRasterize[nb, cellIdx, file, opts]
セルを Rasterize して file に保存する。
### NBCellHasImage[cellExpr] → Boolean
Cell 式が画像(RasterBox/GraphicsBox)を含むか判定。cellExpr は NBCellRead の戻り値を想定。
### NBInvalidateCellsCache[] / NBInvalidateCellsCache[nb]
内部セルキャッシュ($iCellsCache/$iCellStyleCache)をクリアする。nb 省略時は全ノートブック分をクリア。
### NBUserNotebooks[] → List
WindowFrame が通常のユーザーノートブックのみを返す(パレット・ダイアログ等を除外)。
### NBRefreshCellsCache[] → List
ユーザーノートブックのセルキャッシュをスマートに再検証し、変更があった NotebookObject のリストを返す。
### NBParentNotebookOfCurrentCell[] → NotebookObject
EvaluationCell の親ノートブックを返す。
### NBEvaluatePreviousCell[nb]
直前のセルを選択して評価する。

## LLM 連携
### NBCellGetText[nb, cellIdx] → String
セルからテキストを堅牢に取得。セル内容が単純な文字列ならそのまま返す(2026-10-07; InputText は ≥ ≤ ≠ × や引用符を ASCII に変えるため)。TextData のセルも文字列部分は実文字のまま返し、インライン数式だけ InputText にする(2026-11-05)。それ以外は FrontEnd InputText → NBCellToText → NBCellExprToText の順でフォールバック。取得不可なら ""。
### NBCellTransformWithLLM[nb, cellIdx, promptFn, completionFn, opts]
非同期でセルを LLM 変換する。promptFn はセルテキストを受け取りプロンプト文字列を返す関数。completionFn は結果 Association を受け取るコールバック(エラー時は $Failed、詳細は $NBLLMLastError に記録される)。カーネルをブロックしない。セルのプライバシーレベルに応じ適切な LLM を自動選択。暗号化セルの置物は変換しない: LLM を呼ばず completionFn[$Failed] とし $NBLLMLastError に理由を書く(2026-12-06)。
→ Null(非同期)
Options: Fallback -> False, InputText -> Automatic (セルテキストの代わりに使う入力テキスト), Integrations -> Automatic (LM Studio MCP サーバーリスト、lmstudio モデル時のみ), "ResponseFormat" -> Automatic (応答型契約 "PlainText" 等。ClaudeQueryAsync へ透過)
completionFn が受け取る Association: `<|"Response" -> text, "OriginalText" -> orig, "PrivacyLevel" -> pl|>`
例: `NBCellTransformWithLLM[nb, 3, promptFn, Print, Fallback -> True]`

## プライバシー
### NBCellPrivacyLevel[nb, cellIdx] → Real
セルのプライバシーレベル(0.0〜1.0)を返す。0.0=非秘密、1.0=秘密(Confidentialマーク or 秘密変数参照)。
### NBCellExprPrivacyLevel[cellExpr] → Real
Cell 式(Import[path, "Notebook"] 経由など CellObject を持たない形)からプライバシーレベル(0.0〜1.0)を返す。1.0=confidential マーク、0.75=dependent マーク、それ以外は 0.0。判定規則は NBCellPrivacyLevel と共通だが FrontEnd を必要としない。フォルダ一括処理など FE を巻き込まずにセル単位の機密判定が必要な場合に使う。
### NBCellObjectPrivacyLevel[cell] → Real
CellObject のプライバシーレベル(0.0〜1.0)を返す。評価中セル(EvaluationCell[])など cellIdx を持たないセルの判定に使う。判定規則は NBCellPrivacyLevel と完全に共通。マッチしないセルは 0.0 を返す。
### NBIsAccessible[nb, cellIdx, PrivacySpec -> ps] → Boolean
セルが指定 PrivacySpec でアクセス可能かを返す。
Options: PrivacySpec -> Automatic
### NBFilterCellIndices[nb, indices, PrivacySpec -> ps] → List
セルインデックスリストを PrivacySpec でフィルタリングして返す。
Options: PrivacySpec -> Automatic
### NBGetPrivacySpec[] → Association
現在の $NBPrivacySpec を返す。
### NBConfidentialHandlingAllowedQ[mode, permissionMode] → Boolean
ConfidentialHandling mode(EncryptedBundle/ReferenceOnly/Redacted/PlaintextDebug)が permissionMode で許容されるか返す。EncryptedBundle/ReferenceOnly/Redacted は True。PlaintextDebug は $ClaudeAllowPlaintextExternalJobDebug === True かつ permissionMode が "DangerFullAccess" のときのみ True。未知の mode は False。
### $ClaudeAllowPlaintextExternalJobDebug
型: Boolean, 初期値: 未設定(False 扱い)
利用者が設定する。ConfidentialHandling "PlaintextDebug" を許可するゲート。

## テキスト抽出
### NBCellExprToText[cellExpr] → String
NotebookRead の結果(Cell式)からテキストを抽出する。
### NBCellToText[nb, cellIdx] → String
セルのテキスト内容を返す。
### NBGetCells[nb, PrivacySpec -> ps] → List
ノートブック内の全セルインデックスを PrivacySpec でフィルタリングして返す。
Options: PrivacySpec -> Automatic
### NBGetContext[nb, afterIdx, PrivacySpec -> ps] → String
afterIdx 番目以降のセルから LLM プロンプト用コンテキスト文字列を構築する。PrivacySpec でフィルタリング。既定 AccessLevel 0.5。
Options: PrivacySpec -> Automatic

## 書き込み
### NBWriteText[nb, text, style]
ノートブックにテキストセルを書き込む。style の既定は "Text"。
### NBWriteCode[nb, code]
構文カラーリング付き Input セルを書き込む。
### NBWriteSmartCode[nb, code]
CellPrint[] パターンを自動検出してスマートにセルを書き込む。
### NBWriteInputCellAndMaybeEvaluate[nb, boxes, autoEvaluate]
現在のカーソル位置の後ろに Input セルを挿入しカーソルをセル先頭に移動する。autoEvaluate が True なら SelectionEvaluate も行う。
### NBInsertTextCells[nbFile, name, prompt]
.nb ファイルを非表示で開き、末尾に Subsection セル(name)と Text セル(prompt)を挿入して保存・閉じる。
### NBWriteCell[nb, cellExpr] / NBWriteCell[nb, cellExpr, pos]
ノートブックに Cell 式を書き込む。pos は After(既定)/Before/All。遅延出力が有効な間は After 書き込みをバッファに溜める。書き込み関所フラグ([[NBSetWriteConfidential]])が立っている場合、生成セルに機密 TaggingRules・視覚マークを生成時点で埋め込む。
### NBWritePrintNotice[nb, text, color]
ノートブックに通知用 Print セルを書き込む。nb が None なら CellPrint を使用。
### NBCellPrint[cellExpr]
評価中セルの直後に出力セルを挿入する(CellPrint ラッパー)。常に EvaluationCell の直後に配置される。ClaudeBackupDataset 等のタグ付き出力セルに使用する。
### NBWriteDynamicCell[nb, dynBoxExpr, tag]
ノートブックに Dynamic セルを書き込む。tag が "" でなければ CellTags を設定する。
### NBWriteExternalLanguageCell[nb, code, lang, autoEvaluate]
ExternalLanguage セルを書き込む。autoEvaluate が True なら直前セルを評価する。
### NBInsertAndEvaluateInput[nb, boxes]
Input セルを挿入して即座に評価する。
### NBInsertInputAfter[nb, boxes]
Input セルを After に書き込み Before CellContents に移動する。
### NBInsertInputTemplate[nb, boxes]
Input セルテンプレートを挿入する。
### NBWriteAnchorAfterEvalCell[nb, tag]
EvaluationCell 直後に不可視アンカーセルを書き込む。EvaluationCell が取得できない場合はノートブック末尾に書き込む。

## 遅延出力
非同期並列処理やブロック回避時に NBWriteCell の After 書き込みをバッファリングし一括 flush する仕組み。
### NBBeginDeferredOutput[]
出力遅延モードを有効にする。以降 NBWriteCell[nb, cell](After)はバッファに溜まる。NBEndDeferredOutput と対。
### NBEndDeferredOutput[]
出力遅延モードを無効に戻す。バッファは保持されるので NBFlushDeferredOutput で出力する。
### NBFlushDeferredOutput[nb] → Integer
溜めた Cell を notebook に一括書き込みバッファをクリアする。戻り値は出力 Cell 数。メインカーネル評価で呼ぶこと。NBFlushDeferredOutput[](nb 省略)は CellPrint で出力する。
### NBDeferredOutputActiveQ[] → Boolean
出力遅延モードが有効か返す。
### NBDeferredOutputCount[] → Integer
バッファに溜まっている Cell 数を返す。
### NBDiscardDeferredOutput[]
バッファをフラッシュせず破棄する。

## ファイル型ノートブック操作
閉じた .nb ファイルを対象とした読み書き。上位層から .nb を直接 NotebookOpen/NotebookGet せず必ずこの API を経由すること。
### NBFileOpen[path] → NotebookObject
.nb ファイルを非表示(Visible->False)で開き NotebookObject を返す。失敗時は $Failed。必ず NBFileClose で閉じる。
例: `nb2 = NBFileOpen["C:\\path\\to\\file.nb"]`
### NBFileClose[nb]
NBFileOpen で開いたノートブックを閉じる。
### NBFileSave[nb, path]
開いているノートブックを指定パスに保存する。path が None なら上書き保存。
### NBFileReadCells[nb, PrivacySpec -> ps] → List
全セルを PrivacySpec でフィルタリングし `{<|cellIdx, style, text, privacyLevel|>, ...}` を返す。privacyLevel > PrivacySpec の秘匿セルはテキストを "[CONFIDENTIAL]" に置換。
Options: PrivacySpec -> Automatic
例: `cells = NBFileReadCells[nb2, PrivacySpec -> <|"AccessLevel"->0.5|>]`
### NBFileReadAllCells[nb] → List
全セルをアクセスレベル別に分類して返す。秘匿セルも含む全セルを返し PrivacyLevel フィールドで識別できる。ローカルモデル処理時に使用。
### NBFileWriteCell[nb, cellIdx, newText]
指定セルのテキストを newText で置換する。スタイル・TaggingRules・秘匿マーク等の属性は保持。暗号化セルの置物は書き換えず `Failure["EncryptedCell", …]` を返す(2026-12-06)。
例: `NBFileWriteCell[nb2, 3, "This is a pen."]`
### NBFileWriteAllCells[nb, replacements]
`{cellIdx -> newText, ...}` の Association または List に従って複数セルを一括置換する。置物のセルは NBFileWriteCell が断るので書き換わらずに残る(2026-12-06)。
例: `NBFileWriteAllCells[nb2, <|2->"text", 3->"[CONFIDENTIAL]"|>]`

## SourceVault ヘッダー・Todo
閉じた .nb ファイルのヘッダーと Todo を読み書きするファイルベース API。このファミリーは PrivacySpec ではなく文字列オプション "AccessSpec" を使う(セル/ノートブックオブジェクト系 API の PrivacySpec とは別系統)。
### NBReadHeader[path, opts] → Association
notebook の SourceVault ヘッダーを抽出する。TaggingRules・HeaderCell・BoxData の順に探索。
Options: "AccessSpec" -> Automatic (既定で AccessLevel 0.5 相当のフィルタリング)
戻り値: `<|"Status" -> "OK"|"Failed", "Keywords", "Deadline", "NextReview", "Owner", "PathHint", "RawHeader", "Source" -> "TaggingRules"|"HeaderCell"|"BoxData"|"None"|>`
### NBReadTodos[path, opts] → Association
notebook の Todo cell を全抽出する。CellGroupData ネストも再帰展開。
Options: "AccessSpec" -> Automatic (既定で AccessLevel 0.5 相当のフィルタリング)
戻り値: `<|"Status" -> _, "Todos" -> {<|"Index", "Text", "Status" -> "Open"|"Done"|"Pass", "CellPath", "StatusSource", "ExpressionUUID"|>, ...}|>`
### NBFindCellByPredicate[path, predicate, opts] → Association
predicate が True を返すセルを全検索する。predicate は Cell 式を受け取り True/False を返す関数。CellGroupData ネストも再帰展開。
Options: "AccessSpec" -> Automatic, "MaxResults" -> All (または整数)
戻り値: `<|"Status" -> _, "Matches" -> {<|"CellIndex", "CellPath", "Cell" -> HoldComplete[Cell[...]], "Style", "ExpressionUUID"|>, ...}|>`
### NBSetCellOptionsByPredicate[path, predicate, optionRules, opts] → Association
predicate が True を返すセルの options を optionRules で上書きする。
Options: "AccessSpec" -> Automatic (既定で AccessLevel 0.7 相当), "DryRun" -> True, "MaxResults" -> All
戻り値: `<|"Status" -> "OK"|"Failed"|"DryRunOK", "Modified" -> {<|"CellPath", "Before", "After"|>, ...}, "DryRun" -> _, "AccessLevel" -> _|>`
例: `NBSetCellOptionsByPredicate[path, pred, {FontColor -> RGBColor[0, 0.5, 0]}, "DryRun" -> False]`
### NBSetCellTaggingRuleByPredicate[path, predicate, taggingKeyPath, value, opts] → Association
predicate が True を返すセルの TaggingRules 内部の key パスを value で設定する。
例: `NBSetCellTaggingRuleByPredicate[path, pred, {"SourceVault", "TodoStatus"}, "Done"]`
Options: "AccessSpec" -> Automatic, "DryRun" -> True, "MaxResults" -> All
戻り値は NBSetCellOptionsByPredicate と同形。
### NBWriteHeader[path, key, value, opts] → Association
notebook の SourceVault ヘッダー(Notebook 全体の TaggingRules)の 1 フィールドを更新する。key: "Status"/"Keywords"/"Deadline"/"NextReview"/"Owner"/"PathHint" など。
Options: "AccessSpec" -> Automatic (既定で AccessLevel 0.7 相当), "DryRun" -> True
戻り値: `<|"Status" -> "OK"|"Failed"|"DryRunOK", "Before", "After", "DryRun", "Path"|>`
### NBWriteTodoStatus[path, todoKey, newStatus, opts] → Association
todoKey で特定される Todo cell の Status を newStatus に変更する。todoKey: `<|"Index" -> n, "Text" -> ".."|>`(両方一致するセルのみ編集)。newStatus: "Open"/"Done"/"Pass"。FontVariations/FontColor/TaggingRules を更新する。
Options: "AccessSpec" -> Automatic (既定で AccessLevel 0.7 相当), "DryRun" -> True
戻り値: `<|"Status" -> "OK"|"Failed"|"DryRunOK", "MatchedTodo", "OldStatus", "NewStatus", "CellPath"|>`
### NBFileAppendCells[path, cells, opts] → Association
FrontEnd で開いていない notebook ファイルの末尾に、Cell のリスト cells を足す。FrontEnd を使わずにファイルを読み、既存のセルと Notebook のオプション (TaggingRules・StyleDefinitions など) をそのまま残して書き直す。
FrontEnd で開いている notebook は書き換えない (`"Reason" -> "NotebookIsOpen"`)。開いているものは `NBWriteCell` などのセル API で書く。cells が Cell のリストでなければ `"Reason" -> "CellsExpected"`。
Options: "AccessSpec" -> Automatic (書き込みには `<|"AccessLevel" -> 0.7|>` 以上を渡す。渡さないと `"AccessLevelTooLow"`), "DryRun" -> True (プレビューのみ。実際に書くには False)
戻り値: `<|"Status" -> "OK"|"Failed"|"DryRunOK", "Added" -> n, "Removed" -> 0, "DryRun" -> _, "Path" -> _|>`
例: `NBFileAppendCells[path, {Cell["メモ", "Text"]}, "AccessSpec" -> <|"AccessLevel" -> 0.7|>, "DryRun" -> False]`
### NBFileReplaceTaggedCells[path, tag, cells, opts] → Association
FrontEnd で開いていない notebook ファイルから、CellTags に tag を持つセルを取り除き、末尾に cells を足す。tag は文字列か文字列のリスト。セルグループの中のセルも取り除き、空になったグループは消す。タグの無いセルと Notebook のオプションはそのまま残る。
生成した部分を書き直す用途に使う (2 回呼んでも部分は 1 つ)。cells が `{}` なら取り除くだけ。取り除くものも足すものも無ければファイルを書かない (`"Note" -> "NoChange"`)。
Options: "AccessSpec" -> Automatic, "DryRun" -> True。戻り値は NBFileAppendCells と同じ (`"Removed"` は取り除いたセルの数)。
例: `NBFileReplaceTaggedCells[path, "MyPart", newCells, "AccessSpec" -> <|"AccessLevel" -> 0.7|>, "DryRun" -> False]`
### NBFileSetStatusFields[path, fields, opts] → Association
FrontEnd で開いていない notebook ファイルのステータスヘッダー(最初の "NotebookStatus" セル)のキーを設定する。fields は `<|key -> value|>`。値は DateObject(年月日のみ書かれる)/Quantity[num, "unit"]/文字列/文字列リスト/数値/True/False。ヘッダーは評価せずに読み、既存ルールは書かれたまま保持する。指定キーはそのルールを置換(重複キーは最初の位置の 1 つに集約)、新規キーは所有者の順序(Keywords, Deadline, Eventdate, NextReview, Status, Title)に挿入する。セルは編集可能な入力テキストとして書き戻す。
Options: "AccessSpec" -> Automatic (AccessLevel >= 0.7 必須), "DryRun" -> True, "RemoveKeys" -> {} (`"key"` はそのキーの全ルール、`"key" -> value` はその値で書かれたルールのみ削除。この場合 fields は `<||>` 可)
戻り値: `<|"Status" -> "OK"|"DryRunOK"|"Failed", "Set" -> keys, "Removed" -> n, "Path", "DryRun"|>`(DryRunOK では "Header" -> 書き込み予定テキストも返す。変更が無ければ "Note" -> "NoChange")
失敗 "Reason": "RemoveKeysExpected"/"FieldsExpected"/"AccessLevelTooLow" 等/"NotebookIsOpen"/"NoStatusCell"/"StatusNotAssociation"/"HeaderNotParsed"。
例: `NBFileSetStatusFields[path, <|"Deadline" -> DateObject[{2026, 12, 1}]|>, "AccessSpec" -> <|"AccessLevel" -> 0.7|>, "DryRun" -> False]`

## ObjectSpec / パス正規化
### NBFileSpec[path, opts] → Association
ファイルのメタ情報と PrivacyLevel を Association で返す。PrivacyLevel: `<0.5`=クラウドLLM可、`>=0.5`=ローカルのみ、`{0.5,1.0}`=混在(.nb)。
Options: PrivacySpec -> Automatic, "IncludeProjections" -> False
### NBFileSpecCacheClear[]
NBFileSpec の base/projection キャッシュをクリアする(Phase 4.3)。
### NBFileLoadSlim[path] → Association
.nb ファイルを Notebook 式として読み込む際、parse 前に重いグラフィックス payload を剥離する。
→ `<|"Status", "NotebookExpr", "Path", "Slimmed", "Assets", "OriginalChars", "SlimChars"|>`
"Assets" は `<|"AssetId", "Kind", "Chars"|>` のリスト。剥離された payload は式内で `"<<SVAsset:id>>"` という inert な文字列に置き換わるため、セル構造・スタイル・TaggingRules・テキストはそのまま保持される。$NBSlimNotebookThresholdMB 以下のファイルは剥離せずそのまま読む(Slimmed -> False)。剥離後の式が parse できない場合は原文の parse に fallback する。
### $NBSlimNotebookThresholdMB
型: Number, 初期値: 5
NBFileLoadSlim が notebook を parse する前にグラフィック payload を剥離するかを決めるファイルサイズ閾値(MB)。0 にすると全 notebook を剥離、Infinity にすると剥離を無効化する。
### NBNormalizePath[path] → Association
絶対パスを複数PC間で安定なシンボリックパス情報の Association に正規化する。
→ `<|"Kind", "RootId", "Parts", "SymbolicPath", "PhysicalPath", "ResolutionStatus", "MatchedBy"|>`
ResolutionStatus: "ResolvedOnThisPC" | "AliasOnly" | "Unrooted"。MatchedBy: "LocalRoot" | "Alias" | "None"。SourceVault ロード済みなら iSVSymbolicPath のクロスPC正規化を利用。戻り値は同一性のための情報でアクセス権限を与えるものではない(rule 104)。
### NBValueSpec[expr, privacyLevel] → Association
値の型情報と PrivacyLevel を返す。
例: `NBValueSpec[dataset, 1.0]`
### NBPrivacyLevelToRoutes[privacyLevel] → List
必要なモデルルートリストを返す。PL < 0.5 -> {"cloud"}, PL >= 0.5 -> {"local"}(0.5 は local), {0.4,1.0} -> {"cloud","local"}。
例: `NBPrivacyLevelToRoutes[{0.4, 1.0}]`
### NBFileReadCellsInRange[nb, lo, hi] → List
PrivacyLevel が lo〜hi のセルのみ返す。オプションなし。
例: `NBFileReadCellsInRange[nb2, 0.5, 0.5]`(PrivacyLevel 0.5 のセルのみ)、`NBFileReadCellsInRange[nb2, 0.9, 1.0]`(秘匿セルのみ)
### NBSplitNotebookCells[path, threshold] → {publicCells, privateCells}
.nb ファイルのセルを PrivacyLevel <= threshold(public)と > threshold(private)に2分割する。
例: `{pub, priv} = NBSplitNotebookCells["file.nb", 0.5]`
### NBMergeNotebookCells[sourcePath, outputPath, results1, results2]
2つの `<|cellIdx->newText|>` を元セル順にマージして outputPath に保存する。
例: `NBMergeNotebookCells[src, dst, pubResults, privResults]`

## セルマーク
### $NBConfidentialCellOpts
型: List
NBMarkCellConfidential が適用する機密セルの装飾オプション列。赤背景(RGBColor[1,.90,.90])+警告 dingbat(CellFrame は付けない)。
### $NBDependentCellOpts
型: List
NBMarkCellDependent が適用する依存機密セルの装飾オプション列。橙背景(RGBColor[1,.95,.85])+警告 dingbat(赤より小さいフォントサイズ、CellFrame は付けない)。
### $NBDeclassifiedDirectCellOpts
型: List
直接機密だったセルが機密解除された Output に適用する装飾オプション列。ごく薄い赤背景(RGBColor[1,.97,.97])+チェック付きボックス dingbat。
### $NBDeclassifiedDependentCellOpts
型: List
依存機密だったセルが機密解除された Output に適用する装飾オプション列。ごく薄い橙背景(RGBColor[1,.98,.95])+チェック付きボックス dingbat。
### NBGetConfidentialTag[nb, cellIdx] → True|False|Missing[]
TaggingRules から機密タグを返す。
### NBSetConfidentialTag[nb, cellIdx, val]
セルの機密タグを val(True/False)に設定する。
### NBMarkCellConfidential[nb, cellIdx, opts]
セルを機密(PrivacyLevel 1.0)に設定し赤背景マークを付ける。`NBMarkCellConfidential[nb, cellIdx, level]` で PrivacyLevel を任意数値(0.0-1.0)に設定。level > 0.5 で赤背景マーク、<= 0.5 でマーク除去。$NBApprovalHeads に登録され実行時に承認ゲートを発火。
Options: PrivacySpec -> Automatic, "PLOrigin" -> Automatic ("Declared"|"Derived"|"Evaluation" で PL の出どころを TaggingRules に書く。Automatic は出どころに触れない)
"Declared" で level >= 0.95 のとき、構造を担うセル(先頭のメタデータ・見出し・todo・ヘッダ)は `Failure["StructuralCell"]` で断る。
### NBSetWriteConfidential[nb, level] / NBSetWriteConfidential[nb, False]
「このノートブックへ今書き込まれるセルは機密」という書き込み関所フラグを立てる。level は 0.0-1.0(True は 1.0 相当)。フラグが立っている間、NBWriteCell 系のセル生成は TaggingRules と視覚マーク($NBConfidentialCellOpts 相当)を生成時点で埋め込む(事後スイープと違い「マークし忘れたセル」が原理的に出ない)。NBSetWriteConfidential[nb, False] で解除。
### NBWriteConfidentialLevel[nb] → Real
書き込み関所フラグの現在値(0.0-1.0)を返す。フラグが立っていなければ 0.0。
### NBClearWriteConfidential[]
全ノートブックの書き込み関所フラグを解除する(安全弁)。
### NBSetSnapshotPrivacyLevel[snapshotId, level, opts]
SourceVault snapshot の PrivacyLevel を設定する。人間が明示的に上書きしたい場合に使用。SourceVault がロード済み必須。$NBApprovalHeads に登録され承認ゲートを発火。
Options: PrivacySpec -> Automatic
### NBInsertArtifactCell[nb, uri, opts] / NBInsertArtifactCell[uri, opts]
SourceVault artifact URI(`sv://artifact/<id>` または `sv://hash/sha256/<hex>`)の内容を解決しメディア種別に応じたセルとして挿入する。Image→画像セル、Video/Binary→ファイルリンク、Text→本文。artifact の PrivacyLevel が TaggingRules に焼き込まれ、level > 0.5 なら機密マーク($NBConfidentialCellOpts と同一データ)付き。`NBInsertArtifactCell[uri]` は EvaluationNotebook[] へ。内容解決は SourceVault`SourceVaultResolveArtifactContent に委譲。SourceVault 未ロードなら Error。
→ `<|"Status", "URI", "MediaKind", "PrivacyLevel", "Marked"|>`
Options: "VideoCell" -> False (True で Video[file]セル、既定はファイルリンク), "MaxImageSize" -> 480 (表示幅 px、None で原寸), "Materialize" -> Automatic
### NBMarkCellDependent[nb, cellIdx]
セルに依存機密マーク($NBDependentCellOpts: 橙背景+警告dingbat)を付け、TaggingRules の confidential/dependent を True にする。機密変数に依存する計算結果など間接的に機密なセルに使用。
`NBMarkCellDependent[nb, cellIdx, level]` は依存の元の機密変数の PL を `{"claudecode", "dependentLevel"}` に残す(スキャンの暗号化が段を決めるのに使う。セルの PL は 0.75 のまま)。
暗号化したセル(置物)の印は変えない: NBMarkCellDependent・NBMarkCellConfidential・NBUnmarkCell・NBSetConfidentialTag は Failure["EncryptedCell", ...] を返す(2026-12-20)。
### NBUnmarkCell[nb, cellIdx]
セルの機密マーク(視覚・タグ・数値の privacyLevel)をすべて解除する。暗号化したセルの置物は断る。
### NBInstallCellEpilog[nb, key, expr]
ノートブックの CellEpilog に式を設定する。key は識別用文字列。既にインストール済みなら何もしない。
### NBCellEpilogInstalledQ[nb, key] → Boolean
CellEpilog が key で既にインストールされているか返す。
### NBInstallConfidentialEpilog[nb, epilogExpr, checkSymbol]
機密変数追跡用 CellEpilog をインストールする。checkSymbol は FreeQ チェック用のマーカーシンボル。既にインストール済みなら何もしない。
### NBConfidentialEpilogInstalledQ[nb, checkSymbol] → Boolean
機密追跡 CellEpilog がインストール済みか返す。
### NBConfidentialLineNumbers[nb, accessSpec] → List
ノートブック内の機密・機密依存 Input/Code/Output セルの評価行番号(n; In[n] と Out[n] は同一 n)のリストを返す。LLM が Out[n]/In[n]/InString[n]/% で機密セルを参照したときの漏洩検出に使う。
### NBCollectDeclassifiedVarNames[nb] → List
TaggingRules に `{"claudecode", "declassified"}` タグを持つセルで代入された変数名を収集する。

## PL の出どころ・構造の役割・暗号化セル(置物)
セル単位の暗号化(文書 16)に関する API(2026-12-04〜)。暗号化したセルは TaggingRules `{"SourceVault", "NBEnc"}` に暗号文を持つ「置物」セルに置き換わる。読み取り API と、置物を開いているノートブックへ書く API(NBCellWriteEncrypted / NBCellReplaceEncrypted / NBCellInsertEncrypted / NBCellDeleteEncrypted / NBCellSealDeclared / NBCellUnsealEncrypted)がある。書く API は暗号化自体はせず、SourceVault_nbenc.wl が作った置物を書くだけ。戻り値はいずれも成功時 Association、失敗時 Failure。
### NBCellExprPLOrigin[cellExpr] → String
Cell 式の PL の出どころ(TaggingRules `{"claudecode", "plOrigin"}`)を返す。"Declared"(所有者がこのセルに宣言)/"Derived"(段 1 のデータに触れた評価の出力)/"Evaluation"(評価が触れた入力セル)/無ければ "Unknown"。セル単位の暗号化の対象は Declared と Derived の PL 0.95 以上だけ。
### NBCellPLOrigin[nb, cellIdx] → String
開いているノートブックのセルの PL の出どころを返す(NBCellExprPLOrigin と同じ値)。
### NBCellObjectPLOrigin[cell] → String
CellObject の PL の出どころを返す(NBCellExprPLOrigin と同じ値)。
### NBStructuralHeadingStyles[] → List
見出しとして扱うセルのスタイルの一覧を返す(Title・Section など)。
### NBCellExprStructuralRole[cellExpr] → String|None
Cell 式がノートブックの構造を担うかを返す: "Metadata"(NotebookStatus・InitializationCell)/"Heading"/"Todo"/"Header"/None。構造を担うセルは要約・todo・今日の予定の取り込みが読むので、暗号化の対象にしない。
### NBCellStructuralRole[nb, cellIdx] → String|None
開いているノートブックのセルの構造の役割を返す。NBCellExprStructuralRole に加えて、ノートブックの最初の Input セルを、中身がメタデータの形(NBMetadataLikeCellQ)のときだけ "Metadata" とする(2026-12-13。前は中身を問わなかった)。
### NBMetadataLikeCellQ[cell] → Boolean
セル(`Cell[…]` か `HoldComplete[Cell[…]]`)の中身がメタデータの形かを返す。評価せずに読み、連想(`<|…|>` か `Association[…]`)・それを Defer/HoldForm/Identity で包んだ形・最初の要素がそれのリストなら True。箱の中のコードは走らせず、読むときにできる記号も残さない。
### NBCellExprEncryptedQ[cellExpr] → Boolean
Cell 式が暗号化したセルの置物(TaggingRules `{"SourceVault", "NBEnc"}` に暗号文を持つ)かを返す。
### NBCellExprPendingQ[cellExpr] → Boolean
Cell 式が保留の置物(文書 16 の D9。`{"SourceVault", "NBEnc"}` が `"State" -> "Pending"` で暗号文を持たない)かを返す。保留の置物は暗号化できなかった評価の出力の代わりに置かれ、中身は作ったカーネルのメモリにだけある。NBCellExprEncryptedQ とは重ならない。
### NBCellExprEncryptedInfo[cellExpr] → Association|None
置物セルの平文の情報(CellUUID・PrivacyLevel・PLOrigin・OriginalStyle・Schema など。暗号文は含めない)を返す。置物でなければ None。保留の置物では `"State" -> "Pending"` と `"PendingReason"` が入る。この情報は MAC の外にある。確かめは SourceVault`SourceVaultNBEncVerifyCell。
### NBEncryptedCellLine[cellExpr | cellObject | info] → String|None
置物セルを LLM に見せる 1 行にする(例: `[暗号化セル PL 0.98・Dataset 87 行 × 5 列・列: 学籍番号, 氏名, 得点]`)。保留の置物は `[未保存の機密セル PL 0.98・…]` の形。平文のスキーマだけから作り、中身・暗号文・ラベルは入れない。置物でなければ None。この 1 行の PL は $NBEncryptedCellSchemaPrivacyLevel。
### $NBEncryptedCellSchemaPrivacyLevel
型: Number, 初期値: 0.3
置物セルのスキーマ 1 行の PL。アクセスレベルがこれ未満の送り先には 1 行を出さない。$NBSendDataSchema が False のときは列名などを省いた `[暗号化セル PL …]` だけにする。
### NBCellWriteEncrypted[nb, cellIdx, placeholder] → Association|Failure
開いているノートブックのセル cellIdx を置物セル(暗号文を持つ置物か保留の置物)に置き換える(文書 16 の Inc4)。置き換えてよいのは、評価の出力のセル(Output・Print・Message・MSG・Echo)と、同じ CellUUID の保留の置物(あとで暗号化できたとき)だけ。置物の上書き・置物でない式・元のスタイルの食い違い・消せない設定(Deletable -> False)のセルは断る。書いたあとに同じ位置を読み戻して確かめる。選択(カーソル)も画面も動かさない。書く前に、そのノートで評価を元に戻すの履歴に残さない設定(UndoOptions の "RememberEvaluations" -> False)にする(置き換えの履歴が平文を抱えるため。文書 16 の U9)。暗号化はしない。
Options: "ExpectedCell" -> None (Cell 式を渡すと、今のセルの中身がそれと違うときは書かずに Failure["ChangedCell"] を返す), "DropUndo" -> False (True なら、書く間だけ元に戻すの履歴の長さを 0 にする。評価の外のボタンから書くとき用)
→ `<|"Status" -> "Written", "CellIdx", "CellUUID"|>`
### NBCellReplaceEncrypted[nb, cellIdx, placeholder, expectedDigest] → Association|Failure
開いているノートブックの置物セル cellIdx を、同じ CellUUID の新しい置物に置き換える(文書 16 の 5.9 節・Inc5 の編集の窓の「反映」)。今のセルの暗号文のハッシュ(PayloadDigest)が expectedDigest と同じときだけ書く(編集を始めたあとで、ほかの窓の反映や評価で替わった置物を上書きしない。保留の置物は None)。書けるのは暗号文を持つ置物だけ。消せない設定(Deletable -> False)の置物は、書く直前に消せる設定にしてから置き換える(V13: そのままでは NotebookWrite が隣へ挿し込む)。新しい置物の設定(消せない)はそのまま入る。書いたあとにセルの数と同じ位置の CellUUID・ハッシュを読み戻して確かめる。選択(カーソル)も画面も動かさない。暗号化はしない。
→ `<|"Status" -> "Written", "CellIdx", "CellUUID"|>`
### NBCellInsertEncrypted[nb, placeholder] → Association|Failure
開いているノートブックのカーソルの位置に、暗号文を持つ置物セルを 1 つ挿す(文書 16 の 5.9 節・Inc5 の「新しい機密セル」)。カーソルがセルの中(文の途中を含む)にあるか、セルを選んでいるときは、そのセル(選んだうちの最後)の後ろに挿す。セルの間にあるときは、その場所に挿す。文の途中にそのまま書くと置物が行内のセルになるため、必ずセルの間へ動かしてから書く(2026-12-09 に隠れた FE で確認)。書いたあとに、その CellUUID のセルが一番上の階層にちょうど 1 つあることを確かめる。
→ `<|"Status" -> "Written", "CellIdx", "CellUUID"|>`
### NBCellDeleteEncrypted[nb, cellIdx, cellUUID, expectedDigest] → Association|Failure
開いているノートブックの置物セル cellIdx を消す(文書 16 の 5.10 節: 宣言した置物は消せない設定なので、消すのはこの口だけ)。そのセルが置物で、CellUUID と暗号文のハッシュが渡した値と同じときだけ消す。消したあとに、その CellUUID のセルが減ったことを確かめる。確認の窓は出さない(呼び出し側が尋ねる)。
→ `<|"Status" -> "Deleted", "CellUUID"|>`
### NBCellSealDeclared[nb, cellIdx, placeholder, expectedCell] → Association|Failure
所有者が書いた平文のセル cellIdx(本文・入力など)を、そのセルに段 1 を宣言して暗号化した置物に置き換える(文書 16 の 5.9 節の最後、Inc5b)。書くのは暗号文を持ち、出どころが Declared の置物だけ。今のセルが expectedCell(暗号化した中身)と同じときだけ書く(読んでから書くまでに書き換えられた中身を、古い中身の置物で消さない)。置物・保留の置物・評価の出力(NBCellWriteEncrypted の受け持ち)・構造を担うセル(見出し・先頭のメタデータ・todo・ヘッダ)・元のスタイルの食い違いは断る。消せない設定(Deletable -> False)のセルは、書く直前に消せる設定にしてから置き換える(V13)。書く前に、そのノートで評価を元に戻すの履歴に残さない設定(UndoOptions の RememberEvaluations -> False)にする。書く間だけそのノートの元に戻すの履歴の長さ(UndoOptions の MaxLength)を 0 にし、書いたら元の値に戻す(クリックから書く置き換えを元に戻すと平文が戻ったため。宣言より前の元に戻すの履歴は消える)。書いたあとにセルの数と同じ位置の CellUUID・ハッシュを読み戻して確かめる。選択(カーソル)も画面も動かさない。暗号化はしない。
→ `<|"Status" -> "Written", "CellIdx", "CellUUID"|>`
### NBCellUnsealEncrypted[nb, cellIdx, plainCell, cellUUID, expectedDigest] → Association|Failure
開いているノートブックの置物セル cellIdx を、復号した平文のセル plainCell に戻す(文書 16 の 11.40 節の末尾。所有者がセキュリティキーで確かめて、暗号化したセルを秘匿 3・公開に下げたとき。2026-12-13)。今のセルが暗号文を持つ置物で、CellUUID と暗号文のハッシュが渡した値と同じときだけ書く。plainCell が置物か、置物を含むときは断る。消せない設定(Deletable -> False)の置物は、書く直前に消せる設定にしてから置き換える(V13)。書いたあとに、セルの数が同じで、その CellUUID の置物が 1 つ減ったことを確かめる。選択(カーソル)も画面も動かさない。復号も確認の窓もしない(呼び出し側が確かめる)。
→ `<|"Status" -> "Written", "CellIdx", "CellUUID"|>`

## セル内容分析
### NBCellUsesConfidentialSymbol[nb, cellIdx] → Boolean
セルが機密変数を参照しているかを返す。
### NBCellExtractVarNames[nb, cellIdx] → List
セル内容から Set/SetDelayed の LHS 変数名を抽出する。
### NBAccess`NBTextScopedVarNames[text] → List
コード文字列中の Module/Block/With/Function 局所変数とパターン変数(`x_` 等)の名前リストを返す。機密変数昇格(NBCellExtractVarNames や CellEpilog 連鎖登録)のスコープ除外に使う。スコープ付きローカルは評価後に消え永続データを持たないため機密変数テーブルへの昇格対象から外す(トップレベル代入は従来どおり昇格する)。
### NBCellExtractAssignedNames[nb, cellIdx] → List
セル内容から Confidential[] 内の代入先変数名を抽出する。
### NBShouldExcludeFromPrompt[nb, cellIdx] → Boolean
セルがプロンプトから除外すべきかを返す。
### NBIsClaudeFunctionCell[nb, cellIdx] → Boolean
セルが Claude 関数呼び出しセルかを返す。
### NBExtractAssignments[text] → List
テキストから Set/SetDelayed の LHS 変数名を抽出する。変数名は実文字で返す (InputText の `\[Alpha]` は α に戻す。2026-11-07)。
### NBTextMentionsQ[text, names] → Boolean
コード文字列 text が names (変数名のリスト) のどれかを識別子として含めば True。名前は実文字で渡す。text の側は α と `\[Alpha]` のどちらの綴りでも一致し、`$` で始まる名前もそのまま扱う (2026-11-07)。機密変数を含む行の伏せ字・依存セルの判定・履歴と実行結果の検査はこれを使う。
例: `NBTextMentionsQ["y = \\[Alpha] + 1", {"α"}]` → True、`NBTextMentionsQ["f[$secret]", {"$secret"}]` → True
### NBTextUsesConfidentialHead[text] → Boolean
text が登録済みの機密生成ヘッドを参照していれば True を返す。識別子境界(Unicode)で判定し、Map などへ関数値として渡される形(ブラケットなし)も検出する。

## 依存グラフ
### NBAccess`iCellToInputText[cell] → String
FrontEnd 経由でセルの InputText 形式を取得する。失敗時は NBCellExprToText にフォールバック。
### NBBuildVarDependencies[nb] → Association
ノートブックの Input セルを解析し変数依存関係グラフ `<|"var" -> {"dep1",...}|>` を返す。文字列リテラル内の識別子は除外。
### NBBuildGlobalVarDependencies[] → Association
Notebooks[] 全体の Input セルを走査して統合された変数依存関係グラフを返す。LLM 呼び出し直前の精密チェックで使用。通常実行時は軽量版 NBBuildVarDependencies[nb] を使用。
### NBUpdateGlobalVarDependencies[existingDeps, afterLine] → {updatedDeps, newLastLine}
既存の依存グラフに CellLabel In[x](x > afterLine)のセルのみ追加走査してマージする。完全なグラフを毎回構築するコストを回避するインクリメンタル版。
### NBTransitiveDependents[deps, confVars] → List
deps グラフ上で confVars に直接・間接依存する全変数名リストを返す。`NBTransitiveDependents[deps, confVars, excludeVars]` は excludeVars をファイアウォールとして扱い、それらの変数へは伝搬させず、それら経由の間接依存も検出しない。
### NBScanDependentCells[nb, confVarNames, opts] → Integer
依存グラフを使って機密変数に依存するセルに NBMarkCellDependent を適用し、新たにマークしたセル数を返す。`NBScanDependentCells[nb, confVarNames, deps, opts]` は事前計算済みの依存グラフ deps を使う(二重計算回避)。Claude 関数呼び出しセルと通知セル(CellTags "claudecode-notice")は除外。直前 Input セルの TaggingRules `{"claudecode","declassified"}` が "direct"/"dependent" のとき対応する Output は機密解除の視覚スタイル($NBDeclassifiedDirectCellOpts / $NBDeclassifiedDependentCellOpts)に切り替わる。
機密の入力の出力には、入力の PL を引き継いだ印を付ける。対象は Output・Print・Message・MSG・Echo。暗号化したセル(置物)は書き換えない。
Options: "ExcludeVars" -> {} (NBTransitiveDependents に渡す伝搬ファイアウォール変数), "VarLevels" -> <||> (機密変数 -> PL。渡すと依存の出力に元の PL を残す)
### NBFilterHistoryEntry[entry, confVars] → entry
履歴エントリ内の response/instruction に現時点の機密変数名または値が含まれる場合にそのフィールドをブロックする。confVars は現在の機密変数名リスト。
### NBDependencyEdges[nb] → List
ノートブックの変数依存関係をエッジリストで返す。
→ `{DirectedEdge["dep", "var"], ...}`("dep" → "var" は "var が dep に依存する")
`NBDependencyEdges[nb, confVars]` は機密変数 confVars に関連するエッジのみ返す。
### NBDebugDependencies[nb, confVars]
依存グラフ・推移依存・セルテキストを Print で表示するデバッグ関数。
### NBPlotDependencyGraph[opts] / NBPlotDependencyGraph[nb, opts]
全ノートブック統合(既定)または指定ノートブックの依存グラフをプロットする。ノードは変数名・Out[n]、直接秘密は赤、依存秘密は橙で着色。NB内エッジは濃い実線、クロスNBエッジは薄い破線。
Options: "Scope" -> "Global"(既定)|"Local", PrivacySpec -> `<|"AccessLevel" -> 1.0|>`, GraphLayout -> "LayeredDigraphEmbedding"(内部既定、通常は変更不要)
例: `NBPlotDependencyGraph[EvaluationNotebook[], "Scope" -> "Local"]`

## 関数定義解析
### NBGetFunctionGlobalDeps[nb] → Association
ノートブック内の全関数定義を解析し、各関数が依存する大域変数のリストを返す。
→ `<|"関数名" -> {"大域変数1", ...}, ...|>`
パターン変数とスコーピング局所変数(Module/Block/With/Function)は除外。

## ノートブック TaggingRules
### NBGetTaggingRule[nb, key] → 値|Missing[]
ノートブックの TaggingRules から key の値を返す。`NBGetTaggingRule[nb, {key1, key2, ...}]` でネストパス指定可。キーがなければ Missing[]。
### NBSetNotebookDefaultModel[nb, provider, modelName]
ノートブックのデフォルトモデル(claudecode パレット設定 paletteProvider/paletteModelName)を書き換える。NBAccess 以外がノートブック内部データを書き換えない原則に従い書き込みは NBAccess が行う。
### NBGetNotebookDefaultModel[nb] → {provider, modelName}|Missing["NotDeclared"]
ノートブックのデフォルトモデルを返す。未設定なら Missing["NotDeclared"]。
### NBSetTaggingRule[nb, key, value]
ノートブックの TaggingRules に key -> value を設定する。`NBSetTaggingRule[nb, {key1, key2}, value]` でネストパス指定可。
### NBDeleteTaggingRule[nb, key]
ノートブックの TaggingRules から key を削除する。
### NBListTaggingRuleKeys[nb] → List
TaggingRules の全キーを返す。`NBListTaggingRuleKeys[nb, prefix]` で prefix で始まるキーのみ返す。

## 汎用履歴データベース
履歴は TaggingRules に差分圧縮で保存される。エントリは fullPrompt/response/code 等のフィールドを直前エントリとの Diff で圧縮。
### NBHistoryData[nb, tag, opts] → Association
TaggingRules から履歴データを読み取り、差分圧縮されたエントリを復元して返す。
→ `<|"header" -> <|...|>, "entries" -> {<|...|>, ...}|>`
Options: Decompress -> True (False で Diff オブジェクトのまま返す)
### NBHistoryRawData[nb, tag] → Association
差分圧縮を解除せずに履歴データを返す(内部用)。
### NBHistorySetData[nb, tag, data]
TaggingRules に履歴データを書き込む。data は `<|"header" -> ..., "entries" -> {...}|>`。entries は差分圧縮されていない平文で渡すこと(自動圧縮される)。
### NBHistoryAppend[nb, tag, entry, opts]
エントリを履歴に追加する。差分圧縮: 直前エントリの fullPrompt/response/code を Diff で圧縮。
Options: PrivacySpec -> Automatic (指定すると privacylevel をエントリに記録)
### NBHistoryEntries[nb, tag, opts] → List
差分圧縮を復元した全エントリリストを返す。
Options: Decompress -> True (False で Diff オブジェクトのまま返す)
### NBHistoryUpdateLast[nb, tag, updates]
最後のエントリを更新する。updates は `<|"response" -> ..., "code" -> ..., ...|>`。
### NBHistoryReadHeader[nb, tag] → Association
履歴のヘッダー Association を返す。
### NBHistoryWriteHeader[nb, tag, header]
履歴のヘッダーを書き込む。
### NBHistoryEntriesWithInherit[nb, tag, opts] → List
親履歴を含む全エントリを返す。header の parent/inherit/created に従って親チェーンを辿る。
Options: Decompress -> True (False で Diff オブジェクトのまま返す)
### NBHistoryListTags[nb, prefix] → List
prefix で始まる履歴タグ一覧を返す。
### NBHistoryDelete[nb, tag]
指定タグの履歴を TaggingRules から削除する。
### NBHistoryReplaceEntries[nb, tag, entries]
エントリリスト全体を置換する。コンパクションやバッチ更新に使用。
### NBHistoryUpdateHeader[nb, tag, updates]
ヘッダーにキーを追加・更新する。既存キーは上書き、新規キーは追加。
### NBHistoryCreate[nb, tag, diffFields] / NBHistoryCreate[nb, tag, diffFields, headerOverrides] → header
新しい履歴データベースを作成する。diffFields は差分圧縮対象のフィールド名リスト(例: `{"fullPrompt", "response", "code"}`)。既存 DB に diffFields がある場合は既存ヘッダーを返す(冪等)。ヘッダーには "type"->"history_header", "parent"->None, "inherit"->True, "created"->AbsoluteTime[] が既定で自動付与され、既存ヘッダー/headerOverrides とマージされる。
### NBHistoryCacheClear[]
履歴読み取りキャッシュ($iNBHistoryCache)をクリアする。

## セッションアタッチメント
### NBHistoryAddAttachment[nb, tag, path]
セッションにファイルをアタッチする。ヘッダーの "attachments" リストにパスを追加(重複除去)。
### NBHistoryRemoveAttachment[nb, tag, path]
セッションからファイルをデタッチする。
### NBHistoryGetAttachments[nb, tag] → List
セッションのアタッチメントリストを返す。
### NBHistoryClearAttachments[nb, tag]
セッションの全アタッチメントをクリアする。
### NBHistoryClearAll[nb, prefix, PrivacySpec -> ps]
prefix で始まる全履歴を削除する。PrivacySpec -> `<|"AccessLevel" -> 1.0|>` が必須。セルレベルの機密・機密依存タグは削除しない。ノートブックを他者に渡す際の履歴情報除去用。
Options: PrivacySpec -> Automatic

## API キーアクセサ
### NBGetAPIKey[provider, opts] → String
AI プロバイダの API キーを返す。provider: "anthropic" | "openai" | "zai" | "kimi" | "github" | "elsevier"。AccessLevel >= 1.0 が必須で、呼び出し側で PrivacySpec -> `<|"AccessLevel" -> 1.0|>` を明示指定すること(不足時は $Failed)。SystemCredential へのアクセスを一元管理。
Options: PrivacySpec -> Automatic
### NBListProviderModels[provider] → Association
クラウドプロバイダ(anthropic/openai/zai/kimi)の利用可能モデル ID リストを返す。API キーは内部で SystemCredential から読み外部に出さない。PrivacySpec/AccessLevel 指定は不要。
→ `<|"Status" -> _, "Provider" -> _, "Models" -> {_String..}|>`

## ローカル LLM API キーアクセサ
### NBGetLocalLLMAPIKey[provider, url, opts] → String
ローカル LLM サーバー(LM Studio 等)の API キーを SystemCredential から返す。照合は {provider, url} ペア。AccessLevel >= 1.0 が必須(PrivacySpec -> `<|"AccessLevel"->1.0|>` 明示)。解決優先度: (1)完全一致 (2)localhost⇔127.0.0.1 置換版 (3){provider, "*"} ワイルドカード (4)フォールバック名 `ToUpperCase[provider]<>"_API_KEY"`。
Options: PrivacySpec -> Automatic
例: `NBGetLocalLLMAPIKey["lmstudio", "http://127.0.0.1:1234", PrivacySpec -> <|"AccessLevel" -> 1.0|>]`
### NBSetLocalLLMAPIKey[provider, url, credentialName] → Rule
{provider, url} → credentialName のマッピングを登録する。SystemCredential の実値自体は書き込まない(名前の紐付けのみ)。
→ `{provider, normalizedUrl} -> credentialName`
### NBStoreLocalLLMAPIKey[provider, url, credentialName, key]
上記マッピング登録に加えて `SystemCredential[credentialName] = key` も同時設定する。初回セットアップ用。
### NBRemoveLocalLLMAPIKey[provider, url]
{provider, url} のエントリを削除する。SystemCredential 本体は変更しない。
### NBLocalLLMAPIKeyMap[] → Dataset
登録済みローカル LLM サーバー → API キー名マッピングを Dataset で返す。Configured 列は SystemCredential が実際に設定済みかを示す。
### NBLocalLLMCredentialName[provider, url] → String
SystemCredential 名のみを返す(値は取得しない)。AccessLevel チェックなし。登録確認用。

## 汎用 credential アクセス
API キー以外の資格情報(IMAP パスワード・OAuth トークン・HMAC 鍵等)を扱う唯一の正規口。SystemCredential への生アクセスはこの 4 関数に閉じる。API キーは従来通り NBGetAPIKey / NBGetLocalLLMAPIKey を優先。
### NBGetCredential[name] → String|Missing["NotFound", name]
SystemCredential から値を返す唯一の正規読み出し口。文字列値のほか `<|"Secret" -> ...|>` 形式の資格情報オブジェクトも受け付ける。未設定・空名・取得失敗は Missing["NotFound", name]。値はログに残さない。
### NBSetCredential[name, value] → True|$Failed
SystemCredential への唯一の正規書き込み口。name/value ともに文字列。成功で True、失敗・空名で $Failed。
### NBRemoveCredential[name] → True|$Failed
SystemCredential のエントリを削除する。成功で True、失敗・空名で $Failed。
### NBCredentialConfiguredQ[name] → Boolean
値を返さずに設定済みかどうかだけを返す。

## NBAccess 管理変数への登録 API
外部パッケージは $NBAllowedHeads / $NBApprovalHeads / $NBApprovalSetSymbols / $NBFileReadHooks / $NBTrustedPackageHeads / $NBLLMQueryFunc / $NBAutoEvalProhibitedPatterns へ直接代入せず、必ずこれらを通すこと(正規化・重複排除・型検査を一元化)。head 引数は String 単体 / List / Symbol を受け付ける。
### NBRegisterAllowedHeads[heads] → Integer
head 名を許可 head へ追加する(重複排除)。追加先は `$NBAllowedHeadsByCategory["Registered"]` で、$NBAllowedHeads はそこから再計算される($NBAllowedHeads を直接書き換えてはならない: NBValidateHeldExpr が判定のたびにカテゴリ表から作り直すので消える)。戻り値は追加後の総件数。
### NBRegisterApprovalHeads[heads] → Integer
head 名を $NBApprovalHeads へ追加し承認ゲート対象化する。戻り値は追加後の総件数。
### NBRegisterApprovalSetSymbols[names]
方針変数名(String / Symbol / その List)を $NBApprovalSetSymbols へ追加する。その変数への代入は Module/With/Block の内側でも承認対象になる(02 v1.2 N10 / A-4、2026-11-09)。
### NBRegisterFileReadHook[f] → Integer
NBAccess 経由のファイル読取の後に呼ぶフック `f[path, pl]` を $NBFileReadHooks へ追加する(冪等、戻り値は登録数)。他パッケージは $NBFileReadHooks を直接書き換えずこの関数で登録する(SourceVault_integrity.wl が来歴の供給点を登録、03 SystemDoctor 拡張仕様 v0.4 §6.2、2026-11-10)。提案コードからの呼び出しは承認対象($NBApprovalHeads)。
### NBRegisterTrustedPackageHeads[context, patterns] → List|$Failed
package 文脈の信頼 head パターンを $NBTrustedPackageHeads[context] に登録する。戻り値は登録後のパターンリスト。context が空文字/パターンが空なら $Failed。$NBDenyHeads / $NBApprovalHeads の明示登録はこの信頼より優先される。
例: `NBRegisterTrustedPackageHeads["SourceVault`", {"SourceVault*"}]`
### NBRegisterLLMQueryFunc[f] → f|None|$Failed
NBCellTransformWithLLM が使う非同期 LLM コールバックを登録する。シグネチャ: `f[prompt, callback, nb, opts]`。`NBRegisterLLMQueryFunc[None]` で解除。Null は $Failed。
### NBRegisterAutoEvalProhibitedPatterns[patterns] → Integer|$Failed
自動評価禁止パターンリストを設定する(追加ではなく置換)。patterns は List。戻り値は件数、非 List は $Failed。

## フォールバックモデル / プロバイダアクセスレベル
### NBSetFallbackModels[models]
フォールバックモデルリストを設定する。models: `{{"provider","model"}, {"provider","model","url"}, ...}`。
例: `NBSetFallbackModels[{{"anthropic","claude-opus-4-6"},{"lmstudio","gpt-oss-20b","http://127.0.0.1:1234"}}]`
### NBGetFallbackModels[] → List
フォールバックモデルリスト全体を返す。既定値: `{{"anthropic","claude-opus-5"}, {"openai","gpt-6.3-astra"}}`。
### NBSetProviderMaxAccessLevel[provider, level]
プロバイダーの最大アクセスレベル(0.0〜1.0)を設定する。このレベルを超えるアクセスレベルのリクエストにはフォールバックしない。
例: `NBSetProviderMaxAccessLevel["anthropic", 0.5]`
### NBGetProviderMaxAccessLevel[provider] → Real
プロバイダーの最大アクセスレベルを返す。未登録プロバイダーは 0.5。既定プリセット: claudecode/anthropic/openai/chatgptcodex/codex = 0.5、zai/kimi = 0.25(外部クラウド課金APIのため低信頼扱い)、lmstudio/freetoken/llamacpp = 1.0(自宅内・信頼機器扱いのローカル LLM)。ユーザーが NBSetProviderMaxAccessLevel で変更済みの値は上書きされない。
### NBGetAvailableFallbackModels[accessLevel] → List
指定アクセスレベルで利用可能なフォールバックモデルのリストを返す。プロバイダーの MaxAccessLevel >= accessLevel のモデルのみ。
例: `NBGetAvailableFallbackModels[0.8]` → lmstudio のみ
### NBLocalLLMURLProximity[url] → "Localhost"|"SameSubnet"|"Remote"|"Unknown"
接続先の距離を判定する(rule 107)。サブネット判定は第3オクテットまで(/24 相当)の一致。ホスト名・IPv6 など判定できないものは "Unknown"(安全側で Remote 扱い)。
### NBLocalLLMEffectiveMaxAccessLevel[provider, url] → Real
接続先の距離を勘案した実効最大アクセスレベルを返す(rule 107)。ローカル LLM(lmstudio/llamacpp/freetoken 等)が localhost も同一サブネットも指さない場合、登録上限に関係なく $NBRemoteLocalLLMAccessCeiling(既定 0.25)へ強制的に下げる。クラウド provider には適用しない。url 未指定時は距離を判定せず登録値をそのまま返す。
### NBSetSubnetTrust[True|False]
サブネット信用を設定する正規口(rule 107)。True のとき現在の自機 IP 集合を控える。以後 IP が変わると NBSubnetTrustActive[] が自動的に信用を失効させる。
### NBSubnetTrustActive[] → Boolean
「今この瞬間サブネット信用が有効か」を返す。信用を与えた時点から自機 IP 集合が変わっていたら別のネットワークへ移動したとみなしその場で信用を失効させ False を返す(ノート PC を Mathematica 起動したまま別のサブネットへ持ち出す運用への対応)。比較対象は loopback / link-local を除いた IPv4 集合。
### $NBTrustCurrentSubnet
型: Boolean, 初期値: False
現在の同一サブネットを信用するか(rule 107)。False の間は、localhost 以外のローカル LLM は同一サブネットであっても $NBRemoteLocalLLMAccessCeiling(0.25)へ強制限定される。サブネット一致は信用の根拠にならない(別 LAN で同じ IP を名乗るサーバがあり得る)ため、人間がその場で判断して明示的に True にする。永続化禁止: セッション(カーネル)限りの値。ノートブックの TaggingRules や設定ファイルに書かないこと(保存すると別のネットワークでそのノートを開いた瞬間に「信用する」が黙って復活し、防ごうとしている攻撃そのものを通してしまう)。
### $NBRemoteLocalLLMAccessCeiling
型: Number, 初期値: 0.25
localhost / 同一サブネット外のローカル LLM への強制アクセスレベル上限(rule 107)。
### NBProviderCanAccess[provider, accessLevel] → Boolean
プロバイダーが指定アクセスレベルのデータにアクセス可能かを返す。MaxAccessLevel >= accessLevel なら True。
### NBModelCanHandleAccessLevel[modelSpec, accessLevel] → Boolean
モデル指定がそのアクセスレベルのデータを扱えるかを返す。Private ノート(レベル 1.0)でクラウドモデル(=0.5)を拒否しローカル LLM(lmstudio=1.0)のみ通すために使う。modelSpec: `{provider, model}` | `{provider, model, url}` | "model" | Automatic(未指定は True)。
### NBModelProviderName[modelSpec] → String
modelSpec から provider 文字列を取り出す。
### NBNotebookRequiredAccessLevel[nb] → Real
ノートブックが要求するアクセスレベルを返す。Private 宣言(CloudPublishable -> False)なら 1.0(クラウド禁止)、それ以外は 0.0。

## 信頼ローカルサーバー
### NBRegisterTrustedLocalServer[assoc]
信頼できるローカル LLM サーバを登録する。assoc: `<|"MachineName" -> _, "Subnet" -> _, "Provider" -> _, "URL" -> _|>`。IP/サブネットはセキュリティ境界なので NBAccess が管理。モデル名は含めない(SourceVault が intent 解決で扱う)。起動ファイルから呼んで信頼リストに追加する。
例: `NBRegisterTrustedLocalServer[<|"MachineName"->"phoenix", "Subnet"->"192.168.2", "Provider"->"lmstudio", "URL"->"http://192.168.2.110:1234"|>]`
### NBResolveLocalServer[] → Association
現在のマシン環境($MachineName と自 IP のサブネット)を信頼リストと照合し、信頼できるローカル LLM サーバ `<|"Provider" -> _, "URL" -> _, "Trusted" -> _, ...|>` を返す。未知のサブネットでは安全側に倒し localhost(127.0.0.1)のローカルサーバのみ返す。リモート IP の LM Studio には信頼サブネット内でのみ接続する。モデル名は返さない。
### NBTrustedLocalServers[] → Dataset
現在登録されている信頼ローカルサーバのリストを返す。
### NBSyncClaudeModelVars[opts]
SourceVault にキャッシュされているモデルで ClaudeCode の `$ClaudeModel` / `$ClaudeDocModel` / `$ClaudeAdvisaryModel` / `$ClaudePrivateModel` / `$ClaudeFallbackModels` を更新する。intent 割当てマップ(SourceVaultModelIntentMap)を読み SourceVaultResolve でモデル ID に解決、ローカルサーバの URL は NBResolveLocalServer で安全に解決して実変数へ代入。具体的なモデル ID または "Automatic" を intent に指定した場合は intent 解決を経ずそのまま採用する。$ClaudeAdvisaryModel は「未設定」を表すパッケージ既定 `{"chatgptcodex", "Automatic"}` からのみ自動上書きし、セッション中に手動設定済みの値は Force -> True を指定しない限り上書きしない(スキップ時は report に "$ClaudeAdvisaryModel_SKIPPED" として理由を記録)。SourceVault 未ロードなら何もしない。SourceVault ロード時に自動実行。
Options: "Verbose" -> False, "Force" -> False($ClaudeAdvisaryModel のセッション上書きを強制)

## アクセス可能ディレクトリ
### NBSetAccessibleDirs[nb, {dir1, ...}] / NBSetAccessibleDirs[{dir1, ...}]
Claude Code が参照可能なディレクトリリストを TaggingRules に保存する。nb 省略時は EvaluationNotebook[]。
### NBGetAccessibleDirs[nb] / NBGetAccessibleDirs[] → List
保存されたアクセス可能ディレクトリリストを返す。nb 省略時は EvaluationNotebook[]。
### NBResolvePathRef[pathRef] → String|Missing[...]
PathRef(NBNormalizePath が返す Association、または `{"$onWork", ...}` 形式のシンボリックパスリスト)を現 PC の実パスへ解決する。解決でき実在すれば絶対パス文字列、解決できない(ルート未定義・別 PC エイリアスのみ)なら Missing[...]。SourceVault ロード済みなら iSVResolvePath を利用。rule 104: alias-only / root-missing な PathRef は実パスに解決されない。
### NBSetAccessiblePathRefs[nb, refs] / NBSetAccessiblePathRefs[refs]
AccessPathRef のリストを notebook の TaggingRules(claudeAccessiblePathRefs)に保存する。nb 省略時は EvaluationNotebook[]。各 AccessPathRef は `<|"PathRef" -> _, "Mode" -> "List"|"Read"|"ReadWrite", "CloudSend" -> False|True|"Ask"|>`。claudeAccessiblePathRefs を正本とし、旧 claudeAccessibleDirs は read fallback。
### NBGetAccessiblePathRefs[nb] / NBGetAccessiblePathRefs[] → List
notebook に保存された AccessPathRef リストを返す。claudeAccessiblePathRefs が無い旧 notebook では claudeAccessibleDirs を AccessPathRef に変換して返す(read fallback)。実パスへの解決は NBResolvePathRef / NBGetAccessibleDirs で行う。
### NBNormalizeAccessPathRef[dirOrRef] → Association
旧形式の絶対パス文字列または部分的指定を完全な AccessPathRef Association に正規化する。文字列なら NBNormalizePath で PathRef 化し Mode -> "Read"、CloudSend -> "Ask" を既定とする。既に AccessPathRef なら不足キーを既定で補う。
### NBAuditCodexAccessibleDirs[dirs, opts] → Association
Codex に公開する前に dirs 配下に Codex の最大アクセスレベルを超えるファイル(.env/*secret*/*credential*/*token*/秘密鍵/API キー類似内容など)がないか検査する必須ゲート。デフォルト動作は fail-stop(危険ファイル発見時は Failure を返し Codex を起動しない)。有限 MaxDepth を指定すると走査未完のためそれ自体がセキュリティ失敗扱いになる。
Options: "MaxDepth" -> Infinity, "OnDanger" -> "Fail" (または "DenyAndContinue"), "ScanContents" -> True, "MaxFileScanBytes" -> 262144
戻り値: `<|"Status", "Gate", "Findings", "AuditedDirs", "FileCount", "Truncated", "SuggestedDenyRules"|>`

## カーソル移動
### NBMoveToEnd[nb]
ノートブックの末尾にカーソルを移動する。

## Job 管理(非同期出力位置管理)
ClaudeQuery/ClaudeEval の非同期出力位置を管理する。
### NBBeginJob[nb, evalCell] → jobId
評価セルの直後に3つの不可視スロットセルを挿入しジョブ ID を返す。evalCell が CellObject でない場合はノートブック末尾に挿入。スロット1: システムメッセージ(進捗・フォールバック通知)、スロット2: 完了メッセージ、アンカー: レスポンス書き込み位置マーカー。
### NBWriteSlot[jobId, slotIdx, cellExpr]
ジョブのスロットに Cell 式を書き込み可視にする。同じスロットに再書き込みすると上書きされる。
### NBJobMoveToAnchor[jobId] → True|False
アンカーセルの直後にカーソルを移動する。レスポンスコンテンツの書き込み前に呼ぶ。位置確定できたら True。アンカー消失時はノートブック末尾へ退避し True。jobId 不明なら False(呼び出し側で末尾退避)。
### NBEndJob[jobId]
ジョブを正常終了する。未書き込みスロットとアンカーを削除する。
### NBAbortJob[jobId, errorMsg]
エラーメッセージを書き込みジョブを終了する。
### NBBeginJobAtEvalCell[nb] → jobId
EvaluationCell[] を内部取得してその直後に Job スロットを挿入する。claudecode が CellObject を保持する必要がない。
### NBJobResetSlotWritten[jobId, slotIdx]
ジョブスロットの書き込み済みフラグをリセットする。同一スロットへの再書き込みを許可する際に使用。

## 機密変数・ヘッド管理
### NBGetConfidentialVars[] → Association
現在の機密変数テーブル `<|"varName" -> level|>` を返す。
### NBSetConfidentialVars[assoc]
機密変数テーブルを一括設定する。assoc: `<|"varName" -> True, ...|>`
### NBClearConfidentialVars[]
機密変数テーブルをクリアする。
### NBRegisterConfidentialVar[name, level]
機密変数を1つ登録する。level 既定 1.0。
### NBUnregisterConfidentialVar[name]
機密変数を1つ解除する。
### NBGetConfidentialHeads[] → Association
登録済みの機密生成ヘッド表 `<|name -> level|>` を返す。
### NBRegisterConfidentialHead[name, level]
「返り値が機密たり得る関数ヘッド」を登録する。level 既定 1.0。SourceVault 等のデータ層がロード時に登録し、claudecode が LLM 生成コードの自動機密マークと CellEpilog の依存秘密判定に使う。
### NBUnregisterConfidentialHead[name]
機密生成ヘッドの登録を1つ解除する。

## クラウド公開設定
### NBGetCloudPublishable[path] → True|False|Missing[...]
ノートブックのクラウド公開宣言を読み取る。True=クラウドLLM可、False=クラウド禁止、Missing["NotDeclared"]=宣言無し(パスベース判定へフォールバック)、Missing["NoHeader"] / Missing["NoRawHeader"]=内部エラー。
### NBSetCloudPublishable[path, True|False, opts] → Association
ノートブックのクラウド公開宣言を設定する(TaggingRules > SourceVault > CloudPublishable)。設定後は NBFileSpec の PrivacyLevel が自動決定される(0.4 / 0.5 / 1.0 / {0.5, 1.0})。
Options: "AccessSpec" -> Automatic (既定で AccessLevel 0.7 相当), "DryRun" -> False
戻り値は NBWriteHeader と同形。
### NBClearCloudPublishable[path, opts] → Association
ノートブックのクラウド公開宣言を「未指定」状態に戻す。SourceVault キーが空になれば削除。
Options: "AccessSpec" -> Automatic (既定で AccessLevel 0.7 相当), "DryRun" -> False
戻り値: `<|"Status" -> "OK"|"DryRunOK"|"Failed", "Before", "After", "NoOp", "Path"|>`
### NBSetNotebookPrivate[nb] / NBSetNotebookPrivate[nb, False] / NBSetNotebookPrivate[]
ノートブック全体を Private(CloudPublishable -> False)宣言し全セルの PrivacyLevel を 1.0 にする。ライブの NotebookObject に即時反映し、保存済みならファイルヘッダにも永続化する。NBSetNotebookPrivate[nb, False] で解除。nb 省略時は EvaluationNotebook[]。

## ノートブック修復・クリーンアップ
### NBRepairNotebookCache[path] → Association
.nb ファイルの outline cache を正規化する。「Wolfram システム外で編集されたようです」ダイアログが繰り返す .nb に使う。ファイル内容は変わらない。
戻り値: `<|"Status" -> "OK"|"Failed", "Path", "WasAlreadyOpen"|>`
### NBRepairNotebookCacheFolder[dir, opts] → Association
dir 配下の .nb を全部修復する。
Options: "Recursive" -> True
戻り値: `<|"Status", "Directory", "TotalFiles", "Succeeded", "Failed", "Details"|>`
### NBRepairNotebookCacheStrict[path] → Association
NBRepairNotebookCache が効かなかった場合の強力版。NotebookImport → CreateDocument → NotebookSave で再作成する。実行前に開かれているノートは閉じられる。
戻り値: `<|"Status" -> "OK"|"Failed", "Path", "Method" -> "RecreateAndSave"|>`
### NBCleanupTmpFiles[dir, opts] → Association
dir 配下の .nb.tmp-* 残骸を削除する。
Options: "Recursive" -> True
戻り値: `<|"Status", "Directory", "Deleted", "Files"|>`

## セキュリティポリシー
NBAccess のアクセス制御・承認システム。NBAuthorize が PolicyGate + ScoreGate + EnvironmentGate を統合して AccessDecision を返す。
### $NBAllowedHeads
型: List
LLM が自由に実行可能な head のリスト。$NBAllowedHeadsByCategory から有効カテゴリの head を集約して動的に計算される。外部からの追加は NBRegisterAllowedHeads を使う。
### $NBApprovalHeads
型: List
人間承認を要する head のリスト。NBMarkCellConfidential・NBSetSnapshotPrivacyLevel・NBRegisterFileReadHook 等がここに登録され、実行時に承認ゲートを発火する。追加は NBRegisterApprovalHeads を使う。
### $NBCommitterAutoApprovableHeads
型: List(String)
ApprovalMode "CommitterAutoApprove"(DirectLLMRescue 等の自動 commit)が人間の承認なしに通してよい head のリスト(ノート書込系と NotebookWrite のみ)。$NBApprovalHeads の他の head(TurnWiki の昇格、SourceVault の方針/出口 API、所有者 ticket 等)は Committer でも承認が要る。
### $NBApprovalSetSymbols
型: List(String)
代入(Set/SetDelayed/AppendTo/AssociateTo/ApplyTo 等。`{a, x} = …` や `x[[i]] = …` の左辺も含む)が Module/With/Block の内側でも人間承認を要する方針変数の短い記号名のリスト(文脈は問わず照合)。既定は SourceVault の Web 関所切替($SourceVaultWebGuardPrompter/Enabled/Required/Policy 等)、$SourceVaultPrincipal、security profile、所有者 ticket・AutoTrigger permit の鍵、要約 LLM の送り先、来歴台帳・integrity 関連の方針変数、$NBFileReadHooks、Claude に読ませるフォルダ($ClaudeAccessibleDirs・$ClaudeWorkingDirectory・$packageDirectory)、関所の判定を決める変数そのもの($NBApprovalHeads・$NBDenyHeads・$NBApprovalSetSymbols・$NBTrustedPackageHeads・$ClaudePermissionMode・$NBEffectClassOverrides・$NBTrustedHeadIterationLimit・$ClaudeAllowHardDenyOverride・$NBCommitterAutoApprovableHeads)など。追加は NBRegisterApprovalSetSymbols を使う。`x++` などの増減と ClearAll も代入として扱う。Unset/Clear/Remove は $NBDenyHeads。
### $NBFileReadHooks
型: List, 初期値: `{}`
NBAccess 経由のファイル読取(NBImport / NBCheckedImport / NBCheckedFileRead、評価スコープ透かしを持ち上げる場所)の後に呼ばれるフック `f[path, pl]` のリスト。フックの失敗は読取を止めない。追加は NBRegisterFileReadHook を使う(直接の代入は承認対象)。
### $NBDenyHeads
型: List
常に拒否する head のリスト。DeleteFile/RenameFile/CopyFile/SystemOpen/Run/RunProcess/StartProcess/Import/Export/Get/Put/PutAppend/Save/Install/Uninstall/URLExecute/CreateProcess/KillProcess/FileRemove/DeleteDirectory/SendMail/CloudDeploy/CloudPut/Quit/Exit/Abort/Unset/Clear/Remove/ExternalEvaluate 等の破壊的・脱出可能な head を含む恒久禁止リスト。
### $NBEffectClassOverrides
型: Association(`<|head -> <|"EffectClass", "BlockingRisk", "ExecutionPlacement", "RequiresFinalNode"|>, ...|>`)
head 名ごとの分類上書きテーブル(spec 5B.5A)。allowlist ではなく分類精度向上用。未登録 head はフォールバック分類(System` 純粋関数 -> PureComputation 等)に進む。既定で NIntegrate/NDSolve/NSolve/FindMinimum 等に LongRunningComputation/PossiblyLong/SubkernelSafe を割り当て済み。
### $NBTrustedPackageHeads
型: Association(`<|"コンテキスト`" -> {"名前パターン", ...}|>`), 初期値: `<|"SourceVault`" -> {"SourceVault*"}|>`
「package 文脈だが承認不要とみなす head」の登録テーブル。SourceVault* 公開関数は全経路で PrivacyLevel を考慮した安全設計(release gate / fail-closed / 承認は関数内部の gate が担う)であるため unknown-head 承認を免除する。$NBDenyHeads / $NBApprovalHeads の明示登録はこの信頼より優先される(deny/approval チェックが先に走る)。過剰実行は $NBTrustedHeadIterationLimit の静的 guard と SourceVault 側の実行時 guard で保護する。登録は NBRegisterTrustedPackageHeads を使う。
### $NBTrustedHeadIterationLimit
型: Integer, 初期値: 100
trusted package head を含む反復構造(Do/Table/For/Nest/Map over Range 等)の literal 反復数がこの値以上のとき NeedsApproval に格上げする閾値。
### NBAuthorize[obj, req] → Association
PolicyGate + ScoreGate + EnvironmentGate を統合した AccessDecision を返す。
戻り値: `<|"Decision" -> "Permit"|"Deny"|"Screen"|"RequireApproval", "ReasonClass", "RequiredAction", "VisibleExplanation", "RouteAdvice"|>`
### NBAuthorizeFile[pathOrSpec, req] → Association
NBFileSpec / file spec を NBAuthorize に渡す adapter。pathOrSpec が文字列なら NBFileSpec で base spec を取得。
### NBPermitQ[decision] → Boolean
NBAuthorize の AccessDecision を Boolean に落とす fail-closed helper。Decision が "Permit" のときだけ True。判定不能なら False。
### NBPolicyGate[obj, req] → Association
半順序ラベルに基づく flow 判定。PolicyLabel/ContainerLabel/SinkLabel を考慮する。
### NBScoreGate[obj, req] → Association
数値スコアに基づく routing/screening 判定(advisory 体系)。
### NBEnvironmentGate[obj, req] → Association
実行環境に基づく制約チェック。Sink/Environment/Principal を考慮する。
### NBValidateHeldExpr[heldExpr, accessSpec, opts] → Association
HoldComplete[...] 式を Allowed Expression Surface に照合し AccessDecision を返す。
Options: "AllowedHeads" -> Automatic, "ApprovalHeads" -> Automatic, "DenyHeads" -> Automatic, "LabelCheck" -> Automatic, "PolicySnapshot" -> None
戻り値: `<|"Decision" -> "Permit"|"Deny"|"NeedsApproval"|"RepairNeeded", ...|>`
EffectClass 層が基礎判定より厳しい適格性を出して Decision を上げたときは `"ReasonClass" -> "EffectClassEscalation"`、"VisibleExplanation" に原因 head と EffectClass、`"EscalationHeads" -> {{head, EffectClass}, ...}` が入る (基礎判定の Deny/NeedsApproval の理由は保持する)。PermissionMode の変換だけで Decision が変わった場合 (ReviewOnly) は `"PermissionMode<mode>"`。従来はこの昇格で ReasonClass "None" のままになり、承認 UI に理由が出なかった (2026-10-15)。
### NBExecuteHeldExpr[heldExpr, accessSpec, opts] → Association
検証済み式を安全に実行し結果を返す。
Options: "TimeConstraint" -> 30, "ScreenMode" -> "Block" ("WarnOnly" で Screen 判定も実行許可), "PolicySnapshot" -> Automatic, "PreExecutionNotebookActions" -> {}, "Audit" -> True, "ApprovalMode" -> "None" ("UserApproved" / "CommitterAutoApprove")
戻り値: `<|"Success" -> True|False, "RawResult", "Error", "EvaluationPrivacy", "CommitterAutoApproveExecuted", ...|>`
NeedsApproval が Permit に昇格するのは "UserApproved"(承認 UI で明示承認済み)か "CommitterAutoApprove" のみ。後者は accessSpec の "ExecutionRole" -> "Committer"、"MayWriteNotebook" -> True、"ExecutionKernel" -> "MainOnly"、TargetNotebook 一致、承認対象 head がすべて $NBCommitterAutoApprovableHeads 内であることが条件。
"EvaluationPrivacy" は評価スコープ透かし: この評価中に読まれたデータの PrivacyLevel の最大値 (評価ごとに 0.0 から開始)。NBImport 等の NBAccess 仲介 I/O に加え、NBNoteEvaluationPrivacy 経由でデータ層 (SourceVault) の読み取りも載る。入れ子の NBExecuteHeldExpr では内側の値が外側へ Max で伝搬する。
### NBNoteEvaluationPrivacy[pl] → Real
現在の評価スコープ透かしを pl まで引き上げる (Max のみ、下げない)。NBAccess の外のデータ層が私的データを読んだことを NBRedactExecutionResult に伝える入口で、SourceVault の SourceVaultNotePrivacy が呼ぶ (NBAccess は SourceVault に依存しない)。NBExecuteHeldExpr の外で呼んでも影響は無い。数値でない pl は 1.0 (fail-closed)。
### NBExecuteHeldExprSubkernelRaw[held, accessSpec, opts]
subkernel 専用の実行 wrapper。snapshot 検証・NBSubkernelExecutableQ・再検証をすべて通過し Permit のときのみ ReleaseHold する。戻り値は生の評価結果 / $TimedOut / $Failed(Association は返さない)。Screen/NeedsApproval/Deny/RepairNeeded はすべて $Failed。
Options: "TimeConstraint" -> 30 (Infinity なら TimeConstrained を使わない)
### NBSubkernelExecutableQ[held, accessSpec] → Boolean
held が subkernel で安全に実行できるかを返す(iShouldExecuteAsync の正式判定)。FrontEnd 操作・外部プロセス・ネットワーク・機密参照・DenyHeads/ApprovalHeads 該当などは False。
### NBValidateNotebookPreActions[actions, accessSpec] → List
PreExecutionNotebookActions のリストを検証し、許可された action だけを返す。必須 action は "MoveSelectionAfterNotebook"。
### NBInferExprRequirements[heldExpr, accessSpec, opts] → Association
式が必要とするアクセスレベル・書き込みターゲット・参照セル等を静的に推定する。
→ `<|"ReadCells", "WriteCells", "RequiredAccessLevel", "HasSideEffects" -> True|False, ...|>`
Options: "Depth" -> Infinity
### $NBRedactedResultMaxLength
型: Integer, 初期値: 6000
NBRedactExecutionResult / NBReleaseResult が返す RedactedResult(LLM に戻る評価結果本文)の最大文字数。Summary は従来どおり 200 字。文字列の結果は Short で省略せずこの長さまでそのまま返す。長い本文を読む道具(SlideGraphSectionText / SlideNotebookText など)の1ページはこれより小さくする。
### NBRedactExecutionResult[result, accessSpec, opts] → Association
実行結果を redact し安全な形で返す。accessSpec に "ConfidentialLineNumbers" があれば機密依存も検出しスキーマ化する。result の "EvaluationPrivacy" が accessSpec の AccessLevel を超える場合もスキーマのみ (型・サイズ・Head) に落とす (クラウド既定 0.5、ローカル 1.0)。
戻り値: `<|"RedactedResult", "Summary" -> String|>`
Options: "MaxSummaryLength" -> Automatic (= $NBRedactedResultMaxLength、既定 6000。旧既定 500)。文字列の結果は Short で省略せずその長さまでそのまま返し、Summary は 200 字。
### NBMakeContextPacket[nb, accessSpec, opts] → Association
notebook から安全な context packet を構築する。
Options: "CellRange" -> All, "IncludeSelection" -> True, "MaxCells" -> 50 (走査セル数の上限)
### NBReleaseResult[result, accessSpec, opts] → Association
実行結果を指定 sink に安全に release する。redaction + routing check を行う。
Options: "Sink" -> "CloudLLM", "MaxSummaryLength" -> Automatic (= $NBRedactedResultMaxLength)
### NBMakeRetryPacket[failureAssoc, accessSpec] → Association
失敗情報から秘密を含まない安全な retry packet を構築する。
### NBMakeFileAccessRequest[pathOrSpec, operation, opts] → Association
file 用の AccessRequest Association を組み立てる helper。operation: "ReadValue"|"WriteCell"|"WriteLog"|"SendExternal" など。
Options: "Subject" -> "ClaudeAgent", "Module" -> "claudecode", "Sink" -> Automatic, "Networked" -> Automatic, "Route" -> Automatic, "Provider" -> Automatic, "ModelIntent" -> Automatic, "AccessLevel" -> Automatic
### NBMakeRuntimeAccessSpec[contextPacket, role] → Association
Runtime/Orchestrator から NBAccess へ渡す accessSpec を作る。role: "ProposalEval"(既定, SubkernelAllowed)/"Committer"(MainOnly, FE/書込可, MoveSelectionAfterNotebook 許可)/"VisionFallback"/"ManualDispatch"。PolicySnapshot を凍結して埋め、contextPacket から ConfidentialSymbols/Secrets/Caller/WorkflowID/StepID/PermissionMode を取り込む。
### $ClaudePermissionMode
型: String, 初期値: "InteractiveSafe"
ClaudeEval/NBAccess 共通の権限モード(spec 5B)。値: "ReviewOnly"(提案のみ)|"StrictSafe"(AutoPermit のみ実行)|"InteractiveSafe"(標準、AskUserAllowed は承認 UI)|"WorkflowSafe"(Orchestrator、final node 分離)|"LegacyInteractive"|"DangerFullAccess"。実行中の判定では accessSpec/snapshot に焼き込んだ値を正とし global を読み直さない(I12)。
### $ClaudeAllowHardDenyOverride
型: Boolean, 初期値: False
DangerFullAccess モードでのみ意味を持つ。True のとき HardDeny 相当(Run/ExternalEvaluate/破壊的 IO 等)を承認可能(NeedsApproval)へ格上げする。既定 False では HardDeny は承認しても実行しない。
### $ClaudeOutputMode
型: String, 初期値: "Streaming"
ClaudeEval/NBAccess 共通の出力モード。"Streaming"(逐次。結果が出るたびに notebook へ出力、計算状況が見える)|"Batch"(集約。notebook へ即時出力せずバッファに溜め最後にまとめて出力、非同期並列の多数処理向け)。最優先事項は FrontEnd/カーネルのブロック回避であり、BlockingRisk が MayBlockFrontEnd の出力は Streaming でも自動的に集約側へ回る。単発 ClaudeEval(出力1個)では Streaming/Batch で結果は同じ(実質無影響)。
### NBRouteDecision[scoreOrAccessSpec] → Association
数値スコアまたは accessSpec から routing 推奨を返す(advisory)。
戻り値: `<|"Route" -> "CloudLLM"|"PrivateLLM"|"LocalOnly", "EffectiveRiskScore", "Thresholds", "Reason" -> String|>`
### $NBRoutingThresholds
型: Association, 初期値: `<|"Cloud" -> 0.5, "Private" -> 0.8|>`
NBRouteDecision の routing 閾値。EffectiveRiskScore < Cloud → CloudLLM 候補、Cloud <= score < Private → PrivateLLM 候補、Private <= score → LocalOnly。
### NBResolveOutputMode[mode, blockingRisk] → String
即出力("Immediate")か集約("Deferred")かを返す。blockingRisk が "MayBlockFrontEnd" なら常に "Deferred"。mode が "Batch" なら "Deferred"。
### NBResolveDesktopActionPath[held, accessSpec] → Association
desktop action wrapper からパスを安全解決・検証のみ行う(SystemOpen は呼ばない)。
戻り値: `<|"IsDesktopAction", "Validated", "Path"|>`
### NBResolveCredentialRef[ref, accessSpec] → Association
credential-ref を解決し secret 本体ではなく取得用 descriptor を返す。handler はこの descriptor で NBGetAPIKey を呼ぶ(rules/20: 鍵を返す補助関数は作らない)。
### NBCheckFileRead[path, accessSpec] → Association
path の読み取りが accessSpec の MayAccessFileSystem/AllowedDirectories scope 内か検査する。
戻り値: `<|"Allowed" -> _, "Reason" -> _|>`
### NBCheckFileWrite[path, accessSpec] → Association
path への書き込みが scope 内か検査する。
### NBCheckNetworkAccess[target, accessSpec] → Association
target(URL または `<|Scheme, Host, Port|>`)が AllowedNetworkTargets scope 内か検査する。
### NBCheckExternalProcess[cmd, accessSpec] → Association
外部コマンドが AllowedExternalCommands 内か検査する。
### NBCheckedImport[path, fmt, accessSpec]
NBCheckFileRead 通過後に Import する。違反時は AccessSpecViolation を返す。accessSpec を引数で受けるため LLM 生成コードに直接使わせてはいけない(緩い accessSpec を自分で書けば自己承認できてしまう)。LLM 向けには NBImport を使う。
### NBImport[path] / NBImport[path, fmt] → 任意
LLM 生成コード向けの NBAccess 仲介 Import。生の Import は $NBDenyHeads の恒久禁止 head だが、これは許可 head として利用できる。accessSpec は引数で受け取らず NBExecuteHeldExpr が実行時に束縛する「本物」を参照するため、呼び出し側が権限を偽装できない。読み取り範囲は accessSpec の AllowedDirectories、無ければ NBGetAccessibleDirs[](ノートブック宣言)に scope される。未宣言なら全拒否。
戻り値: Import の結果そのもの。拒否・失敗時は $Failed。
### NBCheckedExport[path, expr, fmt, accessSpec]
NBCheckFileWrite 通過後に Export する。
### NBCheckedURLRead[url, accessSpec]
NBCheckNetworkAccess 通過後に URLRead する。
### NBCheckedFileRead[path, accessSpec]
NBCheckFileRead 通過後にファイルを読み取る。
### NBCheckedFileWrite[path, content, accessSpec]
NBCheckFileWrite 通過後にファイルへ書き込む。
### NBRegisterFunctionSecurity[sym, spec]
関数 sym にセキュリティメタデータを登録する。spec: `<|"DefinitionLabel", "ExecPolicy" -> "Open"|"Guarded"|"Denied", "ReleasePolicy"|>`
### NBFunctionDefinitionLabel[f] → label
関数 f の定義ラベルを返す。コード自体の閲覧可否を制御する。
### NBFunctionExecPolicy[f] → String
関数 f の実行ポリシーを返す。"Open"|"Guarded"|"Denied"。
### NBFunctionReleasePolicy[f] → Association
関数 f の結果リリースポリシーを返す。
### GuardedApply[req, f, args] → 任意
f[args] をセキュリティポリシーに従って実行する。ExecPolicy が "Guarded" の場合、flow チェック後に実行し結果に適切なラベルを付与する。
### NBTryExecuteFinalActionHeld[held, accessSpec, opts] → Association
承認 wrapper を head の context に依存せず検出し引数パスを安全評価して OpenDesktopItem action に正規化し NBExecuteApprovedAction 経由で実行する。対象外なら `<|"Handled" -> False|>`。
Options: "ApprovalMode" -> "UserApproved"
### NBPolicySnapshot[] → Association
現在の NBAccess 動的 policy を凍結した Association を返す。snapshot mode の検証はこの snapshot を判定入力とし global を参照しない。キー: "SnapshotID"/"CreatedAt"/"NBAccessPolicyVersion"/"AllowedHeads"/"ApprovalHeads"/"DenyHeads"/"ConfidentialSymbols"/"Digest"/"Source"。
### $NBAccessPolicyVersion
型: 任意, 初期値: 未設定
利用者が設定する policy 版数。未設定なら snapshot の "NBAccessPolicyVersion" は "unversioned"。
### NBAcceptPolicySnapshot[snapshot] → Association
snapshot の必須キーと Digest を検証する。`<|"Valid" -> True|False, "Digest", "Reason"|>`。Valid のとき subkernel 内 $NBActivePolicySnapshot に保存してよいが、実行判定の正本は accessSpec["PolicySnapshot"]。snapshot install を許可拡張に使ってはならない。
### $NBActivePolicySnapshot
型: Association|None、初期値: None
NBAcceptPolicySnapshot が Valid と判定した最新 snapshot を保持する(主に subkernel 側)。参考情報であり実行判定の正本ではない(正本は各実行の accessSpec["PolicySnapshot"])。ノートブック再ロード時に無条件で None にリセットされる。
### NBApplyPolicySnapshot[snapshot] → Association
snapshot の digest を検証し正規化した snapshot を返す(global 復元はせず accessSpec 注入の補助に限定)。`<|"Valid", "Snapshot", "Reason"|>`
### NBDefaultFilePolicyLabel[spec] → label
Phase 4 暫定の file policy label を返す(DLM/LabelJoin 完全実装までの最小実装)。DLM ラベル体系は現時点で部分的なスタブであり、全面的に強制されているわけではない。
### NBNoExtraContainerLabel[] → label
Phase 4 暫定の container label を返す。

## 情報フロー制御
半順序ラベル(DLM)に基づく情報フロー制御 API。
### NBLabelQ[label] → Boolean
label が有効な NBAccess ラベルか判定する。
### NBLabelBottom[] → label
最小制約ラベル(public)を返す。
### NBLabelTop[] → label
最大制約ラベル(全拒否)を返す。
### NBLabelJoin[l1, l2] → label
ラベルの join(より制約的な方向)を返す。両方の制約を満たす方向。
### NBLabelMeet[l1, l2] → label
ラベルの meet(より緩い方向)を返す。
### NBLabelLEQ[l1, l2] → Boolean
l1 ⪯ l2(l1 の情報が l2 へ flow 可能)を判定する。
### NBCanFlowToQ[srcLabel, dstLabel] → Boolean
src から dst への flow が許可されるか判定する。
### NBCanDeclassifyQ[srcLabel, dstLabel, req] → Boolean
declassify が正当か判定する。
### Declassify[obj, req, releaseSpec] → 任意
obj のラベルを releaseSpec に従って引き下げる。req の Principal が acts-for 権限を持つ場合のみ許可。
### NBEffectiveLabel[obj, req] → label
オブジェクトと要求から実効ラベルを計算する。
### NBRegisterPrincipal[name, opts]
アクセス主体を登録する。
### NBGrantActsFor[p, q]
principal p が q として行動できる委任を登録する。
### NBActsForQ[p, q] → Boolean
p が q として行動可能か判定する。

## 承認ゲート・アクション実行
### NBRegisterAction[name, spec]
承認対象操作(desktop/notebook/filesystem)を action registry に登録する。spec キー: EffectClass, DefaultApprovalEligibility, AllowedTargetTypes, RequiresFinalNode, Validator, Executor。
### NBValidateAction[action, accessSpec] → Association
action association を registry の Validator + PermissionMode 変換で検証し Decision を返す。NBValidateHeldExpr と同形の戻り値。
### NBExecuteApprovedAction[action, accessSpec, opts] → Association
承認済み action を実行する。実行直前に再 validate し(TOCTOU 対策)、承認後に path/target が変化していれば PostApprovalValidationFailed で拒否。
Options: "ApprovalMode" -> "UserApproved"
### NBOpenFolderWithApproval[path]
OpenDesktopItem action(TargetType Folder)の薄い互換 wrapper。正本は action registry + permission mode。
### NBEnqueueFinalAction[action, accessSpec, opts] → actionID
承認済み final action を PendingFinalActionQueue に積む。直接同期実行せず、共有 polling tick が安全条件を満たしたとき1件ずつ実行する。
Options: "TTL" -> Automatic, "ApprovalStatus" -> "UserApproved", "MaxRetries" -> 100
### NBFinalActionTick[]
共有 polling tick から呼ばれ PendingFinalActionQueue の安全条件を確認して最大1件だけ実行する。新規 ScheduledTask は作らない。
### NBFinalActionStatus[actionID] → Association
queue item の状態を返す。actionID 省略時は全 item。状態: Pending/Running/Completed/Failed/Expired/Cancelled/NeedsRetryAfterAsync。
### NBCancelFinalAction[actionID]
queue item を Cancelled にする。
### NBFinalActionQueueSnapshot[] → Association
queue 全体の snapshot を返す(debug/Doctor 用)。
### NBFinalActionRunningQ[] → Boolean
Running 状態の final action があるか返す。
### $NBFinalActionAsyncActiveFunction
型: 関数|Automatic, 初期値: Automatic
AsyncActive 判定用コールバック。Automatic のとき ClaudeRuntime がロード済みなら ClaudeRuntimeAsyncActiveQ を使用、未ロードなら False。NBAccess 単体テストでは関数を差し替えて queue 基盤を独立検証できる。

## Staging / Isolation / ToolCallPermit
書き込みステージング境界・実行分離強度・ツール呼び出し単位の一時許可を扱う API(session episode spec §16.2/§16.3/§13.2)。既存の AllowedDirectories ベースの検査(NBCheckFileWrite 等)とは独立に加算される。パス正規化は ExpandFileName ベース(相対パス/".." を解決、symlink・junction の実体解決は未対応)。
### NBAccess`NBCheckStagingWrite[path, accessSpec] → Association
path が accessSpec の "WritableStagingRoot" 配下にある場合のみ Permit を返す。"FinalTargetRefs" 配下(staging 内でも直接書き込み禁止)・staging 外は Deny。fail-closed。
→ `<|"Decision" -> "Permit"|"Deny", "Reason", "Path"|>`
### NBAccess`NBIsolationRank[level] → Integer
IsolationLevel の強度を返す: CooperativeKernel=0 < WorkspaceOverlay=1 < ExternalProcess=2 < Container=3。不明値は -1。
### NBAccess`NBIsolationSatisfiedQ[required, actual] → Boolean
actual の分離強度が required 以上なら True(CooperativeKernel は hard isolation 必須タスクには選ばれない)。不明値は fail-closed で False。
### NBAccess`NBGrantToolCallPermit[toolCallId, opts] → Association
指定 ToolCallId 一件だけを解禁する one-shot permit を登録する。
→ `<|"Status" -> "Granted", "ToolCallId" -> toolCallId|>`
Options: "ExpiresInSeconds" -> 300, "EffectClasses" -> All, "GrantedBy" -> "user"
### NBAccess`NBToolCallPermitValidQ[toolCallId] → Boolean
未消費・未期限切れの permit があれば True。
### NBAccess`NBConsumeToolCallPermit[toolCallId] → Boolean
permit を一度だけ消費して True を返す。無い/消費済み/期限切れは False(one-shot)。
### NBAccess`NBToolCallPermits[] → Association
permit registry 全体を返す(検査用)。
### NBAccess`NBToolCallPermitReset[]
permit registry をクリアする(テスト用)。

## カテゴリ管理
### $NBAllowedHeadsByCategory
型: Association(`<|カテゴリ名 -> {head, ...}, ...|>`)
カテゴリ別の許可 head リスト。初期カテゴリ: "NBAccess_ReadOnly", "Control", "Arithmetic", "DataOps", "StringOps", "TypeChecks", "KernelRead", "Formatting", "NotebookData"。NBRegisterAllowedHeads の追加先として "Registered" カテゴリも使われる。"NBAccess_ReadOnly" には NBImport も含まれる。
### $NBDisabledCategories
型: Association, 初期値: `<||>`
無効化されたカテゴリの追跡テーブル。NBDisableCategory/NBEnableCategory が更新する。
### NBEnableCategory[cat]
カテゴリを有効化する。
### NBDisableCategory[cat]
カテゴリを無効化する。
### NBCategoryEnabled[cat] → Boolean
カテゴリが有効か返す。

## カレンダーアクセス (iCal/ICS)
アクセスレベルでフィールドを段階的に開示する読み取り専用カレンダー API。純粋パーサと決定論的な RRULE 展開により、旧 NotebookExtensions`calendardata の再帰展開バグ(単発オフセット展開・INTERVAL無視・月演算の近似・DAILY/COUNT/BYDAY/EXDATE未対応)を修正する。
### NBCalendarEvents[from, to, opts] → List
所有者の iCal/ICS カレンダーを読み、[from, to) と重なるイベント発生を Start 順の Association リストで返す。RRULE(FREQ DAILY/WEEKLY/MONTHLY/YEARLY, INTERVAL, UNTIL, COUNT, BYDAY(序数付き含む), BYMONTHDAY(負数含む), EXDATE, RECURRENCE-ID 差し替え・キャンセル)を正しく展開する(内部安全上限: 最大展開発生数1000件・最大期間4000周期)。返却フィールドはアクセスレベル(PrivacySpec、既定 $NBPrivacySpec)で段階的に変化する: 0.5以上=空き時間+識別メタデータのみ(Start/End/AllDay/Busy/Mandatory/Recurring/UIDDigest + EventId/OriginalStart/SemanticDigest/ObservedRevision)、0.7以上=Summary/Categories/Status を追加、1.0=Description/Location/UID を含む全フィールド。0.5未満は内容を一切含まない空き時間スロット(Start/End/AllDay/Busy + R0b識別フィールドのみ)に縮退する(クラウドLLMでもスケジューリングの最低限の基盤として空き/埋まりだけは分かる)。ただし PublicPatterns にマッチするイベント、または $NBCalendarPublicRecurring が True で当該イベントが繰り返しの場合は、アクセスレベルに関わらず 0.7 相当(Summary/Categories/Status)まで開示される(Description/Location/UID などの完全開示にはならない)。各イベントには実際に開示された内容に対応する "PrivacyLevel" が付与される(全フィールド開示=1.0、Public 開示=0.0、それ以外は level に応じ 0.7/0.5/0.4)。`Failure["NBCalendarAccessDenied"]` は無効な PrivacySpec を渡した場合のみ発生する。R0b 識別/リビジョンフィールド(全レベルで返る、すべて opaque): "EventId" = $NBCalendarIdentityKeyRef による HMAC鍵付き安定ID(同一イベントの全出現で共通、未鍵設定時は "unkeyed:<digest>")、"OriginalStart" = 出現の系列上の元スロット(override は RECURRENCE-ID、MOVEDされた開始時刻は Start にのみ現れる)、"SemanticDigest" = 挙動に関わるフィールド(OriginalStart/実効Start・End/Status/Busy/AllDay)のダイジェスト、"ObservedRevision" = SEQUENCE/DTSTAMP のダイジェスト(観測用のみ、DTSTAMPのみの変更では SemanticDigest は変わらない)。
Options: PrivacySpec -> Automatic ($NBPrivacySpec)、"Source" -> Automatic (SystemCredential[$NBCalendarCredentialName]、または明示的な .ics パス/http(s) URL)、"ICSText" -> Missing["None"] (テスト用の生ICSテキスト直接注入、Source を無視)、"MandatoryPatterns" -> Automatic ($NBCalendarMandatoryPatterns、Summary/Categories/Description に大小無視でマッチし Mandatory フラグを立てる)、"PublicPatterns" -> Automatic ($NBCalendarPublicPatterns と組み込み $NBCalendarPublicDefaultPatterns の和集合、呼び出し単位で上書き可能)、"MaxEvents" -> 500、"Refresh" -> False (パースキャッシュを無視)、"Wrap" -> False (True で `<|"Events"->{...}, "ObservedAtUTC", "Count", "Truncated", "Completeness"(MaxEvents 切り詰め時 <1), "IdentityKeyed"|>` を返す)
### NBCalendarFreeBusy[from, to, opts] → List
[from, to) の忙しいブロックを(重複するもの同士を統合して)`{<|"Start", "End", "Mandatory", "Count"|>, ...}` で返す。TRANSP:TRANSPARENT のイベントは除外。内容非公開(メタデータのみ)なので AccessLevel 0.5 から利用可。
Options: PrivacySpec -> Automatic、"Source" -> Automatic、"ICSText" -> Missing["None"]、"MandatoryPatterns" -> Automatic、"Refresh" -> False
### NBCalendarBusyQ[t, opts] → Boolean
時刻 t が忙しいカレンダーブロック内(会議進行中)かを返す。"Detailed" -> True で `<|"Busy", "Mandatory", "Block"|>` を返す。ソース取得不可時は Failure ではなく False を返す(通知ゲートは fail-open で「非busy」扱い)。
Options: PrivacySpec -> Automatic、"Source" -> Automatic、"ICSText" -> Missing["None"]、"MandatoryPatterns" -> Automatic、"Refresh" -> False、"Detailed" -> False
### NBICSParseEvents[icsText] → List
生 iCal/ICS テキストをイベント Association リストへパースする(UID/Summary/Description/Location/Status/Categories/Busy/Start/End/AllDay/RRule/ExDates/RecurrenceId)。純粋パーサ(認証情報・ネットワーク・アクセス制御を一切扱わない)。壊れた VEVENT ブロックはスキップする。folded line・TEXT エスケープ・TZID/UTC/floating 日時・VALUE=DATE(終日)・DURATION に対応。
### NBICSEventOccurrences[event, from, to] → List
NBICSParseEvents で得た1イベントを [from, to) の出現に展開する(NBCalendarEvents と同じ RRULE/EXDATE 規則を適用する純粋関数)。各出現は Start/End と "Recurring" -> True|False を持つ Association。
### $NBCalendarMandatoryPatterns
型: List(String), 初期値: `{}`
イベントを出席必須とみなす文字列パターン(Summary/Categories/Description に大小無視でマッチ)。所有者が実行時に設定する。導出される Mandatory フラグは全アクセスレベルで露出する。
### $NBCalendarPublicPatterns
型: List(String), 初期値: `{}`
所有者が設定する「このイベントは公開情報」とみなす文字列パターン(Summary/Categories/Description に大小無視でマッチ、例: 授業名)。組み込みの $NBCalendarPublicDefaultPatterns と常に和集合される。マッチしたイベントはどのアクセスレベルでも Summary/Categories/Status(0.7 相当)が開示される。NBCalendarEvents の "PublicPatterns" オプションで呼び出し単位に上書き可能。
### $NBCalendarPublicDefaultPatterns
型: List(String), 初期値: `{"学会", "研究会", "集会", "勉強会", "シンポジウム", "セミナー", "講演", "ワークショップ", "オープンキャンパス", "公開講座", "conference", "symposium", "workshop", "seminar", "lecture", "colloquium"}`
本質的に公開性が高いイベント種別を表す組み込みパターン。常に $NBCalendarPublicPatterns と和集合される。{} に設定すると組み込みパターンを無効化できる。
### $NBCalendarPublicRecurring
型: Boolean, 初期値: False
True の場合、繰り返し(RRULE)イベントを公開扱いにしどのアクセスレベルでも Summary 等を開示する。大学の授業は繰り返しで時間割も公開されているため、そうした所有者向けのオプトイン。繰り返しの内部会議等を隠したい場合は False のままにする。
### $NBCalendarCacheSeconds
型: Number, 初期値: 300
NBCalendarEvents が読むカレンダーソースのインメモリパースキャッシュ TTL(秒)。
### $NBCalendarCredentialName
型: String, 初期値: `"ics-calendar"`
ICS カレンダーの場所(ファイルパスまたは URL)を保持する SystemCredential のキー名。
### $NBCalendarIdentityKeyRef
型: String|Missing["None"], 初期値: `Missing["None"]`
各イベントの opaque で安定な "EventId" を導出する HMAC 鍵を保持する SystemCredential のキー名(署名/MAC鍵とは別に保つ)。EventId は AccessLevel 0.5 のような低い呼び出しでも(生UIDを晒さず)安定した識別を得られるよう全レベルで返る。未設定時は EventId が非鍵付きの "unkeyed:<digest>" 形式に劣化し、NBCalendarEvents の "Wrap"->True では "IdentityKeyed"->False として報告される。鍵をローテーションすると埋め込み KeyId が変わるため、保存済み EventId マッピングは移行が必要。

## $onWork タスクメタデータ
$onWork ノートブックのタスクメタデータを、本文・出力を一切評価せずに読み取る API(routine spec 3.3 / P1-2 / AC-013、実装は ReleaseHold を含まない静的抽出、AC-033)。
### NBOnWorkTaskSafeExtract[held] → Association
$onWork ノートブックのタスクメタデータを HELD 式(メタデータ Association を包む HoldComplete[...] または Hold[...]、あるいはその先頭要素がそれであるリスト)から一切評価せずに抽出する。ホワイトリストの文字列キー(Title/Status/Deadline/NextReview/EventDate/Keywords/Effort/Movable/DependsOn/TaskId/MailRecordId)かつリテラル値(String/Integer/Real/True/False/DateObject[{ints..},(粒度)]/Quantity[num,unit]/文字列のリスト)のみを保持し、それ以外のキー・値は破棄する。副作用式・Notebook boxes・巨大な式・UpValue シンボルは決して評価しない。
### NBOnWorkTasks[opts] → List
$onWork の .nb ファイルを列挙し、NBOnWorkTaskSafeExtract 経由で読んだメタデータのみからアクセスレベル別に射影したタスクレコードを返す(本文/出力はどのレベルでも読まない)。各レコードは "Due"/"DueKind"(Deadline 優先、無ければ NextReview。NextReview が Quantity の場合は ModificationDate + オフセットとして解決、NotebookExtensions と同一挙動)に加え、"DeadlineDue"/"ReviewDue" として Deadline 由来・NextReview 由来の日付を独立に保持する(両方無ければ Missing["None"]。締切が先でもレビューが明日なら見落とさないための冗長化)。"State" は Status 由来の Done/Pass/Keep、無ければ Open。アクセスレベル別フィールド: 0.5=Due/DueKind/DeadlineDue/ReviewDue/State/FileDigest/ModificationDate、0.7 は Title/Keywords/TaskId/Effort/Movable/DependsOn を追加、1.0 は Path を追加。ただしノート自身が宣言した PrivacyLevel(CloudPublishable/NBFileSpec 由来、既定 1.0)が呼び出しレベル以下なら、そのレベル未満でも当該ノートは全フィールド(Title/Path 含む)がそのまま開示される(Public 宣言ノートは 0.5/0.7 でも Title/Path が見えアジェンダ表示が機能する)。AccessLevel 0.5 未満は一律 Failure にはならず、宣言 PrivacyLevel が呼び出しレベル以下のノートだけが残りそれ以外は除外される。各レコードには実際の開示に対応する "PrivacyLevel" が付与される。無効な PrivacySpec のみ `Failure["NBOnWorkAccessDenied"]` を返す。
Options: "Directory" -> Automatic (Global`$onWork), "ModifiedWithinDays" -> Automatic (全件), "IncludeDone" -> False (Status Done/Pass を除外), PrivacySpec -> Automatic, "MaxFiles" -> 2000, "Files" -> Automatic (テスト用シーム: `{<|"Path"->_, "Held"->HoldComplete[...], ("ModificationDate"->_), ("PrivacyLevel"->_)|>, ...}` でファイルシステムを迂回)
読み取り不能または安全パース失敗のファイルは "State"->"Unknown", "ParseFailed"->True のレコードになりスキャン全体は中断しない。
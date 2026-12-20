## 目次

1. [グローバル設定](#グローバル設定)
2. [セル情報の取得](#セル情報の取得)
3. [セル内容の読み取り](#セル内容の読み取り)
4. [プライバシー制御](#プライバシー制御)
5. [機密マーク管理](#機密マーク管理)
6. [セル内容分析](#セル内容分析)
7. [依存グラフ](#依存グラフ)
8. [書き込み](#書き込み)
9. [TaggingRules の概要と NBAccess での利用](#taggingrules-の概要と-nbaccess-での利用)
10. [ノートブック TaggingRules API](#ノートブック-taggingrules-api)
11. [履歴データベース](#履歴データベース)
12. [Job 管理](#job-管理)
13. [カレンダーアクセス (iCal/ICS)](#カレンダーアクセス-ical-ics)
14. [$onWork タスクメタデータ](#onwork-タスクメタデータ)
15. [NBImport（LLM 生成コード向け仲介 Import）](#nbimportllm-生成コード向け仲介-import)
16. [API キー](#api-キー)
    - [クラウド LLM API キー](#クラウド-llm-api-キー)
    - [ローカル LLM API キー (LM Studio 等)](#ローカル-llm-api-キー-lm-studio-等)
17. [暗号鍵ストア (NBAccess_crypto)](#暗号鍵ストア-nbaccess_crypto)
18. [フォールバックモデル / プロバイダーアクセスレベル](#フォールバックモデル--プロバイダーアクセスレベル)
19. [ノートブックモデル選択と信頼ローカルサーバー管理](#ノートブックモデル選択と信頼ローカルサーバー管理)
20. [SourceVault との統合とパス参照 API](#sourcevault-との統合とパス参照-api)
21. [その他のユーティリティ](#その他のユーティリティ)
22. [クラウド公開宣言とノートブックキャッシュ修復](#クラウド公開宣言とノートブックキャッシュ修復)
23. [[実験的] ノートブックファイルのセル操作](#実験的-ノートブックファイルのセル操作)
24. [ClaudeRuntime との統合](#clauderuntime-との統合)
25. [ClaudeTestKit との連携](#claudetestkit-との連携)
26. [後方互換性](#後方互換性)

---

## グローバル設定

### $NBPrivacySpec

デフォルトの PrivacySpec です。初期値は `<|"AccessLevel" -> 0.5|>` (クラウド LLM 安全) です。

```mathematica
(* ローカル LLM 環境で全データにアクセスする場合 *)
$NBPrivacySpec = <|"AccessLevel" -> 1.0|>
```

### $NBConfidentialSymbols

機密変数名とプライバシーレベルのテーブルです。[claudecode](https://github.com/transreal/claudecode) パッケージが自動的に更新します。

### $NBSendDataSchema

秘密依存データのスキーマ情報（データ型・サイズ・キー名等）をクラウド LLM に送信するかどうかを制御するフラグです。初期値は `True` です。

- **True（デフォルト）**: 秘密依存 Output であっても、データ型・サイズ・キー名等のスキーマ情報のみを LLM に送信します。値そのものは含まれません。
- **False**: 秘密依存 Output のスキーマ情報を一切送信しません。

非秘密 Output は常にスマート要約付きで送信されます。

```mathematica
(* スキーマ情報の送信を無効化する場合 *)
$NBSendDataSchema = False
```

### $NBVerbose

NBAccess パッケージの詳細ログ出力を制御するフラグです。

- **False（デフォルト）**: 重大エラー以外の NBAccess ログを抑制します。
- **True**: NBAccess 内部の詳細ログを Messages に出力します。

```mathematica
(* 詳細ログを有効化する場合 *)
$NBVerbose = True
```

### $NBRedactedResultMaxLength

`NBRedactExecutionResult` / `NBReleaseResult` が返す RedactedResult（実行検証結果として LLM に戻される評価結果本文）の最大文字数です。初期値は `6000`（旧既定は `500`）です。

Summary フィールドは従来どおり 200 字に制限されますが、文字列型の実行結果はこれまで一律 `Short[raw, 10]`（約10行）で省略されていたため、`SlideGraphSectionText` / `SlideNotebookText` のような長文を読み取る道具の結果が毎回途中で切れてしまい、エージェントが本文を最後まで読めずに迷走する（KG 推敲作業等での）問題がありました。この変更以降、**文字列**の結果は `Short` で省略せず、`$NBRedactedResultMaxLength` の文字数に達するまではそのまま返されます（文字列以外の結果は従来どおりの整形が適用されます）。長文を読む道具の1ページの分量は、この長さ以下に収めるようにしてください。

```mathematica
(* 既定の 6000 字より小さく制限したい場合 *)
$NBRedactedResultMaxLength = 3000;

(* 型・値が不正な場合は自動的に既定 6000 にフォールバックする *)
$NBRedactedResultMaxLength = -1;  (* -> 内部的に 6000 として扱われる *)
```

`Options[NBRedactExecutionResult] = {"MaxSummaryLength" -> Automatic}` の `Automatic` は、この `$NBRedactedResultMaxLength` の値に解決されます（旧デフォルトはハードコードされた `500` でした）。

### $NBAutoEvalProhibitedPatterns

`NBEvaluatePreviousCell` で自動実行をブロックするパターンのリストです。RegularExpression または StringExpression のリストを指定します。セル内容がいずれかのパターンにマッチする場合、評価をスキップして警告を表示します。[claudecode](https://github.com/transreal/claudecode) パッケージがロード時にパターンを登録します。デフォルトは空リストです。

```mathematica
(* 特定パターンを含むセルの自動評価を禁止する場合 *)
AppendTo[$NBAutoEvalProhibitedPatterns, RegularExpression["危険なパターン"]]
```

### $NBSeparationIgnoreList

分離検査で無視するパッケージ名のリストです。NBAccess と [NotebookExtensions](https://github.com/transreal/NotebookExtensions) はデフォルトで登録されています。

```mathematica
AppendTo[$NBSeparationIgnoreList, "MyPackage"]
```

### $NBConfidentialCellOpts / $NBDependentCellOpts

機密マーク・依存機密マークのセル表示オプションです。`NBMarkCellConfidential` および `NBMarkCellDependent` が内部で使用します。

- `$NBConfidentialCellOpts`: 赤背景 + WarningSign（直接機密セル用）
- `$NBDependentCellOpts`: 橙背景 + LockIcon（依存機密セル用）

---

## セル情報の取得

### NBCellCount

ノートブックの全セル数を返します。

```mathematica
NBCellCount[nb]
(* 例: 42 *)
```

### NBCurrentCellIndex

EvaluationCell のセルインデックスを返します。見つからない場合は 0 です。

```mathematica
NBCurrentCellIndex[nb]
```

### NBSelectedCellIndices

選択中セルのインデックスリストを返します。セルブラケット選択がない場合は、カーソル位置のセルにフォールバックします。

```mathematica
NBSelectedCellIndices[nb]
(* 例: {3, 4, 5} *)
```

### NBCellIndicesByTag

指定 CellTags を持つセルのインデックスリストを返します。

```mathematica
NBCellIndicesByTag[nb, "myTag"]
```

### NBCellIndicesByStyle

指定スタイルのセルインデックスリストを返します。複数スタイルも指定可能です。

```mathematica
NBCellIndicesByStyle[nb, "Input"]
NBCellIndicesByStyle[nb, {"Input", "Code"}]
```

### NBCellStyle / NBCellLabel

セルのスタイルまたはラベルを返します。CellStyle がリスト形式の場合も文字列に正規化されます。

```mathematica
NBCellStyle[nb, 3]       (* 例: "Input" *)
NBCellLabel[nb, 3]       (* 例: "In[3]:=" *)
```

### NBCellSetStyle

セルのスタイルを変更します。Cell 式の第2引数を書き換え、TaggingRules 等の他の属性は保持されます。`SetOptions[cell, CellStyle -> ...]` ではセルスタイルは変わらないため、Cell 式全体を読み書きする実装になっています。

```mathematica
NBCellSetStyle[nb, 3, "Input"]
NBCellSetStyle[nb, 5, "Text"]
```

### NBResolveCell

セルインデックスに対応する CellObject を返します。外部パッケージが低レベルのセル参照を必要とする場合に使用します。指定インデックスが無効な場合は `$Failed` を返します。

```mathematica
NBResolveCell[nb, 3]
(* 例: CellObject[...] *)
```

### NBSelectCell

セルブラケットを選択状態にします。パレット操作後のセル選択復元に使用します。

```mathematica
NBSelectCell[nb, 3]
```

### NBDeleteCellsByTag

指定 CellTags を持つセルをすべて削除します。

```mathematica
NBDeleteCellsByTag[nb, "myTag"]
```

通知セル（"claudecode-notice" タグ）の一括削除や、ジョブスロットセルのクリーンアップに使用します。

### NBMoveAfterCell

指定セルの後ろにカーソルを移動します。

```mathematica
NBMoveAfterCell[nb, cellIdx]
```

コード挿入後のカーソル位置制御や、アンカーセル直後への移動に使用します。

---

## セル内容の読み取り

### NBCellRead

NotebookRead で Cell 式を返します。

```mathematica
NBCellRead[nb, 5]
```

### NBCellReadInputText

FrontEnd の `ExportPacket` 経由で InputText 形式のテキストを取得します。この方式は 2D 表示（Sum、Integral 等の数式表記）も正しくテキスト変換できるため、`NBCellToText` より信頼性が高い場合があります。失敗時は `NBCellExprToText` にフォールバックします。

```mathematica
NBCellReadInputText[nb, 5]
(* 例: "Plot[Sin[x], {x, 0, 2Pi}]" *)
```

なお、`NBCellRead[nb, 3]` のような「セル参照式」が LLM 生成コード内で検出された場合は、参照セル番号のリスト（例: `{3}`）が自動抽出され、実行検証 API（後述）の `ReadCells` フィールドに反映されます。

### NBCellExprToText

NotebookRead の結果 (Cell 式) からテキストを抽出します。

```mathematica
cell = NBCellRead[nb, 5];
NBCellExprToText[cell]
```

### NBCellToText

セルのテキスト内容を直接返します。Cases ベースの文字列トークン収集を行いますが、特殊な BoxData 形式では空文字列を返す場合があります。より堅牢なテキスト取得が必要な場合は `NBCellReadInputText` を使用してください。

```mathematica
NBCellToText[nb, 3]
```

### NBCellGetText

複数の取得経路を組み合わせ、堅牢にセルテキストを取得するヘルパーです。

取得順序は次のとおりです。

1. **セル内容が単純な文字列の場合**（`Cell["...", style, ...]` の形で、内容が空白のみでない場合）は、その文字列をそのまま返します。
2. **TextData のセル**（太字などの書式やインライン数式を含むセル）は、文字列の部分を実文字のまま返し、インライン数式の部分だけ InputText にします（2026-11-05）。制御文字や私用領域の文字（`\[Rule]` など）は、従来の InputText と同じく名前の綴りで返します。
3. 上記以外は、FrontEnd の InputText 取得 → `NBCellToText` → `NBCellExprToText` の順でフォールバックします。
4. 最終的にテキストが取得できなければ空文字列を返します。

1 を先頭に置いているのは、FrontEnd の InputText 形式が名前付き文字（`≥` `≤` `≠` `×` や曲がった引用符など）を ASCII（`>=` `<=` `!=` `*` `'` `"`）へ不可逆に変換してしまうためです。Text セルのように内容が文字列そのものであるセルでは、格納されている文字列が忠実なテキストであり、これを優先することで元の記号が失われません。文字列以外の内容（BoxData 等）は従来どおりの順序で処理されます。

```mathematica
NBCellGetText[nb, 3]
(* Text セルの "x ≥ 1" は "x ≥ 1" のまま返る（InputText 経由の "x >= 1" にはならない） *)
```

### iCellToInputText

CellObject から FrontEnd`ExportPacket 経由で InputText 形式のテキストを取得する内部ユーティリティです。失敗時は `NBCellExprToText` にフォールバックします。`NBCellReadInputText` がセルインデックスを受け取るのに対し、こちらは CellObject を直接受け取ります。

```mathematica
NBAccess`iCellToInputText[cellObject]
```

### NBCellHasImage

Cell 式が画像（RasterBox / GraphicsBox）を含むか判定します。

```mathematica
NBCellHasImage[NBCellRead[nb, 7]]
(* 例: True *)
```

`$Failed` や空リスト `{}` に対しては `False` を返します。

### NBCellRasterize

セルをラスタライズしてファイルに保存します。デフォルト解像度は 144 DPI です。

```mathematica
NBCellRasterize[nb, 5, "output.png"]
```

---

## プライバシー制御

### NBCellPrivacyLevel

セルのプライバシーレベル (0.0〜1.0) を返します。

```mathematica
NBCellPrivacyLevel[nb, 3]
(* 0.0: 非秘密, 0.75: 依存秘密, 1.0: 秘密 *)
```

判定ロジックは以下の優先順で適用されます。

1. 機密タグが `False`（明示的に非秘密）→ 0.0
2. `dependent` タグが `True` → 0.75
3. 機密タグが `True` → 1.0
4. 機密変数を参照している → 1.0
5. いずれにも該当しない → 0.0

### NBIsAccessible

セルが指定の PrivacySpec でアクセス可能か判定します。

```mathematica
NBIsAccessible[nb, 3, PrivacySpec -> <|"AccessLevel" -> 0.5|>]
```

### NBFilterCellIndices

セルインデックスリストを PrivacySpec でフィルタリングします。

```mathematica
NBFilterCellIndices[nb, {1, 2, 3, 4}, PrivacySpec -> <|"AccessLevel" -> 0.5|>]
(* 例: {1, 3} — アクセス可能なセルのみ *)
```

### NBGetCells

全セルインデックスを PrivacySpec フィルタリング付きで返します。

```mathematica
NBGetCells[nb, PrivacySpec -> <|"AccessLevel" -> 0.5|>]
```

### NBGetContext

指定インデックス以降のセルから LLM プロンプト用コンテキスト文字列を構築します。

```mathematica
NBGetContext[nb, 5, PrivacySpec -> <|"AccessLevel" -> 0.5|>]
```

#### プライバシーフィルタリングとスマート出力要約

NBGetContext は、機密情報の漏洩を防ぎつつ LLM に有用なコンテキストを提供するために、**入力セルのプライバシーフィルタリング**と**出力セルのスマート要約**を実行します。

**第1段階: セルレベルの完全除外（Input セル）**

各 Input セルのプライバシーレベル (`NBCellPrivacyLevel`) を PrivacySpec の AccessLevel と比較し、アクセス不可のセル（機密マーク済み・直接機密変数を代入するセル等）はセル内容を一切出力せず、`(* [機密セル: 非表示] *)` というプレースホルダに置換します。対応する Output セルも同時に抑制されます。

```
In[3]:= (* [機密セル: 非表示] *)
```

**第2段階: 変数名レベルのリダクション（Input セル）**

第1段階を通過したセル（プライバシーレベルがアクセスレベル以下のセル）に対して、`$NBConfidentialSymbols` に登録されている機密変数名が行内に含まれていないかを走査します。機密変数名が検出された行は以下のようにリダクションされます。

- 代入式（`変数名 = ...`）の場合: 左辺の変数名のみ残し、右辺を `(* [機密変数に依存: 値は非表示] *)` に置換します。
- それ以外の行: `(* [機密変数を含む行: 非表示] *)` に置換します。

リダクションが発生したセルに対応する Output セルも抑制されます。

**第3段階: Output のスマート要約**

全 Output セルに対して、プライバシーレベルと抑制状態に基づいて3種類の処理を適用します。

1. **非秘密かつ非抑制の Output**: スマート要約付きでコンテキストに含めます。
   - 短い出力（200文字以下）はそのまま含めます。
   - 長い出力はデータ構造情報（型・サイズ・キー名等）と先頭100文字のプレビューを要約として生成します。

2. **秘密依存の Output**（`$NBSendDataSchema = True` の場合）: 値を一切含まず、スキーマ情報（データ型・サイズ・キー名等）のみを送信します。

3. **それ以外の Output**（抑制済み、または `$NBSendDataSchema = False` の秘密依存 Output）: 完全にスキップされます。

スマート要約で検出されるデータ構造の種類:

| データ構造 | 要約例 |
|---|---|
| Association | `Association, 5 keys: {name, age, ...}` |
| Dataset | `Dataset, columns: {col1, col2, ...}` |
| ネストリスト/行列 | `NestedList/Matrix, ~10 rows` |
| リスト | `List, ~42 elements` |
| SparseArray | `SparseArray` |
| NumericArray | `NumericArray` |
| Graphics/Image | `Graphics/Image` |
| その他 | `1234 chars` |

```mathematica
(* 非秘密 Output のスマート要約例 *)
Out[5]= (* Association, 3 keys: {name, age, city} *) <|"name" -> "Alice", "age" -> 30, ... …

(* 秘密依存 Output のスキーマ情報例 *)
Out[8]= (* [機密依存データ: Dataset, columns: {revenue, profit, cost}] *)
```

**Message の処理**

Message セル（エラーメッセージ）は afterIdx 以降のもののみがコンテキストに含まれます。PrivacySpec によるフィルタリングも適用されます。対象スタイルは `"Message"` および `"MSG"` です。

この方式により、直接機密なセルは完全に隠蔽され、間接的に機密変数を参照するセルはコードの構造を保ちつつ値のみが隠蔽されます。さらに、Output セルにはスマート要約が適用されるため、LLM に必要な構造情報を効率的に提供できます。

---

## 機密マーク管理

### NBGetConfidentialTag / NBSetConfidentialTag

セルの機密タグを取得・設定します。

```mathematica
NBGetConfidentialTag[nb, 3]          (* True / False / Missing[] *)
NBSetConfidentialTag[nb, 3, True]
```

### NBMarkCellConfidential

セルに機密マーク（赤背景 + WarningSign）を付けます。TaggingRules に `"confidential" -> True` を設定し、`$NBConfidentialCellOpts` のスタイルを適用します。

第3引数として PrivacyLevel 数値（0.0〜1.0）を任意に指定でき、セルの PrivacyLevel を直接書き換えることもできます。`level > 0.5` の場合は赤背景マークが付与され、`level <= 0.5` の場合はマークが解除されます。

```mathematica
(* デフォルト: PrivacyLevel 1.0 として機密マークを付与 *)
NBMarkCellConfidential[nb, 3]

(* 任意の PrivacyLevel を指定する場合 *)
NBMarkCellConfidential[nb, 3, 0.8]
```

`NBMarkCellConfidential` は `$NBApprovalHeads` に登録されており、ClaudeRuntime 経由で LLM が実行する場合は人間の承認ゲートが起動します。直接 Mathematica から呼び出す場合は通常どおり評価されます。

### NBSetSnapshotPrivacyLevel

SourceVault snapshot の PrivacyLevel を直接書き換えます。snapshot の PrivacyLevel は通常、各セルの判定結果から自動導出されますが、人間が明示的に上書きしたい場合に使用します。

```mathematica
NBSetSnapshotPrivacyLevel["snapshot-abc123", 1.0]
```

`SourceVault` パッケージがロードされている必要があります。`NBSetSnapshotPrivacyLevel` も `$NBApprovalHeads` に登録されており、LLM 経由で呼び出した場合は人間の承認が要求されます。

### NBInsertArtifactCell

SourceVault artifact URI の内容を解決し、メディア種別に応じたセルとしてノートブックへ挿入します。

```mathematica
(* EvaluationNotebook[] へ挿入 *)
NBInsertArtifactCell["sv://artifact/abc123"]

(* 対象ノートブックを明示する場合 *)
NBInsertArtifactCell[nb, "sv://artifact/abc123"]

(* ハッシュ URI 形式 *)
NBInsertArtifactCell["sv://hash/sha256/deadbeef..."]

(* オプション指定 *)
NBInsertArtifactCell[nb, uri,
  "VideoCell" -> True,      (* True で Video[file] セル、既定はファイルリンク *)
  "MaxImageSize" -> 800,    (* 表示上の最大幅 px。None で原寸 *)
  "Materialize" -> Automatic
]
```

サポートする URI 形式:
- `sv://artifact/<id>` — artifact ID による参照
- `sv://hash/sha256/<hex>` — コンテンツハッシュによる参照

メディア種別ごとの挿入形式:

| MediaKind | 挿入形式 |
|---|---|
| Image | 画像セル |
| Video | Video[file] セルまたはファイルリンク（VideoCell オプション依存） |
| Binary | ファイルリンクセル |
| Text | 本文テキストセル |

セルには artifact の PrivacyLevel が必ず TaggingRules (`claudecode/privacyLevel`, `claudecode/confidential`) として焼き込まれます。`level > 0.5` の場合は `$NBConfidentialCellOpts` の機密マーク（赤背景 + 警告 dingbat）付きで出力されます。

内容解決は `SourceVault``SourceVaultResolveArtifactContent`（sanctioned reader）に委譲します。SourceVault が未ロードの場合はエラーを返します。生データを裸で返す API ではなく、実体化は常に privacy marking と一体であり、SourceVault のガードを剥がしません。

返り値:

```mathematica
<|
  "Status"       -> "Ok" | "Error",
  "URI"          -> "sv://artifact/...",
  "MediaKind"    -> "Image" | "Video" | "Binary" | "Text",
  "PrivacyLevel" -> 0.0 | 1.0,
  "Marked"       -> True | False
|>
```

### NBMarkCellDependent

セルに依存機密マーク（橙背景 + LockIcon）を付けます。機密変数に間接依存するセルに使用します。TaggingRules に `"confidential" -> True` と `"dependent" -> True` の両方を設定し、`$NBDependentCellOpts` のスタイルを適用します。

```mathematica
NBMarkCellDependent[nb, 7]
```

### NBUnmarkCell

セルの機密マーク（視覚・タグ）をすべて解除します。`"confidential"` タグを `False` に設定し、`"dependent"` タグを削除し、セルのスタイル（背景色・枠・アイコン）を `Inherited` にリセットします。

```mathematica
NBUnmarkCell[nb, 3]
```

---

## セル内容分析

### NBCellUsesConfidentialSymbol

セルが機密変数を参照しているか返します。`$NBConfidentialSymbols` に登録された変数名がセル内容に含まれているかを単語境界ベースの正規表現で判定します。

```mathematica
NBCellUsesConfidentialSymbol[nb, 5]
```

### NBCellExtractVarNames

セル内容から Set/SetDelayed の LHS 変数名を抽出します。InputText 形式でテキストを取得し、`変数名 =` または `変数名 :=` のパターンを検出します。予約語（`If`, `Module` 等）は除外されます。

```mathematica
NBCellExtractVarNames[nb, 3]
(* 例: {"x", "y"} *)
```

### NBCellExtractAssignedNames

セル内容から `Confidential[]` 内の代入先変数名を抽出します。`変数名 = Confidential[...]` および `Confidential[変数名 = ...]` の両パターンを検出します。

```mathematica
NBCellExtractAssignedNames[nb, 3]
```

### NBExtractAssignments

テキストから代入先変数名と右辺の依存変数を抽出します。文字列リテラル内の識別子は除外されます。`Confidential[...]` ラッパーは自動的に除去して内部の代入を検出します。

```mathematica
NBExtractAssignments["x = 1; y := f[x]"]
(* {{" x", {}}, {"y", {"f", "x"}}} *)
```

### NBShouldExcludeFromPrompt

セルがプロンプトから除外すべきかを返します。機密タグが `True` の場合、または機密変数を参照している場合に `True` を返します。機密タグが明示的に `False` の場合は常に `False` を返します。

```mathematica
NBShouldExcludeFromPrompt[nb, 3]
```

### NBIsClaudeFunctionCell

セルが Claude 関数呼び出しセル（`ClaudeQuery`, `ClaudeEval`, `ContinueEval`, `ClaudeMath`, `ClaudeSpec`, `ClaudeExtractCode`, `ClaudeExtractAllCode`）かを判定します。

```mathematica
NBIsClaudeFunctionCell[nb, 3]
```

---

## 依存グラフ

### NBBuildVarDependencies

ノートブックの Input セルから変数依存関係グラフを構築します。通常のセル実行時にはこちらを使用します。

InputText 形式でセルテキストを取得し、代入文（`var = expr`）と関数定義（`f[x_] := body`）の両方を解析します。文字列リテラル内の識別子は除外されます。セル番号から `Out$n` 仮想変数も自動生成されます。

```mathematica
NBBuildVarDependencies[nb]
(* <|"y" -> {"x"}, "z" -> {"x", "y"}|> *)
```

### NBBuildGlobalVarDependencies

`Notebooks[]` 全体の Input/Code セルを走査し、統合された変数依存関係グラフを構築して返します。ClaudeQuery/ClaudeEval/ContinueEval の直前の精密チェックで使用します。

通常のセル実行時は軽量版の `NBBuildVarDependencies[nb]` を使用してください。

```mathematica
NBBuildGlobalVarDependencies[]
(* <|"y" -> {"x"}, "z" -> {"x", "y"}, "w" -> {"z"}|> *)
```

`NBBuildVarDependencies[nb]` が単一ノートブック内の依存関係のみを解析するのに対し、`NBBuildGlobalVarDependencies[]` は開いているすべてのノートブックを横断して解析します。これにより、あるノートブックで定義された変数を別のノートブックで参照しているケースも検出できます。

### NBUpdateGlobalVarDependencies

既存の依存グラフに新しいセルのみを追加してマージします。完全なグラフを毎回構築するコストを回避するインクリメンタル版です。

CellLabel In[x] の x が afterLine より大きいセルだけを走査し、既存の依存グラフにマージします。

```mathematica
{updatedDeps, newLastLine} = NBUpdateGlobalVarDependencies[existingDeps, afterLine]
```

返り値は `{更新された依存グラフ, 新しい最終行番号}` の形式です。この関数により、大規模なノートブックでも効率的に依存関係を追跡できます。

### NBTransitiveDependents

機密変数に直接・間接依存する全変数名を返します。依存グラフ上で固定点に達するまで反復的に依存を追跡します。

```mathematica
NBTransitiveDependents[deps, {"secretKey"}]
```

### NBScanDependentCells

依存グラフを使って機密変数に依存するセルに自動マークを適用します。事前計算済みの依存グラフを渡すオーバーロードも利用可能です。

```mathematica
(* 依存グラフを内部で計算する版 *)
NBScanDependentCells[nb, {"secretVar1", "secretVar2"}]
(* 例: 3  — 新たにマークしたセル数 *)

(* 事前計算済みの依存グラフを渡す版（二重計算を回避） *)
deps = NBBuildVarDependencies[nb];
NBScanDependentCells[nb, {"secretVar1", "secretVar2"}, deps]
```

処理は以下の2フェーズで実行されます。

1. **Phase 1: 事前クリーニング** — 全セルの `dependent` マークをリセットします。
2. **Phase 2: セル走査** — 全セルを順番に走査し、Input/Code セルの代入を解析して依存判定を行います。依存秘密と判定された Input セルの直後の Output/Print セルにもマークを適用します。直接秘密セルの Output には赤マーク、依存秘密セルの Output には橙マークが適用されます。

Claude 関数呼び出しセル（ClaudeQuery 等）は走査対象から除外されます。事前計算済みの依存グラフ `deps` を第3引数に渡すことで、同じ依存グラフを複数回計算するオーバーヘッドを回避できます。`deps` を省略した場合は内部で `NBBuildVarDependencies[nb]` が呼ばれます。

通知セル（CellTags に "claudecode-notice" が含まれるセル）は自動的にマーキング対象から除外されます。

### NBDependencyEdges

変数依存関係をエッジリストで返します。機密変数でフィルタも可能です。

```mathematica
NBDependencyEdges[nb]
NBDependencyEdges[nb, {"secretKey"}]
(* {DirectedEdge["x", "y"], ...} *)
```

機密変数リストを指定した場合は、推移的依存変数が関与するエッジのみが返されます。

### NBPlotDependencyGraph

変数依存関係グラフを可視化します。直接秘密は赤、依存秘密は橙で着色されます。

```mathematica
NBPlotDependencyGraph[nb]
NBPlotDependencyGraph[nb, PrivacySpec -> <|"AccessLevel" -> 1.0|>]
```

デフォルトの AccessLevel は 1.0（全ノード表示）です。AccessLevel を下げると、そのレベルを超えるプライバシーレベルのノードが非表示になります。エッジラベルには依存を定義するセルの `In[xx]` 番号がツールチップとして付与されます。`Out$n` 形式の仮想変数は `Out[n]` として表示されます。

グラフの表示には以下の特徴があります：

- **ノード着色**: 関数は白地に色付き縁取り、変数は塗りつぶしで表示されます。秘密は赤、依存秘密は橙、公開は青で色分けされます。
- **エッジスタイル**: ノートブック内エッジは濃い実線、クロスノートブック間エッジは薄い破線で描画されます。
- **ラベル**: 秘密・依存秘密のノードのみ変数名ラベルが表示され、公開ノードはラベルなしで表示されます。

オプション:

- `"Scope" -> "Global"`（デフォルト）: 全ノートブック統合の依存グラフを表示します。
- `"Scope" -> "Local"`: 指定ノートブックのみの依存グラフを表示します。

```mathematica
NBPlotDependencyGraph[EvaluationNotebook[], "Scope" -> "Local"]
```

### NBGetFunctionGlobalDeps

各関数が依存する大域変数を解析します。パターン変数とスコーピング局所変数（Module/Block/With/Function）は自動的に除外されます。

```mathematica
NBGetFunctionGlobalDeps[nb]
(* <|"myFunc" -> {"globalVar1", "globalVar2"}|> *)
```

### NBDebugDependencies

依存グラフのデバッグ情報を Print で出力します。以下の情報が表示されます。

- 依存グラフ（全エッジ / 機密関連エッジ）
- 変数テーブル
- 直接機密変数 / 推移的依存変数
- 関数定義の解析結果
- 全 Input セルの詳細（InputText、代入解析、依存判定）
- セル構成一覧

```mathematica
NBDebugDependencies[nb, {"secretKey"}]
```

---

## 書き込み

### NBWriteText / NBWriteCode

テキストセルまたは Input セルを書き込みます。`NBWriteCode` は FrontEnd のパーサーを使用して構文カラーリング付きの BoxData を生成します。パーサーが失敗した場合は `ToExpression` + `MakeBoxes` にフォールバックし、さらにそれも失敗した場合は平文テキストの Input セルを書き込みます。

```mathematica
NBWriteText[nb, "これは説明です", "Text"]
NBWriteCode[nb, "Plot[Sin[x], {x, 0, 2Pi}]"]
```

### NBCellWriteCode

既存セルにコードを BoxData + Input スタイルで書き込みます。FrontEnd のパーサー（FEParser）で構文カラーリング付き BoxData に変換し、Cell 式全体を内容（BoxData）とスタイル（Input）で置換します。TaggingRules 等の属性は保持されます。

```mathematica
NBCellWriteCode[nb, 3, "Plot[Sin[x], {x, 0, 2Pi}]"]
```

`NBWriteCode` がノートブックの現在位置に新しいセルを書き込むのに対し、`NBCellWriteCode` は指定インデックスの**既存セル**を上書きします。

### NBCellWriteText

既存セルのテキスト内容を新しいテキストで置き換えます。セルスタイル・TaggingRules・オプション等の属性はそのまま保持されます。

```mathematica
NBCellWriteText[nb, 3, "新しいテキスト"]
```

### NBCellSetTaggingRule

セルの TaggingRules に値をネストパス指定で書き込みます。`NBCellGetTaggingRule` の対となるセッター関数です。

```mathematica
NBCellSetTaggingRule[nb, 3, {"documentation", "idea"}, "元のアイデア"]
```

### NBWriteSmartCode

CellPrint パターンを自動検出してスマートに書き込みます。以下のパターンを認識します。

- `CellPrint[cellExpr]`: cellExpr を直接書き込みます。
- `CompoundExpression[CellPrint[cellExpr], rest...]`: cellExpr を書き込んだ後、残りの式を Input セルとして書き込みます。
- その他: `NBWriteCode` にフォールバックします。

```mathematica
NBWriteSmartCode[nb, "Table[i^2, {i, 10}]"]
```

### NBWriteCell

Cell 式を直接書き込みます。位置指定（After/Before/All）も可能です。デフォルトは After です。

```mathematica
NBWriteCell[nb, Cell["Hello", "Text"]]
NBWriteCell[nb, Cell["Hello", "Text"], Before]
```

出力遅延モードが有効（`NBBeginDeferredOutput` 実行後）の場合、After 書き込みはノートブックに即時反映されず内部バッファに溜められ、`NBFlushDeferredOutput` で一括出力されます。詳細は後述の「出力遅延バッファ」を参照してください。

### 出力遅延バッファ

非同期並列処理やブロック回避が必要な場面で、`NBWriteCell` の After 書き込みをいったんバッファに溜め、安全なタイミングで一括出力するための API 群です。これは出力集約対策（対策2）として導入されました。

#### NBBeginDeferredOutput / NBEndDeferredOutput

`NBBeginDeferredOutput[]` は出力遅延（集約）モードを有効にします。以降の `NBWriteCell[nb, cell]`（After）はノートブックに即書きせずバッファに溜められます。`NBEndDeferredOutput[]` は遅延モードを無効に戻します（バッファ内容は残るため、`NBFlushDeferredOutput` で出力する必要があります）。

```mathematica
NBBeginDeferredOutput[]
(* ... 複数の NBWriteCell ... *)
NBEndDeferredOutput[]
NBFlushDeferredOutput[nb]
```

#### NBFlushDeferredOutput

`NBFlushDeferredOutput[nb]` は溜めた Cell をノートブックに一括書き込みし、バッファをクリアします。返り値は出力した Cell 数です。

FrontEnd 操作であるため、メインカーネル評価で呼ぶ必要があります（罠 #30）。`nb` を省略した `NBFlushDeferredOutput[]` は `CellPrint` で出力します。

```mathematica
n = NBFlushDeferredOutput[nb]
(* 例: 5 *)
```

#### NBDeferredOutputActiveQ / NBDeferredOutputCount / NBDiscardDeferredOutput

```mathematica
NBDeferredOutputActiveQ[]    (* 出力遅延モードが有効か *)
NBDeferredOutputCount[]      (* バッファに溜まっている Cell 数 *)
NBDiscardDeferredOutput[]    (* バッファをフラッシュせずに破棄する *)
```

### NBWritePrintNotice

通知用 Print セルを書き込みます。CellTags に "claudecode-notice" を付与して、`NBScanDependentCells` のマーキング対象外にします。`nb` が `None` の場合は `CellPrint` を使用します（同期 In/Out 間出力）。

```mathematica
NBWritePrintNotice[nb, "処理が完了しました", Green]
NBWritePrintNotice[None, "同期出力", Blue]
```

### NBCellPrint

CellPrint のラッパー関数です。評価セルの直後に出力セルを挿入します。カーソル位置に依存せず、常に EvaluationCell の直後に配置されます。ClaudeBackupDataset 等のタグ付き出力セルに使用します。

```mathematica
NBCellPrint[Cell[BoxData[...], "Output", TaggingRules -> <|...|>]]
```

### NBWriteDynamicCell

Dynamic セルを書き込みます。タグを指定した場合は CellTags が設定されます。追加オプションも渡せます。

```mathematica
NBWriteDynamicCell[nb, DynamicBox[...], "progressTag"]
NBWriteDynamicCell[nb, DynamicBox[...], ""]  (* タグなし *)
```

### NBWriteExternalLanguageCell

ExternalLanguage セル（R、Python 等）を書き込みます。`autoEvaluate` が `True` の場合、書き込み後にセルを自動評価します。

```mathematica
NBWriteExternalLanguageCell[nb, "print('Hello')", "Python"]
NBWriteExternalLanguageCell[nb, "cat('Hello')", "R", True]  (* 自動評価 *)
```

### NBWriteInputCellAndMaybeEvaluate

現在のカーソル位置の後ろに Input セルを挿入し、カーソルをセル先頭に移動します。`autoEvaluate` が `True` の場合はさらに `SelectionEvaluate` を行います。挿入後に `SetSelectedNotebook` で対象ノートブックをフォーカスします。

```mathematica
NBWriteInputCellAndMaybeEvaluate[nb, MakeBoxes[1 + 1]]
NBWriteInputCellAndMaybeEvaluate[nb, MakeBoxes[Plot[Sin[x], {x, 0, 2Pi}]], True]
```

### NBWriteAnchorAfterEvalCell

EvaluationCell 直後に不可視アンカーセル（CellOpen -> False）を書き込みます。EvaluationCell が取得できない場合はノートブック末尾に書き込みます。

```mathematica
NBWriteAnchorAfterEvalCell[nb, "myAnchorTag"]
```

### NBInsertTextCells

.nb ファイルを非表示で開き、末尾に Subsection セルと Text セルを挿入して保存・閉じます。Subsection のタイトルには `"Package: "` が先頭に付きます。

```mathematica
NBInsertTextCells["report.nb", "結果", "分析結果を以下に示します"]
```

### NBInsertAndEvaluateInput / NBInsertInputAfter

Input セルを挿入して評価、またはカーソル後に挿入します。

```mathematica
NBInsertAndEvaluateInput[nb, MakeBoxes[1 + 1]]
NBInsertInputAfter[nb, MakeBoxes[Table[i^2, {i, 5}]]]
```

`NBInsertInputAfter` はセルを After に書き込んだ後、カーソルを Before CellContents に移動します。

### NBInsertInputTemplate

Input セルテンプレートを挿入します。セルを All で書き込み、カーソルをセル内容全体に移動します。

```mathematica
NBInsertInputTemplate[nb, MakeBoxes[ClaudeQuery[""]]]
```

### NBCellTransformWithLLM

セル内容を非同期で LLM に渡して変換し、結果をコールバックで受け取るユーティリティです。プロンプト生成関数 `promptFn` がセルテキストを受け取り送信プロンプトを返し、`completionFn` が結果 Association を受け取ります。セルのプライバシーレベルに応じて適切な LLM が自動選択され、`$NBLLMQueryFunc` が登録されていれば非同期実行されます。

```mathematica
NBCellTransformWithLLM[nb, 3,
  Function[txt, "次の式を簡略化: " <> txt],
  Function[res, Print[res["Response"]]],
  Fallback -> True]
```

オプション:

- `Fallback -> False`: フォールバックモデルの使用可否です。
- `InputText -> Automatic`: セルテキストの代わりに使用する入力テキストを明示指定します。
- `Integrations -> Automatic`: LM Studio MCP のサーバーリストです（`lmstudio` モデル使用時のみ有効、`Automatic` の場合は無視されます）。
- `"ResponseFormat" -> Automatic`: 応答型契約（`"PlainText"` 等）を指定します。`$NBLLMQueryFunc`（通常は `ClaudeQueryAsync`）へそのまま透過されます。

`completionFn` が受け取る Association は `<|"Response" -> 応答, "OriginalText" -> 元のセルテキスト, "PrivacyLevel" -> 0.0|1.0|>` の形式です。エラー時は `$Failed` が渡されます。

### $NBLLMLastError

`NBCellTransformWithLLM` はエラー時に `completionFn` へ `$Failed` しか渡しません。そのため呼び出し側（documentation 生成処理等）は、以前は「LLM 応答を取得できませんでした」としか利用者に示せず、実際のエラー内容（クォータ超過・接続拒否・未対応モデル指定など）を伝えられないという問題がありました。`$NBLLMLastError` は `NBCellTransformWithLLM` が最後に受け取った LLM エラー文字列を保持するグローバル変数で、この問題を解消するために追加されました。

```mathematica
NBCellTransformWithLLM[nb, 3, promptFn,
  Function[res,
    If[res === $Failed,
      Print["LLM 呼び出しに失敗しました: ", $NBLLMLastError],
      Print[res["Response"]]]]]
```

- **成功時**: `""`（空文字列）にリセットされます。
- **失敗時**: 以下のいずれかが格納されます。
  - `Failure` オブジェクトを受け取った場合: その `"Message"` フィールド（取得できなければ `Failure` 自体の文字列表現）。
  - 応答文字列が `"Error"` で始まる場合: その応答文字列そのもの（`"[ERROR]: "` を前置した本文を含む）。
  - 上記のいずれでもない場合: `""`。
- 初期値は `""` です。

---

## TaggingRules の概要と NBAccess での利用

### TaggingRules とは

**TaggingRules** は Wolfram Mathematica ノートブックおよびセルが持つ組み込みオプションで、任意のキー・値ペアをメタデータとして付与するための汎用ストレージ機構です。ノートブックや個々のセルに対して、Mathematica の評価エンジンとは独立した文書レベルの情報を保持させることができます。

Mathematica では `TaggingRules` オプションは歴史的に `{key -> value, ...}` 形式のルールリストとして実装されてきましたが、現在の Mathematica バージョンでは `<|key -> value, ...|>` 形式の Association としても使用できます。NBAccess はこの両形式に対応した読み書きを行います。

```mathematica
(* ノートブックに TaggingRules を直接設定する例（低レベル） *)
SetOptions[EvaluationNotebook[], TaggingRules -> <|"myKey" -> "myValue"|>]

(* NBAccess の API を通じた推奨アクセス方法 *)
NBSetTaggingRule[EvaluationNotebook[], "myKey", "myValue"]
NBGetTaggingRule[EvaluationNotebook[], "myKey"]
(* "myValue" *)
```

### NBAccess が TaggingRules を使用する目的

NBAccess は TaggingRules をノートブックおよびセルの**永続的メタデータストア**として活用しています。セッションをまたいでも（ノートブックファイルに保存されるため）データが保持される点が、グローバル変数との大きな違いです。

NBAccess が TaggingRules に保存するデータは、大きく以下の3カテゴリに分類されます。

#### 1. セルレベルの機密マーク

個々のセルの TaggingRules に機密状態を記録します。これによりノートブックを再度開いたときも機密マークが維持されます。

| キー | 値 | 意味 |
|---|---|---|
| `"confidential"` | `True` | セルが機密または機密依存であることを示す |
| `"confidential"` | `False` | 明示的に非機密であることを示す（検査をスキップ） |
| `"dependent"` | `True` | 機密変数に間接依存するセルであることを示す |

```mathematica
(* 機密マークの付与（内部では TaggingRules に書き込む） *)
NBMarkCellConfidential[nb, 3]
(* → セル3の TaggingRules: <|"confidential" -> True|> *)

NBMarkCellDependent[nb, 7]
(* → セル7の TaggingRules: <|"confidential" -> True, "dependent" -> True|> *)

NBUnmarkCell[nb, 3]
(* → セル3の TaggingRules: <|"confidential" -> False|> *)
```

#### 2. ノートブックレベルの設定・プロジェクト情報

ノートブック全体に関わる設定をノートブックの TaggingRules に保存します。

| キー（例） | 用途 |
|---|---|
| `"claudeAccessiblePathRefs"` | Claude Code が参照可能な PathRef リスト（SourceVault 形式・正本） |
| `"claudecode-accessible-dirs"` | 旧形式の絶対パスリスト（read fallback のみ） |
| ネストパス `{"project", "name"}` 等 | 任意のプロジェクトメタデータ |

```mathematica
(* アクセス可能ディレクトリの保存（SourceVault 形式） *)
NBSetAccessiblePathRefs[nb,
  {<|"PathRef" -> NBNormalizePath["/home/user/project"],
     "Mode" -> "Read", "CloudSend" -> "Ask"|>}]

(* 後方互換のための絶対パス指定 *)
NBSetAccessibleDirs[nb, {"/home/user/project", "/data"}]
```

**注意（rule 107 との関係）**: ローカル LLM への一時的な「サブネット信用」トグル (`NBSetSubnetTrust` / `$NBTrustCurrentSubnet`、後述の[フォールバックモデル / プロバイダーアクセスレベル](#フォールバックモデル--プロバイダーアクセスレベル)参照) はセッション（カーネル）限りの値であり、意図的に TaggingRules やノートブック設定ファイルには**永続化されません**。ノート PC を持ち出して別のサブネットへ接続した瞬間に「信用する」が黙って復活し、防ごうとしている攻撃そのものを通してしまうためです。

#### 3. 履歴データベース

NBAccess の最も重要な TaggingRules 活用例が**履歴データベース**です。ClaudeQuery / ClaudeEval の会話履歴・プロンプト・レスポンス・コードを、差分圧縮形式でノートブックの TaggingRules に永続保存します。

各履歴はタグ（`"chat"` 等）をキーとして格納され、ヘッダーとエントリリストから構成されます。

```mathematica
(* 履歴データベースの作成 → TaggingRules["chat"] に書き込む *)
NBHistoryCreate[nb, "chat", {"fullPrompt", "response", "code"}]

(* エントリの追加 → TaggingRules["chat"]["entries"] に追記 *)
NBHistoryAppend[nb, "chat", <|"role" -> "user", "response" -> "Hello"|>]
```

TaggingRules に保存された履歴データの構造は以下のとおりです。

```mathematica
TaggingRules -> <|
  "chat" -> <|
    "header" -> <|
      "type"       -> "history_header",
      "name"       -> "chat",
      "diffFields" -> {"fullPrompt", "response", "code"},
      "created"    -> 3900000000  (* AbsoluteTime[] のタイムスタンプ *)
    |>,
    "entries" -> {
      <|"role" -> "user", "response" -> "Hello", ...|>,
      <|"role" -> "assistant", "response" -> Diff[...], ...|>
      (* 古いエントリは差分圧縮されて保存される *)
    }
  |>
|>
```

### TaggingRules のネストパス指定

NBAccess の TaggingRules API はネストしたキーパスをリスト形式で指定できます。これにより階層的なメタデータ管理が可能です。

```mathematica
(* ネストパスで書き込み *)
NBSetTaggingRule[nb, {"project", "name"}, "MyProject"]
NBSetTaggingRule[nb, {"project", "version"}, "1.0"]

(* ネストパスで読み取り *)
NBGetTaggingRule[nb, {"project", "name"}]
(* "MyProject" *)

(* トップレベルキー一覧 *)
NBListTaggingRuleKeys[nb]
(* {"project", "chat", "claudeAccessiblePathRefs", ...} *)

(* サブキー一覧 *)
NBListTaggingRuleKeys[nb, "project"]
(* {"name", "version"} *)
```

### TaggingRules と Association / List 形式の互換性

Mathematica の FrontEnd は TaggingRules を内部的に `{key -> value, ...}` の List 形式で管理する場合があります。NBAccess はこの List 形式と Association 形式の両方を透過的に処理します。

- **読み取り時**: List 形式・Association 形式どちらでも正しく値を取得します。
- **書き込み時**: 既存の形式を維持しながらキーを追加・更新します。

この互換処理は `NBGetTaggingRule` / `NBSetTaggingRule` 等の内部で自動的に行われるため、利用者は形式の違いを意識する必要はありません。

### TaggingRules キャッシュ

履歴データベースの読み取りにはインメモリキャッシュ機構が組み込まれています。同一セッション内で同じ TaggingRules キーに頻繁にアクセスする場合（ClaudeQuery 1回の処理で7回以上読まれるケース等）、FrontEnd との通信オーバーヘッドを大幅に削減します。

書き込み操作はキャッシュを自動的に同期し、`NBHistoryDelete` はキャッシュを無効化します。手動でキャッシュをクリアするには `NBHistoryCacheClear[]` を使用します。

---

## ノートブック TaggingRules API

### NBGetTaggingRule / NBSetTaggingRule

ノートブックの TaggingRules を読み書きします。ネストパスも指定可能です。キーが存在しない場合は `Missing[]` を返します。

```mathematica
NBSetTaggingRule[nb, {"project", "name"}, "MyProject"]
NBGetTaggingRule[nb, {"project", "name"}]
(* "MyProject" *)
```

### NBDeleteTaggingRule / NBListTaggingRuleKeys

キーの削除・一覧取得を行います。TaggingRules が Association 形式でも List 形式でも対応します。

```mathematica
NBListTaggingRuleKeys[nb]
NBListTaggingRuleKeys[nb, "project"]
NBDeleteTaggingRule[nb, "oldKey"]
```

### NBCellGetTaggingRule / NBCellSetOptions

セル単位の TaggingRules 取得・オプション設定を行います。

```mathematica
NBCellGetTaggingRule[nb, 3, {"claudecode", "confidential"}]
NBCellSetOptions[nb, 3, CellStyle -> "Code"]
```

---

## 履歴データベース

ノートブックの TaggingRules に差分圧縮された履歴を保存する汎用 API です。

### 差分圧縮の仕組み

履歴エントリの指定フィールド（`diffFields` で指定）は、隣接エントリとの差分（`Diff` オブジェクト）として圧縮保存されます。最新エントリは常に平文で保持され、それ以前のエントリは差分で表現されます。読み取り時に `DiffApply` で自動復元されます。

### 履歴キャッシュ

履歴データベースの読み取りにはインメモリキャッシュが使用されます。ClaudeQuery 1回の処理で同一の履歴が7回以上読まれることがあるため、キャッシュにより FrontEnd 通信のオーバーヘッドを大幅に削減します。

書き込み系関数（`NBHistoryAppend`、`NBHistoryUpdateLast`、`NBHistoryWriteHeader`、`NBHistoryUpdateHeader`、`NBHistorySetData`、`NBHistoryReplaceEntries` 等）はキャッシュを自動的に同期します。`NBHistoryDelete` はキャッシュを無効化します。

パッケージの再ロードやセッション切替時など、キャッシュを手動でクリアする必要がある場合は `NBHistoryCacheClear[]` を使用します。

```mathematica
(* 全履歴キャッシュをクリア *)
NBHistoryCacheClear[]
```

### NBHistoryCreate

新しい履歴データベースを作成します（冪等）。`diffFields` には差分圧縮対象のフィールド名リストを指定します。既に `diffFields` が設定済みの DB に対して呼び出した場合は既存ヘッダーを返します。第4引数でヘッダーの初期値を上書きできます。

```mathematica
NBHistoryCreate[nb, "chat", {"fullPrompt", "response", "code"}]
NBHistoryCreate[nb, "chat", {"fullPrompt", "response", "code"}, <|"model" -> "claude-sonnet-4-6"|>]
```

作成されるヘッダーには以下のフィールドが含まれます: `type`, `name`, `parent`, `inherit`, `created`, `diffFields`。

### NBHistoryAppend / NBHistoryUpdateLast

エントリの追加・最後のエントリの更新を行います。`NBHistoryAppend` は PrivacySpec オプションでエントリに `privacylevel` を自動付与します。また、二つ前のエントリが未圧縮の場合は自動的に差分圧縮します。

```mathematica
NBHistoryAppend[nb, "chat", <|"role" -> "user", "response" -> "Hello"|>]
NBHistoryAppend[nb, "chat", <|"role" -> "user"|>, PrivacySpec -> <|"AccessLevel" -> 0.8|>]
NBHistoryUpdateLast[nb, "chat", <|"response" -> "Updated response"|>]
```

### NBHistoryEntries / NBHistoryData

全エントリの取得を行います。`Decompress -> False` で Diff オブジェクトのまま取得できます。

```mathematica
NBHistoryEntries[nb, "chat"]
NBHistoryData[nb, "chat", Decompress -> False]
```

`NBHistoryData` は `<|"header" -> <|...|>, "entries" -> {<|...|>, ...}|>` 形式で返します。

### NBHistorySetData

履歴データ全体を書き込みます。`entries` は差分圧縮されていない平文で渡してください。自動的に圧縮されて保存されます。

```mathematica
NBHistorySetData[nb, "chat", <|"header" -> hdr, "entries" -> plainEntries|>]
```

### NBHistoryRawData

差分圧縮を解除せずに履歴データを返します（内部用）。キャッシュが有効な場合はキャッシュから返します。

```mathematica
NBHistoryRawData[nb, "chat"]
```

### NBHistoryEntriesWithInherit

親チェーンを辿って全エントリを返します。ヘッダーの `parent`、`inherit`、`created` フィールドに従って親履歴を再帰的に取得します。`created` タイムスタンプより後の親エントリは除外されます。

```mathematica
NBHistoryEntriesWithInherit[nb, "chat"]
```

### NBHistoryReadHeader / NBHistoryWriteHeader / NBHistoryUpdateHeader

ヘッダーの読み書き・部分更新を行います。`NBHistoryUpdateHeader` は既存キーを上書きし、新規キーを追加します。

```mathematica
NBHistoryReadHeader[nb, "chat"]
NBHistoryWriteHeader[nb, "chat", <|"type" -> "history_header", ...|>]
NBHistoryUpdateHeader[nb, "chat", <|"model" -> "claude-sonnet-4-6"|>]
```

### NBHistoryListTags / NBHistoryDelete / NBHistoryReplaceEntries

タグ一覧・削除・エントリ全置換です。`NBHistoryDelete` は対応するキャッシュも無効化します。`NBHistoryReplaceEntries` はコンパクションやバッチ更新に使用します。

```mathematica
NBHistoryListTags[nb, "chat"]
NBHistoryDelete[nb, "chat-old"]
NBHistoryReplaceEntries[nb, "chat", newEntries]
```

### NBHistoryClearAll

指定プレフィックスで始まる全履歴をまとめて削除します。`PrivacySpec -> <|"AccessLevel" -> 1.0|>` を必須引数として要求し、誤操作を防止します。セルレベルの機密タグ・依存タグは削除しません。ノートブックを他者に渡す際の履歴情報除去に使用します。

```mathematica
NBHistoryClearAll[nb, "chat", PrivacySpec -> <|"AccessLevel" -> 1.0|>]
```

### NBHistoryCacheClear

全履歴キャッシュをクリアします。パッケージ再ロード時やセッション切替時に使用します。

```mathematica
NBHistoryCacheClear[]
```

### NBFilterHistoryEntry

履歴エントリ内の `response` / `instruction` フィールドに、現時点の機密変数名または値が含まれる場合に、そのフィールドをブロックします。

```mathematica
NBFilterHistoryEntry[entry, confVars]
```

- `entry`: 履歴エントリ Association（`<|"role" -> _, "response" -> _, ...|>` 形式）
- `confVars`: 現在の機密変数名リスト

#### マッチング戦略

機密変数名リスト（`confVars`）に対して、変数名の種類に応じて以下の2段階の戦略で漏洩を判定します。

**ASCII 識別子**（英数字・`$`・バッククォートのみで構成される名前）:
- フィールドテキストを識別子トークンに分解し（内部関数 `iNBExprIdentifierTokens` が `StringCases` と `RegularExpression["[A-Za-z0-9$` + "`" + `]+"]` で抽出）、**トークン完全一致**または**末尾セグメント一致**（コンテキスト修飾名 `Package\`X` の末尾 `X` との照合）でのみ漏洩とみなします。
- **部分文字列一致は使用しません**。

**非 ASCII 値（日本語などの文字列）**:
- 従来どおり部分文字列一致（`StringContainsQ`）で判定します（値そのものの混入を拾うため）。

この区別が重要な理由: `$NBConfidentialSymbols` には `Module` の局所変数名（`v`、`rows`、`keys`、`sel` など短い名前）が登録されることがあります。以前の実装（すべて部分文字列一致）では、`"v"` が `SourceVaultExamOverviewView` のような長い識別子にマッチしてしまい、「小文字の v を含む式はすべて拒否」という誤動作が実機で発生していました。トークン単位の完全一致に変更することでこの誤検知を防ぎます。

```mathematica
(* 機密変数リストを渡してエントリをフィルタ *)
filtered = NBFilterHistoryEntry[
  <|"role" -> "user", "response" -> "secretKey の値は ..."|>,
  {"secretKey"}
]
(* → response フィールドがブロックされたエントリを返す *)

(* 短い変数名 "v" が長い識別子に誤マッチしない例 *)
filtered2 = NBFilterHistoryEntry[
  <|"role" -> "assistant", "response" -> "SourceVaultExamOverviewView を参照"|>,
  {"v"}
]
(* → "v" はトークンとして現れていないためブロックされない *)
```

LLM に送信する会話履歴から機密情報の漏洩を防ぐために `NBHistoryEntriesWithInherit` と組み合わせて使用します。

### セッションアタッチメント

ヘッダーの `"attachments"` フィールドにファイルパスを管理します。パスは `ExpandFileName` で正規化され、重複は自動除去されます。

```mathematica
NBHistoryAddAttachment[nb, "chat", "/path/to/file.pdf"]
NBHistoryGetAttachments[nb, "chat"]
NBHistoryRemoveAttachment[nb, "chat", "/path/to/file.pdf"]
NBHistoryClearAttachments[nb, "chat"]
```

---

## Job 管理

ClaudeQuery / ClaudeEval の非同期出力位置を管理します。評価セルの直後に3つの不可視スロットセル（システムメッセージ用、完了メッセージ用、アンカー用）を挿入し、ジョブ ID で管理します。

### NBBeginJob / NBEndJob / NBAbortJob

ジョブのライフサイクルを管理します。

```mathematica
jobId = NBBeginJob[nb, EvaluationCell[]]
(* ... 処理 ... *)
NBEndJob[jobId]

(* エラー時 *)
NBAbortJob[jobId, "タイムアウトしました"]
```

`NBBeginJob` は `evalCell` が CellObject でない場合はノートブック末尾にスロットを挿入します。`NBEndJob` は未書き込みスロットとアンカーを削除します。`NBAbortJob` は最初の未書き込みスロットにエラーメッセージを書き込んでからクリーンアップします。

### NBBeginJobAtEvalCell

EvaluationCell を内部取得して Job を開始します。[claudecode](https://github.com/transreal/claudecode) が CellObject を直接保持する必要がないようにするための分離 API です。

```mathematica
jobId = NBBeginJobAtEvalCell[nb]
```

### NBWriteSlot

ジョブのスロット（システムメッセージ用 / 完了メッセージ用 / アンカー用の3スロットのいずれか）に Cell 式を書き込んで可視化します。同じスロットに再度書き込むと上書きされます。

```mathematica
NBWriteSlot[jobId, slotIdx, cellExpr]
```

---

## カレンダーアクセス (iCal/ICS)

オーナーの iCal/ICS カレンダー（.ics ファイルまたは http(s) URL）を読み取り、アクセスレベルに応じたフィールドのみを返す API 群です。すべてアクセスレベルでゲートされており、Summary/Description/Location/UID のような内容そのものは高いアクセスレベルでのみ返されます。RRULE（繰り返しルール）の展開に対応しており、[NotebookExtensions](https://github.com/transreal/NotebookExtensions) の `calendardata` にあった繰り返し処理のバグ（単一オフセット展開のみ、INTERVAL 無視、月計算の近似、DAILY/COUNT/BYDAY/EXDATE 未対応）を修正しています。

### NBCalendarEvents

`from` から `to` までの区間 `[from, to)` に重なるカレンダーイベントの発生を、Start でソートした Association のリストとして返します。

```mathematica
NBCalendarEvents[DateObject[{2026, 7, 16}], DateObject[{2026, 7, 23}]]
```

繰り返しイベント（RRULE）は個々の発生（occurrence）に展開されます。対応する要素は FREQ（DAILY/WEEKLY/MONTHLY/YEARLY）、INTERVAL、UNTIL、COUNT、BYDAY（`2MO` のような序数付きも含む）、BYMONTHDAY（負の値も含む）、EXDATE、RECURRENCE-ID による上書き（キャンセルされたインスタンスを含む）です。

**アクセスレベルによるフィールドの段階公開**

返されるフィールドは呼び出し側のアクセスレベル（PrivacySpec オプション、デフォルトは `$NBPrivacySpec`）に依存します。

| AccessLevel | 返却フィールド |
|---|---|
| < 0.5 | `Failure["NBCalendarAccessDenied"]` |
| >= 0.5 | フリー/ビジー情報 + アイデンティティメタデータのみ: Start/End/AllDay/Busy/Mandatory/Recurring/UIDDigest + R0b アイデンティティフィールド（EventId/OriginalStart/SemanticDigest/ObservedRevision） |
| >= 0.7 | 上記に加え Summary/Categories/Status |
| >= 1.0 | 全フィールド（Description/Location/UID を含む） |

**R0b アイデンティティ/リビジョンフィールド**（すべてのアクセスレベルで返される、値自体は不透明なトークン）:

- `"EventId"`: UID の HMAC キー付き安定 ID（`$NBCalendarIdentityKeyRef` を使用。未設定の場合は非キー付きフォールバック）。同一の繰り返しシリーズ内では発生ごとに変わりません。
- `"OriginalStart"`: 発生の元のシリーズ内スロット（上書きの場合は RECURRENCE-ID、それ以外は生成されたスロット）。発生ごとに安定したトークンで、開始時刻が変更（MOVED）された場合でも `Start` のみが変わり、こちらは変わりません。
- `"SemanticDigest"`: 挙動に関わるフィールド（OriginalStart、実効 Start/End、Status、Busy、AllDay）のダイジェスト。上書き検出（supersede detection）に使用します。
- `"ObservedRevision"`: SEQUENCE/DTSTAMP のダイジェスト（観測専用）。DTSTAMP のみの変更は `SemanticDigest` を変化させません。

オプション:

- `PrivacySpec -> Automatic`（`$NBPrivacySpec`）
- `"Source" -> Automatic`: `SystemCredential[$NBCalendarCredentialName]`、または明示的な .ics パス / http(s) URL。
- `"ICSText" -> ...`: 生の ICS テキストを直接渡す（テスト用の注入経路。`"Source"` をバイパスします）。
- `"MandatoryPatterns" -> Automatic`（`$NBCalendarMandatoryPatterns`）: Summary/Categories/Description に大文字小文字を区別せずマッチさせ、`Mandatory` フラグを設定する文字列パターンのリスト。このフラグは全アクセスレベルで維持されます。
- `"MaxEvents" -> 500`
- `"Refresh" -> False`: パースキャッシュをバイパスします。
- `"Wrap" -> False`: `True` の場合、裸のリストの代わりに `<|"Events" -> {...}, "ObservedAtUTC", "Count", "Truncated", "Completeness" (MaxEvents で切り詰められた場合は 1 未満), "IdentityKeyed"|>` を返します。

```mathematica
(* Wrap 付きで取得し、切り詰めの有無を確認する *)
result = NBCalendarEvents[
  DateObject[{2026, 7, 1}], DateObject[{2026, 8, 1}],
  "Wrap" -> True, "MaxEvents" -> 200]
result["Truncated"]
result["Completeness"]
```

### NBCalendarFreeBusy

`[from, to)` の区間でマージされたビジーブロック（重なるビジー発生は結合される）を `{<|"Start", "End", "Mandatory", "Count"|>, ...}` の形式で返します。`TRANSP:TRANSPARENT` が設定されたイベントは除外されます。内容を含まない（メタデータのみの）API のため、AccessLevel 0.5 から利用できます。ソース関連オプションは `NBCalendarEvents` と共通です。

```mathematica
NBCalendarFreeBusy[DateObject[{2026, 7, 16}], DateObject[{2026, 7, 17}]]
(* {<|"Start" -> ..., "End" -> ..., "Mandatory" -> True, "Count" -> 2|>, ...} *)
```

### NBCalendarBusyQ

指定した時刻 `t` がビジーなカレンダーブロック（会議中等）に含まれるかを返します。

```mathematica
NBCalendarBusyQ[Now]
(* True / False *)

NBCalendarBusyQ[Now, "Detailed" -> True]
(* <|"Busy" -> True, "Mandatory" -> True, "Block" -> <|"Start" -> ..., "End" -> ...|>|> *)
```

`"Detailed" -> True` の場合、`<|"Busy", "Mandatory", "Block"|>` の Association を返します。ソースが利用不可な場合は `Failure` ではなく `False` を返す（fail open）設計になっており、通知の抑制判定などが「非ビジー」側に倒れるようになっています。ソース関連オプションは `NBCalendarEvents` と共通です。

### NBICSParseEvents / NBICSEventOccurrences

低レベルの純粋パーサー API です。資格情報・ネットワーク・アクセスレベルによるゲーティングを一切行いません。

```mathematica
events = NBICSParseEvents[icsText]
(* UID/Summary/Description/Location/Status/Categories/Busy/Start/End/AllDay/RRule/ExDates/RecurrenceId を持つ Association のリスト *)

NBICSEventOccurrences[events[[1]], DateObject[{2026, 7, 1}], DateObject[{2026, 8, 1}]]
(* occurrence Start/End と "Recurring" -> True|False を持つ Association のリスト *)
```

`NBICSParseEvents` は行の折り返し（folded lines）、TEXT エスケープ、TZID/UTC/floating および `VALUE=DATE`（終日）の日付形式、DURATION を処理します。不正な VEVENT ブロックはスキップされます。`NBICSEventOccurrences` はパース済みの1イベントを `NBCalendarEvents` と同じ RRULE/EXDATE セマンティクスで展開します。

### カレンダー関連グローバル設定

| シンボル | 説明 |
|---|---|
| `$NBCalendarMandatoryPatterns` | 出席必須イベントとみなす文字列パターンのデフォルトリスト（Summary/Categories/Description に大文字小文字を区別せずマッチ）。デフォルトは空リスト `{}`。オーナーが実行時に設定し、導出される `Mandatory` フラグは全アクセスレベルで公開されます。 |
| `$NBCalendarCacheSeconds` | `NBCalendarEvents` が読むカレンダーソースのインメモリ・パースキャッシュの TTL（秒）。デフォルト 300。 |
| `$NBCalendarCredentialName` | ICS カレンダーの場所（ファイルパスまたは URL）を保持する SystemCredential キー。デフォルト `"ics-calendar"`。 |
| `$NBCalendarIdentityKeyRef` | 各イベントの不透明で安定した `"EventId"` を導出するための HMAC アイデンティティキーを保持する SystemCredential キー（署名/MAC 用の鍵とは別）。デフォルトは `Missing["None"]`（未設定時は `"unkeyed:<digest>"` 形式に劣化し、`"Wrap"->True` の `"IdentityKeyed"` は `False` になります）。このキーをローテーションすると EventId 内部の KeyId が変わるため、保存済みの EventId マッピングの移行が必要になります。 |

```mathematica
(* 出席必須パターンとカレンダー資格情報を設定する例 *)
$NBCalendarMandatoryPatterns = {"1on1", "面談"};
SystemCredential[$NBCalendarCredentialName] = "https://example.com/my-calendar.ics";
```

---

## $onWork タスクメタデータ

`$onWork` ディレクトリ配下のタスク管理用ノートブック（.nb ファイル）からメタデータのみを、アクセスレベルに応じて安全に読み取る API 群です。ノートブックの本文やセル出力は評価・読み取り一切行われません（メタデータオンリー）。

### NBOnWorkTaskSafeExtract

**HELD 式**（`HoldComplete[...]` または `Hold[...]` でメタデータ Association をラップしたもの、あるいはそれを先頭要素とするリスト）から $onWork ノートブックのタスクメタデータを、何も評価せずに抽出します。

```mathematica
NBOnWorkTaskSafeExtract[held]
```

ホワイトリストされた文字列キー（`Title`/`Status`/`Deadline`/`NextReview`/`EventDate`/`Keywords`/`Effort`/`Movable`/`DependsOn`/`TaskId`）のうち、リテラル値（String、Integer、Real、True/False、`DateObject[{整数...}, (粒度)]`、`Quantity[数値, 単位]`、文字列のリスト）を持つもののみが保持され、それ以外の全キー・値は破棄されます。副作用のある式・Notebook のボックス・巨大な式・UpValue を持つシンボルは決して評価されません。実装内に `ReleaseHold` は一切含まれません。安全な Association を返します。

### NBOnWorkTasks

`$onWork` の .nb ファイルを列挙し、`NBOnWorkTaskSafeExtract` で読み取ったメタデータをアクセスレベルに応じて射影したタスクレコードのリストを返します。

```mathematica
NBOnWorkTasks[]
NBOnWorkTasks[PrivacySpec -> <|"AccessLevel" -> 0.7|>]
```

各レコードは `"Due"`（`Deadline`、なければ `NextReview`。`NextReview` が `Quantity` の場合は `NotebookExtensions` と同様に ModificationDate + オフセットとして解決）と `"State"`（`Status` から Done/Pass/Keep、それ以外は Open）を導出します。

**アクセスレベルによるフィールドの段階公開**

| AccessLevel | 追加で公開されるフィールド |
|---|---|
| 0.5 | Due/DueKind/State/FileDigest/ModificationDate |
| 0.7 | 上記に加え Title/Keywords/TaskId/Effort/Movable/DependsOn |
| 1.0 | 上記に加え Path |

オプション:

- `"Directory" -> Automatic`（`Global`$onWork`）
- `"ModifiedWithinDays" -> Automatic`（デフォルトは全件対象）
- `"IncludeDone" -> False`: Status が Done/Pass のレコードを除外します。
- `PrivacySpec -> Automatic`
- `"MaxFiles" -> 2000`
- `"Files" -> Automatic`: テスト用の注入経路。`{<|"Path" -> _, "Held" -> HoldComplete[...], ("ModificationDate" -> _)|>, ...}` の形式でファイルシステムをバイパスします。

```mathematica
(* 未完了タスクのみ、直近7日以内に変更されたものだけを取得 *)
NBOnWorkTasks["ModifiedWithinDays" -> 7, "IncludeDone" -> False]
```

読み取り不能なファイル、またはメタデータの安全なパースに失敗したファイルは、スキャン全体を中断させずに `"State" -> "Unknown"`, `"ParseFailed" -> True` のレコードとして扱われます。

#### ファイル読み取りとパースの判定方式（2026-10-13 修正）

`$onWork` のノートブックを読んでメタデータを取り出す内部処理は、「メッセージが出たか」ではなく**結果そのもの**で成否を判定するように改められました。

- **ノートブックの Import**: `Import[path, "Notebook"]` は成功しても、読み込み中に副作用として警告メッセージ（完全修飾シンボルの再作成、autoload の出力など）を発することがあります。以前はこれを `Quiet@Check[...]` で包んでいたため、成功した読み取りが `$Failed` に化けていました。現在は `Quiet[Import[path, "Notebook"]]` とし、結果が正しく得られているかどうかだけを見ます。
- **パース（`ToExpression` / `MakeExpression`）**: 本文のパースでも同様に `Quiet[...]` のみを用い、結果が `HoldComplete` 式であれば成功とみなします（`MatchQ[r, _HoldComplete]`）。パース成功中に出る警告（`$NewSymbol` フックによるシャドウ監視の `::shdw` メッセージ、たとえば Dataset 出力セルが生成するシンボルが引き金となるもの）が、成功したパースを `$Failed` にしてしまうことはありません。入力が文字列である場合（`StringQ[c]`）や `BoxData[_String]` の場合も、この結果ベースの判定が適用されます。
- **症状と影響**: 以前の挙動では、たとえば `"20260406-students list.nb"` のような、`$onWork` 内でメタデータを持つ唯一のノートが、読み取り時に偶発的に出たメッセージによって `$Failed` と判定され、その判定がファイルの更新日時（mtime）に紐づけて**キャッシュ**されたために、次に編集されるまでアジェンダ（スケジュールプロンプトのタスク一覧）から静かに消えてしまうという不具合（2026-10-13 に発覚）が起きていました。

#### 読み取り不能の判定はキャッシュされない

内部のスキャン用キャッシュは、ファイル更新日時をキーとして過去の読み取り結果（メタデータ）を保持し、変更のないファイルの再読み込みを避けます。ただし次の規則があります。

- **"Unreadable" の判定はキャッシュから返されません。** 読み取りに失敗したという事実は、ファイル**内容**についての事実ではなく、一時的な I/O の結果にすぎません（過去には誤判定でもありました）。そのため、読み取り不能のファイルは、きれいに読めるようになるまで**毎回のスキャンで再読み込みされます**。キャッシュヒットの判定は、キャッシュ値が `Missing["Unreadable"]` でないことを条件に含みます。
- **過去に保存された "Unreadable" エントリは自動的に再試行されます。** 古いバージョンが保存した偽の "Unreadable" キャッシュも、上記のキャッシュヒット判定を通らないため、次のスキャンで読み直されます。
- **キャッシュバージョンの再取り込み**: キャッシュエントリがバージョン 2（`"V" -> 2`）で、かつ `"PL"`（プライバシーレベル）キーを持つ場合だけがキャッシュヒットとして使われます。`"PL"` を持たない古い形式を含む旧バージョンのエントリは、一度だけ再 Import して新形式へアップグレードされます。
- 読み取りが `$Failed` でなく、かつ `Missing["Unreadable"]` でもない場合にのみ、パース結果が採用されます。

---

## NBImport（LLM 生成コード向け仲介 Import）

生の `Import` は `$NBDenyHeads` に登録された恒久禁止 head であり、ClaudeRuntime 経由で LLM 生成コードとして実行しようとすると ForbiddenHead 検出によりターン全体が即座に失敗します。とはいえ `Import` は WL でファイルを読み込む最も自然な関数であるため、単に禁止するだけでなく「代わりにこれを呼べ」と言える安全な受け皿として `NBImport` が追加されました。

```mathematica
NBImport[path]
NBImport[path, fmt]
```

### accessSpec を引数に取らない設計

`NBImport` は `accessSpec` を引数として受け取りません。もし引数で受け取る設計にすると、LLM 生成コードが自分に都合の良い緩い `accessSpec`（例: `<|"MayAccessFileSystem" -> "ReadOnly"|>` のような無制限指定）を書いてチェックを自己承認してしまいます。代わりに `NBImport` は、`NBExecuteHeldExpr` が検証済みの式を実行する際に `Block` で束縛する「本物の」ambient accessSpec（内部変数 `$iNBAmbientAccessSpec`）だけを参照します。

- **`NBExecuteHeldExpr` の管理下でのみ使用可能**: ambient accessSpec が束縛されていない文脈（NBAccess の管理された評価の外）で呼び出すと、`NBImport::noctx`（「NBImport は NBAccess 管理下の評価（NBExecuteHeldExpr）の中でのみ使えます」）を発行して `$Failed` を返します。
- **読み取り範囲**: ambient accessSpec の `AllowedDirectories`、それが空ならノートブックに宣言済みのアクセス可能ディレクトリ（`NBGetAccessibleDirs[]`）にスコープされます。どちらも空の場合は fail-closed で全拒否されます。
- **拒否時**: `NBImport::denied` メッセージ（`「〈path〉の読み取りは許可されていません（〈理由〉）。NBSetAccessibleDirs[{...}] でアクセス可能ディレクトリを宣言してください。」`）を発行し `$Failed` を返します。

```mathematica
(* NBExecuteHeldExpr が実行する LLM 生成コード内で使う想定 *)
data = NBImport["C:\\data\\report.csv", "CSV"];

(* アクセス可能ディレクトリが未宣言、または対象パスがスコープ外の場合 *)
NBImport["C:\\secret\\keys.txt"]
(* NBImport::denied: ... の読み取りは許可されていません (...)。NBSetAccessibleDirs[{...}] で ... *)
(* $Failed *)
```

### 評価スコープのプライバシー透かし（EvaluationPrivacy watermark）

変数単位の秘密依存追跡は、WL の組み込み評価に値レベルの taint 追跡フックが無いため原理的に不可能です。その代わりに `NBImport` は、読み込んだファイルの PrivacyLevel（`NBFileSpec` から取得）で、その評価スコープ全体の「透かしレベル」`$iNBEvaluationPrivacy` を `Max` 更新します。

この仕組みにより、静的解析（機密変数名や `Out[n]`/`In[n]`/`InString[n]`/`%` 参照の検出）だけでは捕捉できない経路——たとえば読み込んだファイル内容を静的解析が追跡できないローカル変数へ代入する場合など——で機密データが評価結果に混入しても、当該評価の出力全体を `NBRedactExecutionResult` が schema-only（値を含まずスキーマ情報のみ）にフォールバックできます。読み取り自体は許可しつつ、「読めるが漏れない」を成立させる保守的だが安全な設計です。`$iNBEvaluationPrivacy` は `NBExecuteHeldExpr` が式を実行するたびに `0.0` にリセットされます。

### 既存の NBCheckedImport との違い

低レベルの `NBCheckedImport[path, fmt, accessSpec]`（`NBCheckFileRead` 通過後に生の `Import` を呼ぶだけの薄いラッパー）は今も存在しますが、`accessSpec` を引数で受け取るため LLM 生成コードに直接使わせてはいけません。`NBAccess` の内部評価経路（例: `mathematica_eval` の評価ヘルパー）から呼ぶ内部プリミティブとしてのみ想定されています。LLM 向けには必ず `NBImport` を使用してください。

### Allowed Expression Surface / EffectClass 上の扱い

`NBImport` は許可 head カテゴリ `$NBAllowedHeadsByCategory["NBAccess_ReadOnly"]`（→ `$NBAllowedHeads` に自動反映）に登録されています。ただし実効的なアクセス制御は head 名の許可可否ではなく、上記の ambient accessSpec + ディレクトリスコープの検査で行われます。EffectClass 分類では `"EffectClass" -> "ReadOnlyFileSystem"`、`"ExecutionPlacement" -> "FileSystemReadOnly"` として登録されており、通常のファイル読み取りと同様 auto-permit 対象ですが、プライバシー漏洩の防止は上記の評価スコープ透かしが担います。

なお、組み込みの `FileByteCount`（ファイルサイズ等のメタデータのみを返し、本文は一切読まない関数）も同じ EffectClass override テーブルに `"ReadOnlyFileSystem"` として登録されています。以前は `"File"` という語幹からファイルシステムに触れる副作用系ビルトインと誤判定され、ファイル一覧の集計程度の用途でも承認要求が発生していましたが、この分類修正により不要な承認要求は発生しなくなりました。

---

## API キー

### クラウド LLM API キー

#### NBGetAPIKey

AI プロバイダーの API キーを `SystemCredential` から取得する正規の取得口です。AccessLevel >= 1.0 が必須で、呼び出し側で `PrivacySpec -> <|"AccessLevel" -> 1.0|>` を明示指定する必要があります。

```mathematica
NBGetAPIKey["anthropic", PrivacySpec -> <|"AccessLevel" -> 1.0|>]
NBGetAPIKey["elsevier",  PrivacySpec -> <|"AccessLevel" -> 1.0|>]
```

指定できる `provider` と、対応する `SystemCredential` 名は次のとおりです。

| provider | SystemCredential 名 | 用途 |
|---|---|---|
| `"anthropic"` | 既定の Anthropic キー | Anthropic API |
| `"openai"` | 既定の OpenAI キー | OpenAI API |
| `"zai"` | 既定の Z.ai キー | Z.ai API |
| `"kimi"` | 既定の Kimi キー | Kimi API |
| `"github"` | `"GITHUB_TOKEN"` | GitHub API（旧マッピング名 `github_pat` も同じ `GITHUB_TOKEN` に対応） |
| `"elsevier"` | `"ELSEVIER_API_KEY"` | Elsevier API（[SourceVault_oapdf](https://github.com/transreal/SourceVault_oapdf) が ScienceDirect のオープンアクセス PDF を取得する際に使用。ヘッダー `X-ELS-APIKey` でだけ送られ、URL やログには出ません） |

`"elsevier"` は今回追加されたプロバイダーです。未知のプロバイダー名を指定した場合は `NBGetAPIKey::unkn`（`"anthropic"`、`"openai"`、`"zai"`、`"kimi"`、`"github"`、`"elsevier"` のいずれかを指定するよう促すメッセージ）が発行されます。

#### NBListProviderModels

クラウドプロバイダー（`anthropic` / `openai` / `zai` / `kimi`）の利用可能なモデル ID リストを返します。API キーは内部で `SystemCredential` から読み取られ、外部には出ません。返すのはモデル名のリスト（秘匿性なし）だけなので、PrivacySpec / AccessLevel の指定は不要です。SourceVault 等の一般パッケージが API キーを直接読まずにモデル一覧を取得するための公開関数です。

```mathematica
NBListProviderModels["anthropic"]
(* <|"Status" -> ..., "Provider" -> "anthropic", "Models" -> {...}|> *)
```

#### 汎用 credential アクセス

API キー以外の資格情報（IMAP パスワード・OAuth トークン・HMAC 鍵等）を扱うための正規口です。

```mathematica
NBGetCredential["name"]            (* 値を返す。未設定・失敗は Missing["NotFound", name] *)
NBSetCredential["name", value]     (* 成功で True、失敗で $Failed *)
NBRemoveCredential["name"]         (* 成功で True、失敗で $Failed *)
NBCredentialConfiguredQ["name"]    (* 値を返さず、設定済みかどうかだけを返す *)
```

値はログに残りません。API キーは `NBGetAPIKey` / `NBGetLocalLLMAPIKey` を優先して使用してください。

### ローカル LLM API キー (LM Studio 等)

ローカル LLM サーバー（LM Studio、FreeToken 等）に接続する際の API キーを一元管理する API 群です。キーは `{provider, url}` のペアを鍵として `SystemCredential` に紐づけられます。

#### 既定の登録済みマッピング

パッケージ初期化時、`$iLocalLLMAPIKeyMap` には以下のマッピングが事前登録されます。

| provider | url | SystemCredential 名 |
|---|---|---|
| `"lmstudio"` | `http://127.0.0.1:1234` | `"LMSTUDIO_API_KEY"` |
| `"freetoken"` | `http://127.0.0.1:1919` | `"FREETOKEN_API_KEY"` |

`"freetoken"` は FreeToken（VRAM 容量を超える MoE モデルを扱うためのローカル推論サーバ、`http://127.0.0.1:1919` で待ち受け）用のエントリです。`lmstudio` と同様にローカル実行のプロバイダーとして扱われ、対応する `$iProviderMaxAccessLevel["freetoken"]` も 1.0 で事前登録されます（[フォールバックモデル / プロバイダーアクセスレベル](#フォールバックモデル--プロバイダーアクセスレベル)を参照）。

`"llamacpp"`（llama.cpp の `llama-server`）についても `$iProviderMaxAccessLevel["llamacpp"]` は 1.0 で事前登録されますが（後述）、`$iLocalLLMAPIKeyMap` には既定のポート・SystemCredential 名の事前登録はありません。llama-server は認証キーなしで運用されることが多いためです。API キーで保護する構成を使う場合は `NBSetLocalLLMAPIKey["llamacpp", url, credentialName]` を明示的に呼んでください。

これらのデフォルトは、既に `$iLocalLLMAPIKeyMap` / `$iProviderMaxAccessLevel` が定義済みの環境（旧バージョンからのアップグレード等）に対しても、該当キーが存在しなければ自動的に backfill されます。ユーザーが `NBSetLocalLLMAPIKey` 等で明示的に上書き済みのエントリは保持されます。

#### NBGetLocalLLMAPIKey

ローカル LLM サーバーの API キーを `SystemCredential` から取得します。`{provider, url}` のペアで照合します。AccessLevel >= 1.0 が必須で、呼び出し側で `PrivacySpec -> <|"AccessLevel" -> 1.0|>` を明示指定する必要があります。

```mathematica
NBGetLocalLLMAPIKey["lmstudio", "http://127.0.0.1:1234",
  PrivacySpec -> <|"AccessLevel" -> 1.0|>]

NBGetLocalLLMAPIKey["freetoken", "http://127.0.0.1:1919",
  PrivacySpec -> <|"AccessLevel" -> 1.0|>]
```

解決優先度は以下のとおりです。

1. 完全一致（`{provider, url}` がそのままマップに存在する）
2. `localhost` ⇔ `127.0.0.1` 置換版での一致
3. `{provider, "*"}` ワイルドカード
4. フォールバック名 `ToUpperCase[provider] <> "_API_KEY"`

#### NBSetLocalLLMAPIKey

`{provider, url} -> credentialName` のマッピングを登録します。`SystemCredential` の実値自体は書き込まれません（名前の紐付けのみ）。

```mathematica
NBSetLocalLLMAPIKey["lmstudio", "http://192.168.1.10:1234", "LMSTUDIO_STUDY_KEY"]
(* {"lmstudio", "http://192.168.1.10:1234"} -> "LMSTUDIO_STUDY_KEY" *)
```

#### NBStoreLocalLLMAPIKey

`NBSetLocalLLMAPIKey` のマッピング登録に加え、`SystemCredential[credentialName] = key` も同時に設定します。初回セットアップ用の便利関数です。

```mathematica
NBStoreLocalLLMAPIKey["freetoken", "http://127.0.0.1:1919", "FREETOKEN_API_KEY", "sk-..."]
```

#### NBRemoveLocalLLMAPIKey

`{provider, url}` のマッピングエントリを削除します。`SystemCredential` 本体は変更しません。

```mathematica
NBRemoveLocalLLMAPIKey["lmstudio", "http://192.168.1.10:1234"]
```

#### NBLocalLLMAPIKeyMap

現在登録されているローカル LLM サーバー → API キー名マッピングを Dataset で返します。`Configured` 列は対応する `SystemCredential` が実際に設定済みかどうかを示します。

```mathematica
NBLocalLLMAPIKeyMap[]
```

---

## 暗号鍵ストア (NBAccess_crypto)

（本セクションは今後追記予定です。詳細は [NBAccess_crypto](https://github.com/transreal/NBAccess_crypto) を参照してください。）

---

## フォールバックモデル / プロバイダーアクセスレベル

LLM プロバイダーが利用不能な場合や、プライバシーレベルが高いデータへのアクセスに別プロバイダーが必要な場合に使用する、フォールバックモデルとプロバイダーアクセスレベルの管理 API です。

### $iFallbackModels（内部デフォルト）

パッケージ初期化時のフォールバックモデルデフォルト値です。現在の初期値は以下のとおりです。

```mathematica
$iFallbackModels = {{"anthropic", "claude-opus-5"}, {"openai", "gpt-6.3-astra"}}
```

実際の運用では `NBSetFallbackModels` でこの値を上書きして使用します。

### NBSetFallbackModels / NBGetFallbackModels

フォールバックモデルリストを設定・取得します。各エントリは `{provider, model}` または `{provider, model, url}` の形式です。

```mathematica
NBSetFallbackModels[{
  {"anthropic", "claude-opus-5"},
  {"lmstudio", "qwen3-30b", "http://127.0.0.1:1234"}
}]

NBGetFallbackModels[]
(* {{"anthropic", "claude-opus-5"}, {"lmstudio", "qwen3-30b", "http://127.0.0.1:1234"}} *)
```

### NBSetProviderMaxAccessLevel / NBGetProviderMaxAccessLevel

プロバイダーが扱えるデータの最大アクセスレベルを設定・取得します。このレベルを超えるアクセスレベルのリクエストにはそのプロバイダーを使用しません。

```mathematica
NBSetProviderMaxAccessLevel["anthropic", 0.5]   (* クラウド LLM: 公開データのみ *)
NBSetProviderMaxAccessLevel["lmstudio", 1.0]    (* ローカル LLM: 全データ可 *)

NBGetProviderMaxAccessLevel["anthropic"]   (* 0.5 *)
NBGetProviderMaxAccessLevel["openai"]      (* 未登録プロバイダーは 0.5 を返す *)
```

パッケージ初期化時、`$iProviderMaxAccessLevel` には以下のデフォルト値が事前登録されます。ユーザーが `NBSetProviderMaxAccessLevel` で既に該当プロバイダーを設定済みの場合はそちらが優先され、backfill は行われません。

| プロバイダー | デフォルト MaxAccessLevel |
|---|---|
| `"claudecode"` | 0.5 |
| `"anthropic"` | 0.5 |
| `"openai"` | 0.5 |
| `"zai"` | 0.25 |
| `"kimi"` | 0.25 |
| `"lmstudio"` | 1.0（ローカル実行） |
| `"freetoken"` | 1.0（ローカル実行、VRAM 超え MoE 用推論サーバ） |
| `"llamacpp"` | 1.0（ローカル実行、llama.cpp `llama-server`） |

`"freetoken"` と `"llamacpp"` はいずれも `lmstudio` と同様のローカル実行プロバイダーとして扱われるため、MaxAccessLevel は 1.0 です。対応する API キーマッピングについては[ローカル LLM API キー (LM Studio 等)](#ローカル-llm-api-キー-lm-studio-等)を参照してください。

`"llamacpp"` は 2026-08-29 に追加されました。未登録のまま放置すると `NBGetProviderMaxAccessLevel` の既定値 0.5 に落ちてしまい、SourceVault 側の TrustCeiling も 0.5 に丸められて秘密データを渡せなくなる不具合があったため、`lmstudio` / `freetoken` と同じ 1.0 で事前登録されるようになりました（LAN 上の別ホストであっても、自宅内の信頼機器として運用する前提です）。

### NBGetAvailableFallbackModels

指定アクセスレベルで利用可能なフォールバックモデルのみを返します。`MaxAccessLevel >= accessLevel` のプロバイダーのモデルだけが含まれます。

```mathematica
NBGetAvailableFallbackModels[0.5]   (* anthropic / openai 等クラウドモデルを含む *)
NBGetAvailableFallbackModels[1.0]   (* lmstudio 等ローカルモデルのみ *)
```

### NBProviderCanAccess / NBModelCanHandleAccessLevel

プロバイダーまたはモデル指定が指定アクセスレベルのデータを扱えるかを返します。

```mathematica
NBProviderCanAccess["anthropic", 0.5]   (* True *)
NBProviderCanAccess["anthropic", 1.0]   (* False — MaxAccessLevel 0.5 のため *)

NBModelCanHandleAccessLevel[{"lmstudio", "qwen3-30b", "http://127.0.0.1:1234"}, 1.0]
(* True (localhost のため base=1.0 がそのまま適用される) *)
NBModelCanHandleAccessLevel[{"anthropic", "claude-opus-5"}, 1.0]
(* False *)
```

`modelSpec` には `{provider, model}`、`{provider, model, url}`、文字列、または `Automatic`（常に `True`）を指定できます。`{provider, model, url}` 形式で `provider` がローカル LLM プロバイダー（後述）かつ `url` が localhost 以外を指す場合、実際に使われる上限は下記の「ローカル LLM の接続距離によるアクセスレベル強制制限 (rule 107)」で計算される実効値（`NBLocalLLMEffectiveMaxAccessLevel`）に置き換わります。単なる `{provider, model}`（url なしの2要素形式）は従来どおり登録された MaxAccessLevel でのみ判定されるため、この距離制限は適用されません。

### NBModelProviderName

modelSpec からプロバイダー文字列を取り出します。

```mathematica
NBModelProviderName[{"anthropic", "claude-opus-5"}]   (* "anthropic" *)
NBModelProviderName["claude-opus-5"]                  (* "claude-opus-5" — 文字列はそのまま *)
```

### ローカル LLM の接続距離によるアクセスレベル強制制限 (rule 107)

2026-08-29 に追加された機能です。`lmstudio` / `freetoken` / `llamacpp` のようなローカル LLM プロバイダーに PrivacyLevel 1.0（機密データ含む）を渡してよいのは、「その LLM が本当に自機（localhost）で動いている」という前提があるからです。この前提が成立しない接続先（別サブネット・判定不能なホスト名など）に対して、`provider` に登録された MaxAccessLevel（通常 1.0）をそのまま適用してしまうと、実際には信頼できない別ホストに秘密データが流出しかねません。rule 107 はこの穴を塞ぐために、接続先 URL の「距離」を判定し、必要に応じてアクセスレベルの上限を機械的に引き下げます。

判定対象となるローカル LLM プロバイダーの既定集合は `lmstudio` / `freetoken` / `llamacpp` / `ollama` / `localai` / `koboldcpp` / `textgenwebui` / `local` です（内部変数 `$iLocalLLMProviders`）。クラウドプロバイダー（`anthropic` / `openai` 等）にはこの制限は適用されません。クラウドプロバイダーは別途 0.5 や 0.25 という MaxAccessLevel の上限を持っており、rule 107 でそれをさらに下げると既存の挙動を壊してしまうためです。

#### NBLocalLLMURLProximity

接続先 URL のホスト部分を判定し、`"Localhost"` | `"SameSubnet"` | `"Remote"` | `"Unknown"` のいずれかを返します。

```mathematica
NBLocalLLMURLProximity["http://127.0.0.1:1234"]      (* "Localhost" *)
NBLocalLLMURLProximity["http://localhost:1234"]      (* "Localhost" *)
NBLocalLLMURLProximity["http://[::1]:8080"]          (* "Localhost" *)
NBLocalLLMURLProximity["http://192.168.1.50:1234"]   (* "SameSubnet" — 自機の IP と第3オクテットまで一致する場合 *)
NBLocalLLMURLProximity["http://203.0.113.9:1234"]    (* "Remote" *)
NBLocalLLMURLProximity["http://my-llm-box:1234"]     (* "Unknown" — ホスト名や IPv6 は判定不能 *)
```

- 判定は `127.*` / `localhost` / `::1` / `0.0.0.0` を `"Localhost"` とみなします。
- サブネット判定は自機の全 IPv4 アドレス（loopback・link-local を除く）と接続先ホストの、第3オクテットまで（`/24` 相当）の一致で行います。
- ホスト名・IPv6 アドレスなど IPv4 リテラルとして判定できないものはすべて `"Unknown"` として扱われ、安全側（後述の Remote 相当の扱い）に倒れます。

#### NBLocalLLMEffectiveMaxAccessLevel

`provider` と接続先 `url` から、距離を勘案した実効的な最大アクセスレベルを返します。

```mathematica
NBLocalLLMEffectiveMaxAccessLevel["lmstudio", "http://127.0.0.1:1234"]
(* 1.0 — localhost なので登録値 (base) がそのまま適用される *)

NBLocalLLMEffectiveMaxAccessLevel["lmstudio", "http://192.168.1.50:1234"]
(* NBSubnetTrustActive[] が False なら 0.25（$NBRemoteLocalLLMAccessCeiling）に強制限定される *)

NBLocalLLMEffectiveMaxAccessLevel["lmstudio", "http://192.168.1.50:1234"]
(* NBSetSubnetTrust[True] 済みで、かつ IP が変化していなければ base (1.0) がそのまま返る *)

NBLocalLLMEffectiveMaxAccessLevel["anthropic", "http://203.0.113.9"]
(* 1.0 を渡しても anthropic はローカル LLM プロバイダーではないため base (0.5) がそのまま返る（距離制限は適用されない） *)
```

判定ロジックは以下のとおりです。

1. `provider` がローカル LLM プロバイダー（`$iLocalLLMProviders`）でなければ、そのまま `NBGetProviderMaxAccessLevel[provider]`（base）を返します。
2. `url` が未指定・空文字列の場合も距離を語れないため base をそのまま返します（`url` を渡す責任は呼び出し側にあります）。
3. `NBLocalLLMURLProximity[url]` が `"Localhost"` なら base をそのまま返します（localhost はそもそもサブネットの問題ではないため、後述の `NBSetSubnetTrust[False]` にしてもここは変わりません）。
4. `"SameSubnet"` かつ `NBSubnetTrustActive[]` が `True` の場合のみ base を返します。
5. それ以外（`"Remote"` / `"Unknown"`、または `"SameSubnet"` だが未信用）の場合は `Min[base, $NBRemoteLocalLLMAccessCeiling]`（既定 0.25）に強制的に引き下げます。

引数の型が不正な場合は保守的に `0.25` を返します。

#### $NBRemoteLocalLLMAccessCeiling

localhost・信用済み同一サブネット以外のローカル LLM に対する、強制アクセスレベル上限です。既定値は `0.25`。rule 107 の中核となる定数です。

```mathematica
$NBRemoteLocalLLMAccessCeiling
(* 0.25 *)

(* 上限をさらに厳しくする場合 *)
$NBRemoteLocalLLMAccessCeiling = 0.1;
```

#### NBSetSubnetTrust / NBSubnetTrustActive / $NBTrustCurrentSubnet

同一サブネット上のローカル LLM を「今この場で人間が判断して」信用するための、セッション限定のトグル API 群です。

```mathematica
(* このセッション（カーネル）に限り、現在のサブネットを信用する *)
NBSetSubnetTrust[True]

(* 信用が今も有効かを確認する *)
NBSubnetTrustActive[]
(* True — 前回 NBSetSubnetTrust[True] 時点の自機 IP 集合と現在の IP 集合が一致している場合 *)

(* 信用を取り消す *)
NBSetSubnetTrust[False]
```

- **既定値は `False`**（同一サブネット一致だけでは信用しない）。同一サブネットに接続先の LLM がいるという事実だけでは信頼の根拠にならないためです（別 LAN や悪意ある機器が同じ IP を名乗るサーバがあり得る）。よって既定では `NBLocalLLMEffectiveMaxAccessLevel` は同一サブネットでも `$NBRemoteLocalLLMAccessCeiling` に落ちます。人間がその場で判断して明示的に `NBSetSubnetTrust[True]` にする必要があります。
- **クラウド provider には適用されない**: `anthropic` / `openai` 等はそもそもこの距離判定の対象外です。サブネットトグルを「信用しない」にしてもここは不変です。
- **自動失効（IP 変化検知）**: `NBSetSubnetTrust[True]` を呼んだ時点の自機 IP 集合（loopback・link-local を除く IPv4 集合）を記録し、`NBSubnetTrustActive[]` を呼ぶたびに現在の IP 集合と比較します。IP 集合が変化していたら、別のネットワークへ移動したとみなして自動的に信用を失効させ `False` を返し、`NBSubnetTrustActive::revoked` メッセージを発行します。ノート PC を Mathematica を起動したまま別のサブネットへ持ち出す運用に対応するための保険です。
- **永続化禁止（最重要）**: `$NBTrustCurrentSubnet` はセッション（カーネル）限りの値であり、ノートブックの TaggingRules や設定ファイルに保存してはいけません。保存すると、そのノートブックを別のネットワークで開いた瞬間に「信用する」が黙って復活してしまい、この仕組みが防ごうとしている攻撃そのものを通してしまいます。カーネル起動のたびに `$NBTrustCurrentSubnet` は `False` に戻ります。

#### NBModelCanHandleAccessLevel との統合

`NBModelCanHandleAccessLevel[modelSpec, accessLevel]` は、`modelSpec` が `{provider, model, url}` の3要素形式（url 付き）の場合、内部で `NBLocalLLMEffectiveMaxAccessLevel[provider, url] >= accessLevel` を評価します。呼び出し側（claudecode 等）が解決済みの URL を渡す責任を負います。`{provider, model}` の2要素形式では従来どおり `NBProviderCanAccess` による登録値ベースの判定のみが行われ、rule 107 の距離制限は適用されません。

---

## ノートブックモデル選択と信頼ローカルサーバー管理

（本セクションは今後追記予定です。）

---

## SourceVault との統合とパス参照 API

（本セクションは今後追記予定です。）

---

## その他のユーティリティ

### 利用者が設定するグローバル変数

以下の2つは公開文脈 `NBAccess`` に名前だけが宣言されている（usage は無い）変数で、**利用者（または呼び出し側パッケージ）が自分で値を設定する**ものです。

- `$ClaudeAllowPlaintextExternalJobDebug`
- `$NBAccessPolicyVersion`

これらは本体や他パッケージ、テストが参照する前に名前を確実に `NBAccess`` に置くために、公開部で先に作成されています（評価はされません）。値の意味・設定方法は、設定する側のパッケージ（[claudecode](https://github.com/transreal/claudecode) 等）の取り決めに従ってください。

```mathematica
(* 利用者側で値を設定する例（値の意味は呼び出し側パッケージの規約に従う） *)
$NBAccessPolicyVersion = "2026-10";
```

### シンボルの文脈 (NBAccess`) に関する注意

2026-09-30 の復元作業で、公開部（`BeginPackage` 直後の `::usage` 宣言部）と `Begin["`Private`"]`、およびそれと対になる `End[]` の構成が整理されました。それ以前の版では本体内部の関数・局所変数（`$NBConfidentialCellOpts` 等、本体で `NBAccess`X` と完全修飾していた名前を含む約 1,700 個）が誤って公開文脈 `NBAccess`` に作られており、`claudecode` / `github` / `SourceVault` 等のオプション名と同名のシンボルを共有してしまう問題がありました。現在は以下のとおりです。

- `Fallback` / `PrivacyLevel` / `Integrations` / `InputText` / `Decompress` といったオプション名は、`Global`` より前に解決されるよう公開部で宣言されています。そのため、利用者やテストコードの `x` / `r` / `root` / `check` 等のローカル名が NBAccess 側のシンボルと衝突することはありません。
- 本体の内部関数は `NBAccess`Private`` に閉じられ、`NBAccess`` 側から見える名前は公開 API のみになります。
- `NBAccess`Private`...` を参照する本体・テストの記述も、正しい文脈へ解決されます。

---

## クラウド公開宣言とノートブックキャッシュ修復

（本セクションは今後追記予定です。）

---

## [実験的] ノートブックファイルのセル操作

閉じた `.nb` ファイルを対象に、開いて読み書きして閉じるための API 群です（`NBFileOpen` / `NBFileClose` / `NBFileSave` / `NBFileReadCells` / `NBFileReadAllCells` / `NBFileWriteCell` / `NBFileWriteAllCells` / `NBFileSpec` / `NBFileReadCellsInRange` / `NBSplitNotebookCells` / `NBMergeNotebookCells` 等）。秘匿セルの有無に関わらず、`claudecode.wl` 等の上位層から `.nb` ファイルを直接 `NotebookOpen` / `NotebookGet` などで開いてはならず、必ず `NBFileOpen` を経由します。

```mathematica
nb2 = NBFileOpen["C:\\path\\to\\file.nb"];     (* 非表示で開く。失敗時は $Failed *)
cells = NBFileReadCells[nb2, PrivacySpec -> <|"AccessLevel" -> 0.5|>];
NBFileWriteCell[nb2, 3, "This is a pen."];
NBFileSave[nb2, "C:\\path\\to\\translated.nb"];
NBFileClose[nb2];
```

### 既に開いているノートブックの機密セル判定（2026-10-10）

ファイル単位で機密セルの有無を調べる際（`NBFileSpec` の PrivacyLevel 判定など）、対象ノートブックが**既に FrontEnd で開かれている**場合の読み取り経路が次のように変わりました。

- **未保存の編集がない場合: ファイルを読む。** ウィンドウに未保存の編集が無ければ、保存済みファイルとウィンドウは同じセルを持つため、ファイルを直接読んでも機密セルの見落としは生じません。
- **未保存の編集がある場合、または状態が不明な場合: 従来どおり FrontEnd 経由で読む。** ファイルを読むとウィンドウ上の未保存の機密セルを過少に報告するおそれがあるため、厳しい側（FE 経路）に倒します。

この変更の理由は次のとおりです。FE 経路はセルごとに `iResolveCell` + `NotebookRead` の往復を行うため、73MB のスライドデッキのような巨大ノートブックでは FrontEnd を長時間占有します。パレットのクラウドボタン（`NotebookSave` → `SourceVaultIndexNotebook` の `ForceReindex` → `NBFileSpec`）の直後には、この共有 tick の FE 問い合わせがその最中に割り込み、FrontEnd と claudecode のカーネルが互いに待ち合って固まる事象が起きていました。保存直後（未保存編集なし）はファイル読み取りに切り替えることでこれを避けています。

未保存かどうかの判定には内部述語 `iNBFileOpenNotebookSavedQ[nb]` を使います。

- `NotebookInformation[nb]` の `"ModifiedInMemory"` が `False` の場合のみ「保存済み」（`True`）とみなします。`CurrentValue[nb, "DocumentModified"]` は常に `$Failed`（15.0）になるため使いません。
- 取得に失敗した場合・値が不明な場合は「編集済み」として扱い、呼び出し側が FE 経路（厳しい側）を選びます。

### NBFileLoadSlim と $NBSlimNotebookThresholdMB

`NBFileLoadSlim[path]` は、`.nb` ファイルを Notebook 式として読む際に、パース前に重いグラフィックスの payload を取り除いて（slim 化して）読み込みます。大きな計算ノート（例: 数 MB〜10 MB 級）をグラフィックスごと丸ごと `Import` すると極端に重くなるため、構造・スタイル・TaggingRules・テキストはそのまま保ち、グラフィックスだけを不活性な文字列に置き換えます。

```mathematica
r = NBFileLoadSlim["C:\\path\\to\\big.nb"];
r["Slimmed"]    (* 実際に剥離したか *)
r["Assets"]     (* {<|"AssetId", "Kind", "Chars"|>, ...} *)
```

返り値は `<|"Status", "NotebookExpr", "Path", "Slimmed", "Assets", "OriginalChars", "SlimChars"|>` です。

- 剥離された payload は、式の中で `"<<SVAsset:id>>"` という不活性な文字列に置き換わります。
- `$NBSlimNotebookThresholdMB`（既定 `5`）以下のファイルは剥離せずそのまま読みます（`"Slimmed" -> False`）。`0` にすると全ノートブックを剥離し、`Infinity` にすると剥離を無効化します。
- 剥離後の式がパースできない場合は、原文のパースにフォールバックします。

```mathematica
$NBSlimNotebookThresholdMB = 10;       (* 10 MB を超えるものだけ剥離 *)
$NBSlimNotebookThresholdMB = Infinity; (* 剥離を無効化 *)
```

### 剥離した式は保存できない（書き込み保護）

**剥離済みの式を保存すると、図のデータが `<<SVAsset:id>>` に置き換わったまま失われます**（実例: 9.2 MB の計算ノートが `NBSetCloudPublishable` で 322 KB になった）。この事故を防ぐため、2026-10-02 に次の保護が入りました。

- **読み込みの分離**: 読んだ式を**書き戻す**用途の関数（`NBWriteHeader` / `NBClearCloudPublishable` / セル・todo の書き込み）は、内部の書き込み用ローダ `iNBFileLoadAsExprForWrite` を経由します。これは slim 化を行わず、常にグラフィックスを含めて丸ごと読み込む平文ローダ（`iNBFileLoadAsExprPlain`）に委譲します。一方、読み取り専用の用途（分類・要約など）は従来どおり `NBFileLoadSlim` を使えます。
- **書き込み拒否（二重の安全弁）**: 書き込み前に、内部述語 `iNBSlimmedExprQ` が式中に `"<<SVAsset:"` で始まる文字列が残っていないかを検査します。残っている場合は保存せず、次の Association を返します（ファイルは変更されません）。

```mathematica
<|"Status" -> "Failed", "Reason" -> "SlimmedExpression", "Path" -> abs,
  "Message" -> "refusing to save a notebook whose graphics payloads were stripped (<<SVAsset:...>>); load it in full before writing"|>
```

読み取り専用に `NBFileLoadSlim` で得た式を自前で書き戻そうとしない限り通常は発生しませんが、`"Reason" -> "SlimmedExpression"` が返った場合は、ノートブックを剥離なしで読み直してから書き込んでください。

---

## ClaudeRuntime との統合

（本セクションは今後追記予定です。）

---

## ClaudeTestKit との連携

（本セクションは今後追記予定です。）

---

## 後方互換性

（本セクションは今後追記予定です。）
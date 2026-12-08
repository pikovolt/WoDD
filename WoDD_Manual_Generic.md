# WoDD 運用マニュアル（汎用）

- **Type:** Operations Manual
- **Status:** Draft v0.1
- **対象:** AI エージェントと WoDD を使って開発作業をする人（使うツールは問わない）
- **対応する原則:** `WoDD_Reference.md`（Draft v0.2）

---

# 1. このマニュアルについて

このマニュアルは、WoDD を実際の作業でどう進めるかについて、推奨と例をまとめたもの。特定の AI エージェントやツールに依存しない書き方にしている。

| 文書 | 内容 |
|---|---|
| `WoDD_Reference.md` | WoDD の原則集。概念、原則、理由（なぜそうするか） |
| `WoDD_Manual_Generic.md`（本書） | 進め方の推奨と例。各段階で AI に任せること、人間が判断すること、記録の形式の例 |
| 各プロジェクトのマニュアル | そのプロジェクトでの実装（使うツール、コマンド、設定、固有の規則） |

優先順位は次のとおり。

- 原則（Reference）が最上位。本書と Reference が食い違うときは、Reference を優先する。
- 本書の内容は推奨であり、必須ではない。プロジェクトの事情に合わせて変えてよい。
- プロジェクトでの実際の動作は、そのプロジェクトの定義（AI への指示ファイルなど）を正とする。

本書の読み手は、人間と AI の両方。原則の説明は Reference の章を参照し、本書では繰り返さない。

---

# 2. 始める前に決めること

次のことは、WoDD の原則では決めていない。プロジェクトで決め、プロジェクトの記録か、AI への指示に書いておく。

| 項目 | 決めること | 例 |
|---|---|---|
| 記録の置き場所と名前 | Workstream の記録を置くディレクトリと、ファイル名 | `plans/<workstream>/`、`Plan/<workstream>/` |
| ID の形式 | Task と Decision の ID | Task: `P2-003`（Phase ごとの番号）、`T012`（Workstream 内の通し番号）。Decision: `D004` |
| AI に原則を渡す方法 | AI が作業のたびに WoDD の要点を読めるようにする | プロジェクトの指示ファイル（例: `AGENTS.md`）に要点を書き、Reference の場所を示す |
| 記録の言語と見出し | 記録を書く言語と、見出しを固定するか | 本文は日本語、見出しは英語のまま固定する |
| 人間の判断と承認の記録 | Phase の結論、Scope の変更、外部に影響する操作などを、人間がどこで承認したかを残す場所 | Phase Review、PR のレビューコメント |
| 確認の手段 | Gate を確かめる方法と、別の視点で確かめる方法 | テストの実行コマンド、作業していない別のセッション |

---

# 3. 標準の流れ

```text
Workstream を作る
    │
    ▼
Phase を始める（Goal と Scope を決める）
    │
    ▼
Fieldwork（現状を確認する。設計はしない）
    │   判断に影響する Unknown が残る → 計画に進まず、Fieldwork を続ける
    ▼
Characterize（既存の挙動を守る必要があるとき）
    │
    ▼
Scope を確かめ、Task を追加する
    │
    ▼
Task を1件ずつ実行する
    │
    ▼
Phase Review
    │   continue / revise → 同じ Phase で作業を続ける
    │   complete          → 次の Phase を始める
    │   stop              → 中止
    ▼
Workstream の完了を確認する

Decision は、どの段階でも、判断が出たら記録する
```

この流れは一方通行ではない。新しい事実が見つかったら、Fieldwork に戻ってよい（Reference §19）。

## 3.1 人間が判断すること

| 段階 | 人間が判断すること |
|---|---|
| Workstream を作る | Goal、Context、Scope、Non-goals、Unknowns、Completion Criteria を AI に伝える。答えなかった項目は空のまま残す |
| Phase を始める | Phase の Goal、Scope、Non-goals、Phase Gate を AI に伝える |
| Fieldwork | 残った Unknown が次の判断に影響するか。影響するなら計画に進まない |
| Characterize | 観測した各挙動を、守るもの（Preserve）にするか、変更候補（Change Candidate）にするか |
| Task を追加する | 何を Task にするか。Task の大きさ（Reference §13） |
| Task を実行する | 報告された Scope 外の必要を、別の Task にするか、将来候補にするか |
| Phase Review | 結論（complete / continue / revise / stop）に同意するか |
| Workstream の完了 | Workstream を完了とするか |
| どの段階でも | 目的、Scope、権限、安全境界の変更。外部に影響する操作の実行 |

---

# 4. 各段階の進め方

各段階で AI に任せること、させないこと、報告の形を示す。各段階の定義と終わりの条件は、Reference の該当する章を参照する。

## 4.1 Workstream を作る

- **AI に任せること**: 記録のひな形を用意する（すでにあるファイルは上書きしない）。人間が答えた Goal などを書く。
- **させないこと**: Known Facts を推測で書くこと。Task を作ること（Fieldwork より先に Task を作らない）。
- 既存の挙動を守る必要があるなら、Phase 1 に Characterization の欄を用意する。

## 4.2 Phase を始める

- Goal、Inputs、Scope、Non-goals、Phase Gate を、人間の指示と前の Phase Review から書く。
- 前の Phase から持ち越す未解決事項は、何をどの状態で引き継ぐかを Carry-over に短く書く（Reference §11）。詳細は1か所に置き、そこを参照する（例は §8.3）。
- Fieldwork や Characterization が不要なら、理由をつけて「N/A」と書く。

## 4.3 Fieldwork

- **AI に任せること**: 次の判断に必要な事実（コード、テスト、実行結果、依存、環境、文書、履歴）を集める。広い範囲を読む調査は、別のセッションや調査用のエージェントに分けてもよい。記録は Facts（根拠つき）/ Unknowns / Observations / Candidate Boundaries に分ける（Reference §8.2）。小さいうちは Phase の overview に書き、大きくなったら別ファイルに移す。
- **させないこと**: 設計すること。計画を正当化するための調査（Reference §20）。
- **終わりの条件**: Reference §8.3。
- **報告の形**: Gate を満たしたか、残った Unknown、記録した場所。

## 4.4 Characterize

- **AI に任せること**: 変更する対象の、いまの挙動を観測する。挙動ごとに、条件、観測結果、分類（Preserve / Change Candidate / Unknown）、確認の方法（再現の手順など）を書く。
- **させないこと**: コードを変えること。Change Candidate を直すこと。
- **終わりの条件**: Reference §9.5。
- **報告の形**: Fieldwork と同じ。

## 4.5 Task を追加する

- Fieldwork と Characterize の結果に照らして、Phase の Scope を確かめてから追加する（Reference §19）。
- Purpose、Change、Scope、Gate を書く。Gate は観測できる結果で書き（§5.1）、主な Gate は1つにする。2つ目の Gate が要るなら、Task を分ける。

## 4.6 Task を実行する

1回に1件だけ実行する。

- **AI に任せること**: その Task、Phase の Scope と Non-goals、Task が依存する Decision を読む。その Task の Change だけを、Scope の中で行う。いま実行して得た根拠（実行結果、テストの出力、ファイルの確認）で Gate を確かめ、確かめられたときだけ Task の Gate にチェックを入れる。
- **させないこと**: Change Candidate を直すこと。Scope 外の変更（実装せずに報告させる）。Phase Gate、Phase Review、Decision を書き換えること（Decision がおかしいと思ったら、報告させる）。次の Task に自動で進むこと。
- **報告の形**:
  - Changed: 変更したもの
  - Gate: met | not met | unconfirmed と、その根拠
  - Out of Scope / Unresolved: 該当する項目、またはなし

## 4.7 Decision を記録する

- 記録する対象は Reference §14。ふつうの実装上の選択は記録しない。
- 置き換えるときは、新しい Decision を追加する。古い Decision は、Status に置き換え先を示すほかは書き換えない（Reference §14、§15。表記の例は §5.2）。

## 4.8 Phase Review と Workstream の完了確認

- **別の視点で再確認する**: 作業していない別のセッションやエージェントに、Gate、Scope、Decision、前の Review の Unresolved を、いまの状態で確かめさせる。作業者の結論や、作業の要約は渡さない。確認する側には結論（complete など）を出させず、項目ごとに confirmed / contradicted / not-re-run / unknown と根拠を返させる。
- **Review を書く**: 項目は Reference §16。すべての Task が終わっても、それだけでは complete にしない。Phase Gate へのチェックは、complete と結論した Review でだけ入れる。
- **Workstream の完了確認**: Reference §18 の各項目を、根拠つきで確かめて報告する。Workstream の記録の更新は、人間が同意してから行う。

---

# 5. 記録の書き方

## 5.1 要点

- Facts には確認済みのことだけを書き、それぞれに根拠を示す。推測は Facts に書かない（Reference §5.2、§8.2）。推測を残すなら、推測だと分かる形で Unknowns か Observations に書く。
- Unknown は推測で埋めず、完了扱いにしない（Reference §5.8、§9.3、§21）。
- Characterization は観測した現状であり、承認した仕様ではない。Change Candidate はついでに直さない（Reference §9）。
- Gate は、活動ではなく結果で書く（「テストを実行する」ではなく「テストが通る」）。
- 記録は最小限にする（Reference §5.9）。Task の実行中に記録するのは、計画になかったことと、それによって生じた新しい Decision だけにする。計画どおりに進んだことは、Task の Gate と、Review の1行で足りる。

## 5.2 形式の例

以下は形式の例。見出しの名前、順序、ID の形式は、プロジェクトで変えてよい。各項目の意味は Reference の章を参照する。

### Workstream の記録（Reference §7）

```markdown
# <workstream>

## Goal

## Context

## Scope

## Non-goals

## Known Facts

## Unknowns

## Completion Criteria

## Current Phase
```

### Phase の記録（Reference §11）

```markdown
# Phase N — <name>

## Goal

## Inputs

## Scope

## Non-goals

## Carry-over

## Fieldwork

## Characterization

## Phase Gate
```

Carry-over の書き方は §4.2。最初の Phase なら「なし」と書く。

### Fieldwork の記録（Reference §8.2）

Phase の記録の Fieldwork に書くか、大きくなったら別ファイルにする。

```markdown
## Fieldwork

### Facts

- <確認できた事実>（根拠: <ファイル:行>、または <コマンドと結果>）

### Unknowns

- <まだ確認できていないこと>

### Observations

- <設計判断に影響しそうな観測事項>

### Candidate Boundaries

- <現在見えている変更境界の候補>
```

根拠は、上の例のように Fact ごとに付けても、Evidence の節にまとめてもよい。

### Characterization の記録（Reference §9）

```markdown
# Characterization — <target>

観測した挙動であり、仕様ではない。

| ID | Condition | Observed | Class | Evidence |
|---|---|---|---|---|
| C-01 | <条件> | <観測結果> | Preserve | <再現・確認の方法> |

Class: Preserve | Change Candidate | Unknown

## Change Candidates (not changed in this workstream)
```

### Task の記録（Reference §12）

```markdown
# Phase N Tasks

## P1-001 — <name>

### Purpose

### Change

### Scope

### Gate

- [ ] <観測できる結果>
```

ID の例は `P1-001`（Phase ごとの番号）。Workstream 内の通し番号（`T001`）でもよい。

### Decision の記録（Reference §14）

```markdown
# Decisions

## D001 — <decision>

### Decision

### Reason

### Evidence

### Revisit when

### Status

active
```

表記の例: D001 を D003 で置き換えたときは、D001 の Status を `superseded by D003` とする。

### Phase Review の記録（Reference §16）

```markdown
# Phase N Review

## Result

## Evidence

## Unresolved

## Future Candidates

## Unexpected Findings

## Decision Recheck

## Scope Check

## Conclusion

## Next
```

- Unresolved には、未確認・未解決の事項を書く。それぞれに、行き先（例: `→ P2-004`）か、決着させずに残す理由を書く。
- Future Candidates には、Scope 外で見つかったことを書く。Phase の完了は妨げない（Reference §16）。
- Decision Recheck は、Decision ごとに1行で書く（例: `- D001: keep`、`- D002: revise`、`- D003: unresolved`）。

---

# 6. 深さの使い分け

WoDD は、記録を少なく保つ使い方も、細かく残す使い方も認めている（Reference §5.9、§10、§24）。どこまで深くするかは、仕事ごとに選ぶ。

## 6.1 何で選ぶか

主に、次の2つで選ぶ。

- **不確かさ**: 現状や外部の挙動が、どれだけ分かっていないか
- **失敗したときのコスト**: 誤りが、安全性、データ、利用者、手戻りにどれだけ響くか

| 状況 | 進め方の例 |
|---|---|
| 不確かさが小さく、失敗しても安くやり直せる | Phase 1つに Fieldwork → Characterize → Task → Review を収める。Fieldwork と Characterization は Phase の記録に短く書く |
| 不確かさが大きい、または失敗のコストが大きい | Fieldwork、Characterize、計画、実装を別の Phase に分ける。Fieldwork と Characterization は別ファイルにする。観測と根拠の記録を厚くする（§8） |

## 6.2 途中で深さを変える

- 不確かさが下がったら、記録を薄くしてよい。たとえば、調査の Phase は厚くし、仕様が固まった後の実装の Phase は薄くする。
- 新しい事実で不確かさが上がったら、深くする。Fieldwork に戻ってよい（Reference §19）。

## 6.3 判断の手がかり

調べるか、記録するかに迷ったら、次を問う。

- 省くと、どの判断や Gate が妨げられるか
- 結果によって、判断が変わるか
- 既存の根拠、静的な確認、オフラインの検証で代わりにならないか
- 追加の時間、実機の操作、人間の手間に見合うか

## 6.4 見極めは外れる前提で進める

どの手法を、どの深さで、いつ使うかの見極めは難しい。最初から正しく判断できるとは限らない。外れたことに早く気づいて、直せればよい。

- 調べないと決めたことや、延期したことにも、理由と、見直す条件を残す。
- 新しい事実が出たら、延期した調査を戻す。作り込みすぎた仕組みは縮める。
- Phase Review で、深さが合っていたかも見直す。

---

# 7. 人間の確かめ方

AI は、前提を黙って補って進む。人間がそれを見ないままだと、人間と AI の認識がずれる。WoDD の記録は、その前提を見える形にする。後の AI の判断や回答も、この記録を正本として行わせる。

人間は、記録を全部読まなくてよい。質問して確かめればよい。

## 7.1 質問だけでは足りない点

| 弱点 | 内容 |
|---|---|
| 気づいていないことは質問できない | AI が黙って置いた前提は、人間が気づかないからこそ危ない |
| 答えが質問の仕方に引っ張られる | 「〜で問題ないよね？」と聞くと、AI は同意しやすい。要約の段階で、但し書きが消えることもある |
| 書いた AI に聞くと、自己確認になる | 書いた側と同じ見方で答えるので、誤りが一貫したまま返ってくる |

## 7.2 対策

1. **AI に前提を自分から出させる。** 質問の例:
   - 「この判断で、外れたら結論が最も大きく変わる前提を3つ挙げて」
   - 「私がまだ質問していないが、確認すべき点は何か」
   - 「推測のまま置いている前提と、確認済みの事実を分けて示して」
2. **根拠の原文を引用させる。** 結論ではなく、どの記録の何節に書いてあるかを、原文の引用つきで答えさせる。引用された数行だけを、人間が原文で確かめる。
3. **重要な判断は、別の視点で確かめる。** 作業していない別のセッションやエージェントに、記録と現物を照らし合わせて確かめさせる。作業者の結論や要約は渡さない（§4.8）。

---

# 8. 精密な適用の例

不確かさも失敗のコストも大きい作業で、WoDD を深く適用した例を示す。実際のプロジェクトでの適用を、固有名を外して一般化した。いずれも必須ではない。

## 8.1 状況

- 外部システムの実際の挙動（一覧取得のページの大きさ、応答から行が欠ける条件など）が分からない。
- 実機を操作できる機会は限られ、操作のたびに人間の承認が要る。
- 取得の漏れが、権限の確認や公開状態の判定など、安全に関わる判断に響く。

## 8.2 行ったこと

| 工夫 | 内容 |
|---|---|
| Phase を分ける | Fieldwork、Characterize、計画（仕様の決定）、実装と回帰を、それぞれ独立した Phase にした |
| 基準を固定する | 調査の基準にするコミットを固定し、各 Phase の着手時に差分を確かめた。開発中のコード、実機に配備されているもの、現在の実機の状態を区別した |
| 観測に予算と承認を決める | 実機の観測は読み取りだけにした。回数、時間、応答の大きさの上限と、中止する条件を先に決めた。観測用のスクリプトを固定し、人間の承認を1回得てから一括で実行した。人間がコマンドを打っては結果を AI に渡す往復を減らした |
| 記録を寿命で分ける | 観測の原本（変更しない）、Workstream を超えて再利用する知識、計画と判断を、別の場所に置いた |
| 調査対象を目的への寄与で分ける | 調査対象を「不可欠 / 補助 / ついで / 延期」に分け、新しい事実が出たら分類を入れ替えた |
| 事実の種類を区別する | 実測、静的な確認（ソースの読解）、推定を区別した。確かめられなかったことは、Unknown のまま次の Phase に引き継いだ |
| 評価と承認を分ける | AI による Gate の評価と、人間による採用・移行の承認を、別々に記録した |

## 8.3 未解決事項の申し送り

- 申し送ってよいのは、いまの判断を妨げない Unknown だけとした。判断を妨げるものは、優先度を下げて先送りせず、その Phase で扱った。
- 申し送る項目には、状態、いま決着させなくてよい理由、見直す条件、行き先（次の Phase か、別の課題か）を残した。書く場所は1つの管理表だけにした。
- 次の Phase の記録には、何をどの状態で引き継ぐかを1行で書いた（例:「F-05・F-08 は Unknown のまま引き継ぐ。別の権限での観測で代用しない」）。詳細は管理表を見る。

## 8.4 効果と注意

- 実装の前に、潜在的な不具合と、既存のテストが確かめていない点が見つかった。
- 延期していた確認が、新しい事実が出たことで格上げされた。延期は、切り捨てとは違う。
- 文書の量は大きく増えた。人間がすべてを読むのは現実的ではないので、§7 の確かめ方と組み合わせる。
- 不確かさが下がったら、薄くする（§6.2）。

---

# 9. 運用の調整（参考例）

WoDD の原則は、現場ごとの運用ルールまでは決めない。記録の更新の仕方や、調査の優先度の付け方など、現場で調整した運用は、そのプロジェクト側に理由とともに書く。以下は参考例。

- **例1: AI への定義に規則を加えた。** あるリポジトリでは、作業中の記録が Workstream 全体の記録に積み上がり、肥大した。そこで「作業中は Workstream 全体の記録に追記しない」「1か所に書いて、他は参照する」という規則を、AI への定義に加えた。
- **例2: 計画の索引に運用ルールをまとめた。** 別のプロジェクトでは、記録の更新の仕方（Gate のチェックだけを更新し、上位の記録に進捗を転記しない）と、自動化の範囲（AI が一括で行うことと、人間が判断することの線引き）を、計画の索引ファイルにまとめた。

2つの例は、別々に同じ趣旨の規則にたどり着いている。ただし、こうした規則が要るかどうかは、記録の量や階層の深さによって変わり、記録が1つのファイルに収まる仕事では要らない。規模によって要否が変わる規則は、原則には入れず、プロジェクトの定義に置く。

---

# 10. 困ったとき

| 場面 | 対処 |
|---|---|
| Fieldwork の後も、判断に影響する Unknown が残っている | 計画（Task の追加）に進まない。Fieldwork を続けるか、Unknown を人間が判断する |
| Task の途中で、Scope 外の変更が必要だと分かった | AI は実装せずに報告する。別の Task にするか、Review の Future Candidates に回す |
| Characterization で見つけた不具合を直したい | Change Candidate のまま、この Workstream では直さない。直すなら、別の Task か Workstream として Scope に入れる |
| 以前の Decision が合わなくなった | Revisit when に当たるかを確かめ、新しい Decision で置き換える（§4.7） |
| Task が大きい（Gate が2つ以上要る） | Task を分ける |
| Review の結論が continue / revise になった | 同じ Phase で Task を追加・修正し、もう一度 Review する |
| 記録が多くて、全部は読めない | 全部を読まず、質問で確かめる（§7） |
| どこまで調べればよいか分からない | §6.3 の手がかりで判断する。外れたら直す（§6.4） |

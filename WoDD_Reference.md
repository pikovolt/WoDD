# WoDD — Workstream-driven Development

- **Status:** Draft v0.4
- **Type:** 原則集（Principles）
- **Origin:** LoDD / test_AEIOU での実践から再構成
- **関連文書:** 進め方の推奨と記録の形式の例は `WoDD_Manual_Generic.md`（運用マニュアル）にある。両者が食い違うときは本書を優先する。

---

# 1. このフレームワークについて

## 1.1 WoDDとは

WoDD（Workstream-driven Development）は、AIを利用した開発作業を、

**Workstream → Phase → Task**

の単位で仕事を整理し、各段階で必要な事実・判断・完了条件を外部化しながら、目的に応じて作業を調整するための軽量な作業フレームワークである。

WoDDは、AIの思考方法そのものを固定しない。

代わりに、

- 何を達成するのか
- 現在何が分かっているのか
- 何を変更するのか
- 何を変更しないのか
- 何をもって完了とするのか
- どの判断を後で再評価するのか

を明示する。

作業方法、作業の粒度、必要な調査や検証は、これらの境界内でAIまたは人間が判断する。

---

# 2. WoDDが解決する問題

WoDDは主に以下の問題を対象とする。

- 現状を十分確認しないまま実装を開始する
- AIの推測を既知の事実として扱う
- 暗黙の既存挙動を壊したままリファクタリングする
- 作業中にスコープが拡大する
- 必要以上の抽象化・汎用化・再設計を行う
- 目的への寄与だけを理由に、調査・検証・管理を必要以上に増やす
- 評価条件の達成や、計画どおりに進めること自体が目的になる
- Taskの完了をPhaseやWorkstreamの完了と誤認する
- 過去の設計判断が固定化され、前提が変わっても再評価されない
- 未確認事項が完了事項に紛れ込む
- AIが生成した成果を、人間が全体として再評価する地点がなくなる

---

# 3. WoDDが解決しない問題

WoDDは以下を保証しない。

- 正しいアーキテクチャを自動的に生成すること
- AIの誤りやハルシネーションを完全に防止すること
- AIのファイルアクセスを物理的に封鎖すること
- 全作業を自動化すること
- Planner / Worker / Judge 等の特定のAgent構成
- 特定の開発手法、テスト手法、言語、IDEへの依存

必要ならプロジェクト側で追加する。

---

# 4. 設計思想

> **AIの作業方法を固定するのではなく、目的・仕事の境界・判断点を明確にする。**

目的と、その目的を実現するための手段や評価条件を区別する。

WoDDの既存構造には、目的層と作業層という二つの役割がある。

- **目的層** — 何を成立させるか、どの要求と境界を維持するか、何をもって十分とするか、何を優先するかを示す。作業を導出する起点であると同時に、現在の状態、作業の価値、目的達成経路の妥当性を評価する基準である。
- **作業層** — 調査・判断・計画・実装・試行・検証などを通じて、目的達成に向けた状態遷移と認識の更新を行う。作業の選択、順序、粒度、方法、継続可否は、目的への寄与によって判断する。

両者は新しい管理階層ではなく、Workstream・Phase・Taskの既存構造における相対的な役割である。下位の目的は上位の目的を実現するために設定される。

**進捗は、作業量や計画の消化ではなく、目的の成立に向けた状態と認識の変化によって評価する。**

作業で得た事実や成果に照らし、目的と維持すべき要求を基準として、目的達成経路を見直す。作業方法や経路を変更することと、目的や要求を変更することを区別する。

WoDDでは、AIが与えられた境界と判断権限の中で作業方法を選ぶ余地を残す。

一方で、AIが苦手としやすい以下の判断を作業構造として外部化する。

- Enough — 現在の判断や目的の成立に、どこまでやれば十分か
- Scope — どこまでが今回の仕事か
- Evidence — 何を根拠としているか
- Done — 何を確認すれば、目的が成立したと判断できるか
- Revisit — いつ過去の判断を疑うか

---

# 5. 基本原則

## 5.1 Workstream Principle

ひとつのレビュー可能な目的を `Workstream` とする。

Workstreamは複数のPhaseを持つことができる。

PhaseのGoal、Scope、Decision、Gate、Taskは、Workstreamの目的に照らして設定し、その必要性と妥当性を継続的に評価する。目的と、それを具体化・実現・評価するための手段を混同しない。

下位の目的と作業は上位の目的に従属する。下位の計画や評価条件の達成自体を、上位の目的に優先しない。現在の経路より適切な目的達成経路が明らかになった場合は、承認された範囲で計画を再構成する。

作業方法や評価条件の変更は、必ずしも目的の変更を意味しない。ただし、人間が要求として指定した制約や、維持すべき既存仕様を、変更可能な手段として扱わない。

---

## 5.2 Facts before Plan

実装計画より先に、その時点の判断に必要な現状確認を行う。

推測を事実として扱わない。

この活動を **Fieldwork** と呼ぶ。

必要な事実の取得方法と時期は、判断の内容によって異なる。実装・試行・検証によって得るべき根拠まで、先行調査で確定することは求めない（§8.3、§20）。

---

## 5.3 Characterize before Change

既存挙動を維持する必要がある変更では、変更前の挙動を可能な範囲で再現可能な形にする。

この活動を **Characterize** と呼ぶ。

現在の挙動をCharacterizeすることは、その挙動を望ましい仕様として承認することを意味しない。

---

## 5.4 Explicit Scope

今回変更する範囲と、変更しない範囲を区別する。

必要性が発見されても、現在のScopeに含まれない変更は自動的に追加しない。

---

## 5.5 Phase as Decision Boundary

Phaseは単なる工程区分ではない。

**作業結果を確認し、次へ進むか、方針を変えるか、止めるかを判断する単位**である。

Taskがすべて完了しても、自動的にPhase完了とはしない。

再評価はPhase Reviewに限定しない。重要な前提の変化や、現在の作業方法の不成立が判明した場合は、Phaseの途中でも見直す（§15）。

---

## 5.6 Task as Execution Unit

Taskは、一つの意味のある目的を持ち、実行結果を独立して評価できる作業単位とする。

Taskには少なくともGateを持たせる。粒度は、必要な判断の分離と、実行・確認・再開を含む総作業コストを考慮して選ぶ（§13）。

---

## 5.7 Decisions are Revisitable

重要な判断には理由と根拠を残す。

さらに、

**どの条件が変わったら判断を再評価するか**

を可能な限り記録する。

対象は設計や仕様に限らない。重要な評価条件や作業方法に関する判断も、必要に応じて再評価する。

---

## 5.8 Evidence-backed Completion

「実装した」「AIが成功と言った」だけでは完了としない。

Gateは、対応する目的の成立を評価するための条件である。

Gateの充足性（条件を満たしたか）と妥当性（目的を適切に評価する条件か）を区別して確認する。

新しい事実によってGateの妥当性が失われた場合は、目的と維持すべき要求に照らして再評価する。達成できないという理由だけで条件を緩和してはならない。判断権限を越える変更は承認を得る。

未実施・未確認・不明は、それぞれ明示する。Gateを変更した場合も旧条件の評価結果を識別できるようにし、新しい条件に対して改めて根拠を確認する。

---

## 5.9 Minimum Necessary Structure

WoDD自身の運用や個別の作業手段を目的化しない。

作業・文書・テスト・ログ・自動化は、目的との整合性、目的への寄与性、現在行う必要性を区別して選択する。目的に寄与することだけを理由に作業を追加しない。

作業の価値は、その作業単体の有用性だけでなく、結果によって目的達成経路全体がどう変わるかで評価する。実現可能性の確認、不確実性の解消、成立しない経路の識別、不要な作業の排除、既存根拠の再利用も進捗として扱う。ただし、認識上の進展や経路の棄却を、成果物やGateの成立と混同しない。

作業を選ぶ際は、その結果が後続の判断、残存作業、手戻りに与える影響を考慮する。個別の作業コストではなく、目的に対する優先事項に照らし、必要な品質・安全性・信頼性を維持した上で、失敗時の影響、将来の手戻り、人間の作業を含む目的達成までの総作業コストを適正化する。

探索の範囲を狭めること自体を目的としない。妥当な経路の確立に必要であれば探索を広げ、根拠に基づいて不要な選択肢を減らす。必要な判断に十分な根拠が得られたら、その判断のための探索を終了してよい。追加の根拠が必要になった場合は、その必要性に応じて範囲や方法を見直す。

これらは既存の作業選択と判断に適用する原則であり、新しい工程、評価表、記録項目や、すべての選択肢の網羅的な比較を要求しない。

---

# 6. 基本構造

標準構造は以下とする。

```text
repo/
└─ plans/
   └─ <workstream>/
      ├─ overview.md
      ├─ decisions.md
      │
      ├─ phase1/
      │  ├─ overview.md
      │  ├─ tasks.md
      │  └─ review.md
      │
      ├─ phase2/
      │  └─ ...
      │
      └─ ...
```

必要な場合のみ追加する。

```text
phaseN/
├─ fieldwork.md
└─ characterization.md
```

Fieldwork / Characterization は**概念として存在することが重要であり、常に独立ファイルにする必要はない**。

内容が小さい場合は `overview.md` に含めてもよい。

この構造は、記録する内容の分類を示すもので、ファイルの数を決めるものではない。内容が少なければまとめてよく、多ければ階層を作ってさらに分けてよい。ディレクトリやファイルの名前と配置も、プロジェクトで決めてよい。各記録の形式の例は、運用マニュアル（`WoDD_Manual_Generic.md`）にある。

---

# 7. Workstream

Workstreamは、ひとまとまりの目的と判断履歴を保持する単位である。

例:

```text
plans/
├─ minimal_mcp_001/
├─ refactor_form1cs_001/
└─ python_extension_001/
```

## `overview.md`

最低限、以下を持つ。

- Goal: このWorkstreamで達成すること
- Context: この仕事が必要になった背景
- Scope: 今回扱う範囲
- Non-goals: 今回は扱わないこと
- Known Facts: 確認済みの重要な事実
- Unknowns: 現在未確認の事項
- Completion Criteria: Workstream全体を完了と判断する条件
- Current Phase: 現在進行中のPhase

---

# 8. Fieldwork

## 8.1 定義

Fieldworkとは、

**計画や実装に必要な現場の事実を収集する活動**

である。

対象には以下を含む。

- 現在のコード
- テスト
- 実際の実行結果
- API挙動
- 依存関係
- データフロー
- 実行環境
- 既存ドキュメント
- 過去の変更履歴
- 外部仕様

Fieldworkの目的は、設計案を作ることではない。

まず、

**何が事実で、何が推測で、何がまだ分からないか**

を分ける。

---

## 8.2 Fieldworkの出力

最低限、以下を区別する。

- Facts: 確認できた事実
- Unknowns: まだ確認できていないこと
- Observations: 設計判断に影響しそうな観測事項
- Candidate Boundaries: 現在見えている変更境界候補
- Evidence: コード位置、テスト、実測、ログ等

---

## 8.3 Fieldwork Gate

Fieldworkは、

> 次の判断を重大な推測に依存せず行える

状態になれば終了してよい。

すべてを理解する必要はない。

十分性はWorkstream全体ではなく、現在行おうとしている判断を基準に評価する。未確認事項が今回の判断を妨げないなら残してよい。

Unknownはその数ではなく、目的達成経路や後続の判断に与える影響によって扱う。実現可能性を左右する前提や、後続作業の大部分に影響する不確実性は、確認コストと手戻りの影響を考慮し、依存する作業を積み重ねる前に優先的に扱う。必要な根拠を得る手段は先行調査に限定せず、安全な試行・実装・検証も含めて選ぶ（§5.9、§20）。

重要なUnknownが残る場合は、そのUnknownを確定済みとしてPlanへ進まない。事実が実装や試行によって初めて得られる場合は、安全に試行できる条件と、後で確認する事項を区別し、試行のための計画を立ててよい。

後続に残したUnknownは、それが影響する判断までに確認するか、判断への影響を再評価する。設計の成立見込みと、実装後の適合性を混同しない。

---

# 9. Characterize

## 9.1 定義

Characterizeとは、

**変更対象について、現在観測できる挙動を変更前の基準として固定する活動**

である。

主に以下で使用する。

- リファクタリング
- 移植
- API置換
- 内部構造の分離
- バグ修正
- 互換性維持
- レガシーコード変更
- 外部システムとの接続変更

---

## 9.2 Characterizeと仕様の違い

Characterizationは、

> 現在こう動いている

を記録する。

Specificationは、

> 今後こう動くべきである

を定義する。

両者を混同しない。

現行挙動に問題がある場合は、

```text
Observed Behavior
        ↓
Characterization
        ↓
Change Candidate
        ↓
Decision
        ↓
New Specification
```

として扱う。

---

## 9.3 Characterizationの分類

観測した挙動は可能な限り以下へ分類する。

### Preserve

今回の変更で維持する挙動。

### Change Candidate

現状は確認できたが、変更すべき可能性がある挙動。

現在の変更に便乗して修正しない。

### Unknown

まだ再現または確認できていない挙動。

完了扱いしない。

---

## 9.4 Characterizationの形式

形式は限定しない。

必要に応じて以下を使用できる。

- characterization test
- fixture
- smoke test
- 実行結果表
- before/after snapshot
- ログ
- 入出力例
- 操作手順
- 実機確認記録

---

## 9.5 Characterization Gate

対象変更について、

- 維持すべき既存挙動が識別されている
- 変更候補がPreserveと混在していない
- 必要な挙動に再現または確認方法がある
- Unknownが明示されている

状態になればCharacterizeを終了できる。

---

# 10. Phase

Phaseは、

**次の判断を行うための一まとまりの仕事**

とする。

Phaseは実装Phaseである必要はない。

例えば、

```text
Phase 1: Fieldwork
Phase 2: Characterization
Phase 3: 最小実装
Phase 4: 実環境検証
```

でもよい。

一方、小さい仕事なら同一Phase内に、

```text
Fieldwork
→ Characterize
→ Tasks
→ Review
```

を含めてもよい。

WoDDはPhase数を規定しない。

---

# 11. Phase Overview

`phaseN/overview.md` は最低限以下を持つ。

- Goal: このPhaseで何を成立させるか
- Inputs: このPhase開始時に利用可能な事実・判断
- Scope: このPhaseで扱う範囲
- Non-goals: このPhaseでは扱わないもの
- Fieldwork: 必要な調査。既に十分なら省略理由を記載してもよい
- Characterization: 維持すべき既存挙動。不要なら N/A と理由を記載する
- Phase Gate: Phase完了を判断する条件

前のPhaseから持ち越す未解決事項は、Carry-overとして明示すると、漏れが減る。

---

# 12. Task

TaskはPhase内の実行単位である。

標準的な項目は以下である。

- Purpose: このTaskを行う理由
- Change: 変更する内容
- Scope: 変更対象
- Gate: このTaskが成功したと判断できる条件

必要なら Read、Write、Constraints、Evidence を追加できる。これらは必須ではない。

TaskのIDの形式は、プロジェクトで決める。

---

# 13. Taskの粒度

Taskは可能な限り、

**一つの目的、一つの主要Gate**

で完結させる。主要Gateは複数の確認条件を持ってよい。

同一の目的に向かう調査・実装・試行・検証・修正は、一つのTaskに含めてよい。独立した目的や判断が必要な場合、失敗時の影響を分離する必要がある場合はTaskを分ける。最小化そのものを目的としない。

Task中に別の目的が必要になった場合は、

1. 現Taskに本当に必要か確認する
2. 必要ならTaskまたはPhaseを修正する
3. 不要なら別Taskまたは将来候補として残す

AIが発見したという理由だけでScopeを拡張しない。

承認された範囲では関連するTaskを連続して実行してよい。実行単位と人間の判断境界は区別し、Taskごとの結果と根拠を識別できる状態を保つ。

---

# 14. Decision Log

`plans/<workstream>/decisions.md` はWorkstream内の重要判断を記録する。

すべての細かな実装判断を記録する必要はない。

以下に該当する判断を対象とする。

- 後続Phaseへ影響する
- Scopeを変える
- アーキテクチャへ影響する
- 評価条件や作業方式の重要な変更を伴う
- 対案が存在する
- 将来覆る可能性がある
- 後から「なぜそうしたか」が重要になる

標準的な項目は以下である。

- Decision: 採用した判断
- Reason: なぜそう判断したか
- Evidence: 判断時点の根拠
- Revisit when: この判断を再評価する条件
- Status: active | revised | superseded

新しいDecisionで置き換えた場合は、旧DecisionのStatusに、置き換え先のDecisionを示す。

---

# 15. Decision Recheck

Decisionは書いた時点で永久固定しない。

各Phase Review、および作業中に再評価が必要になった時点で、

- 新しいFieldwork結果
- Characterization結果
- 実装結果
- 実測
- 新しい制約

によって既存Decisionの前提が変わっていないか確認する。

個別の作業が成立していても、その積み重ねが上位の目的の成立に向かっているとは限らない。得られた成果と認識の変化に照らして、現在の目的達成経路が引き続き妥当かを必要に応じて確認する（§5.1、§5.9）。

重要な前提が失効した場合、新しい根拠や有意な進展のない反復が続く場合、またはより適切な経路が見えてきた場合は、同じ方法で作業を続けることの妥当性を見直す。作業を追加することだけでなく、手段や順序の変更、既存根拠の再利用、不要な作業の省略、計画の再構成も選択肢とする。すでに費やした作業量だけを継続の根拠としない。

目的、設計、評価条件、作業方法のどれが不成立なのかを区別し、影響する範囲を見直す。確認済みの事実や利用可能な成果を保全し、判断権限を越える変更は承認を得る。作業方法を中止することと、Workstreamを中止することは異なる。

必要なら、

```text
keep
revise
supersede
unresolved
```

のいずれかとする。

過去のDecision本文を書き換えて履歴を消すのではなく、新しいDecisionから旧Decisionをsupersedeする。

---

# 16. Phase Review

Taskの完了後、またはPhaseの再構成が必要になった時点で、Phase全体を再評価する。

Phase Gateの充足性と妥当性を確認し、結果がPhaseのGoalに対して十分かを判断する（§5.8）。

`phaseN/review.md` の標準的な項目は以下である。

- Result: このPhaseで実際に達成されたこと
- Evidence: テスト、実機確認、差分、計測等
- Unresolved: 未確認・未解決事項
- Unexpected Findings: 当初想定していなかった発見
- Decision Recheck: 各Decisionの keep / revise / supersede / unresolved（§15）
- Scope Check: 便乗変更や過剰実装が入っていないか
- Conclusion: complete | continue | revise | stop
- Next: 次に行うこと

Gateの妥当性や作業方法の再評価が必要な場合は、その結果を関連する項目に記録する。

Scope外で見つかった将来候補（§13）は、Unresolvedとは分けて記録してよい。将来候補は、Phaseの完了を妨げない。

---

# 17. Phase完了とTask完了の分離

以下を明確に区別する。

```text
Task Done
    ≠
Phase Complete
    ≠
Workstream Complete
```

Taskは実行結果。

Phase Completeは、その結果をまとめて再評価した判断。

Workstream Completeは、Workstream全体のGoalとCompletion Criteriaを満たしたという最終判断である。

---

# 18. Workstream Completion Review

Workstreamを完了する前に最低限確認する。

- Goalを満たしたか
- Completion CriteriaはGoalの成立を評価する条件として妥当か
- Completion Criteriaを満たしたか
- 未確認事項を完了扱いしていないか
- Scope外変更が混入していないか
- activeなDecisionの前提が現在も成立するか
- Characterization対象を意図せず変更していないか
- 残件が明示されているか

AIがすべてのTaskをDoneとしたことだけを理由にWorkstreamを完了しない。AIによる根拠の評価と、人間による最終的な完了判断を区別する。

---

# 19. 標準フロー

WoDDの基本フローは以下とする。

```text
Workstream
    │
    ▼
Phase Goal
    │
    ▼
Fieldwork
    │
    ├─ 現在の判断に必要な根拠が不足 ──→ 調査継続、または安全な試行の計画
    │
    ▼
Characterize
    │
    │  ※既存挙動維持が必要な場合
    ▼
Scope / Decisions
    │
    ▼
Tasks
    │
    ▼
Execute
    │
    ▼
Task Gates
    │
    ▼
Phase Review / Decision Recheck
    │
    ├─ continue ──→ 必要な作業を継続
    ├─ revise   ──→ 影響する範囲を再構成
    ├─ stop     ──→ 中止
    └─ complete
            ├─ next phase
            └─ Workstream Completion Review
```

これは固定されたウォーターフォールではない。

新しい事実や前提の変化に応じて、必要な範囲に戻ってよい（§8.3、§15）。

---

# 20. Fieldwork / Characterize / Plan の関係

三者は次のように区別する。

| 概念 | 問い |
|---|---|
| Fieldwork | 実際にはどうなっているか |
| Characterize | 現在の挙動のうち何を変更前基準として固定するか |
| Plan | その事実を踏まえて何を変えるか |

判断に必要な事実を先に確認することを原則とする。

特に、

**Planを立ててから、そのPlanを正当化するためにFieldworkを行わない。**

これは、すべての事実が揃うまで実装や試行を行わないという意味ではない。現在の判断を支える事実と、実装や試行によって検証する仮説を区別する。試行で得た事実は次のPlanに反映する。

既存挙動の維持に必要なCharacterizationは、その挙動に影響する変更より先に行う。

---

# 21. WoDDにおける仕様

WoDDでは仕様を一度に完成させることを要求しない。

仕様は、

```text
Fieldwork
    ↓
Characterization
    ↓
Decision
    ↓
Phase
    ↓
Implementation / Verification
    ↓
Review
```

を通じて段階的に確定してよい。

したがって、初期の仕様にはUnknownが存在してよい。

Unknownを推測で埋めることより、Unknownとして残すことを優先する。

---

# 22. LoDDとの関係

WoDDはLoDDの後継バージョンではない。

目的が異なる。

## LoDD

主に、

> 定義済みの仕様に従ってAIを局所的に動かす

ことを扱う。

## WoDD

主に、

> 何を仕様として固定すべきかを調査し、段階的に判断しながら仕事を進める

ことを扱う。

WoDDはLoDDから以下を引き継ぐ。

- Workstream
- Phase
- Task
- Scope
- Decision Log
- Gate
- 局所的な作業単位

一方、以下はWoDD Coreでは必須としない。

- 強制的なContext Boundary
- Read/Write以外Deny
- interfaces/ の必須化
- knowledge/ の必須化
- iterations/ の必須化
- Debt Marker
- Agent構成
- New Chat強制
- Lock-down Rules

必要なプロジェクトでは追加してよい。

---

# 23. CoreとExtension

WoDD Coreは次の概念だけで成立する。

```text
Workstream
Fieldwork
Characterize
Phase
Task
Gate
Decision
Review
```

それ以外はExtensionである。

プロジェクトが必要としない仕組みを、WoDDを採用したという理由だけで導入しない。

---

# 24. 最小構成

最小のWoDDは、実際には以下だけでも成立する。内容が少なければ、さらに少ないファイルにまとめてよい（§6）。

```text
plans/
└─ <workstream>/
   ├─ overview.md
   ├─ decisions.md
   └─ phase1/
      ├─ overview.md
      ├─ tasks.md
      └─ review.md
```

FieldworkとCharacterizationは必要量だけ `overview.md` に記載する。

情報量が増えた場合だけ、

```text
fieldwork.md
characterization.md
```

へ分離する。

---

# 25. 核心

WoDDの目的は文書を増やすことではない。

また、AIを細かく管理することでもない。

目的は、

> **現実を確認し、目的と維持すべき境界を明らかにした上で、根拠に基づいて判断し、仕事の進め方を適応させながら人間とAIが成果に到達すること**

である。

人間は目的と重要な判断を担い、AIには境界内のHowを考えさせる。

WoDDは、

**What / Boundary / Evidence / Enough / Revisit**

を保持する。
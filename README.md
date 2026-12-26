# WoDD — Workstream-driven Development

WoDD（Workstream-driven Development）は、AIを利用した開発作業を、**目的・仕事の境界・判断点**によって構造化し、根拠に基づいて目的達成経路を適応させるための軽量な開発フレームワークです。

AIの思考方法や実装手順そのものを細かく固定するのではなく、

- 何を達成するのか
- 現在何が分かっているのか
- 何を変更し、何を変更しないのか
- 何を優先するのか
- 何をもって十分とするのか
- どの判断を後で再評価するのか

を外部化します。

> **AIの作業方法を固定するのではなく、目的・仕事の境界・判断点を明確にする。**

目的は、作業を導出する起点であると同時に、作業の価値と目的達成経路の妥当性を評価する基準です。

作業は、目的達成に向けた状態遷移と認識の更新として捉えます。進捗は、作業量や計画の消化ではなく、目的の成立に向けた状態と認識の変化によって評価します。

## Why WoDD?

AIは、調査、計画、実装、検証、判断、再評価などの能力を持っています。しかし、それらの能力が必要な場面で一貫して発揮されるとは限りません。

作業が長期化したり、セッションが切り替わったりする中で、目的からの逸脱、判断の欠落、前提の喪失、不必要な作業の反復が生じることがあります。

そのたびに人間が作業の経緯を説明し直し、必要な判断や行為を指示することは、継続的なAI協業における負担となります。

WoDDは、目的、事実、判断、作業結果、未解決事項、完了条件を作業状態として外部化し、その状態に応じて必要な行為と判断を促す仕組みです。

これにより、AIが持つ能力を継続的かつ安定して利用できるようにし、人間とAIがこれまでに得た理解や成果を維持しながら、仕事を進め、再開し、必要に応じて修正できることを目指します。

AIの誤りや迷走が発生する可能性を考慮し、問題の発見、判断の再評価、作業経路の再構成を作業の構造に含めます。

## Core flow

```text
Workstream
    ↓
Phase Goal / Initial Scope
    ↓
Fieldwork
    ↓
Characterize（必要に応じて）
    ↓
Scope / Decisions
    ↓
Tasks / Execute / Task Gates
    ↓
Phase Review / Decision Recheck
    ├─ continue → 必要な作業を継続
    ├─ revise   → 影響する範囲を再構成
    ├─ complete → 次のPhaseまたはWorkstreamの完了確認へ
    └─ stop     → 中止
```

WoDDでは、仕様や計画が最初から正しいことを前提にしません。

まず **Fieldwork** で判断に必要な現状を調べ、必要に応じて **Characterize** で変更前の挙動を基準として固定します。その事実をもとにScopeと判断を決め、適切な粒度のTaskとして実行し、結果を再評価します。

これは固定されたウォーターフォールではありません。必要な事実は安全な実装や試行を通じて取得してもよく、新しい事実が見つかった場合はFieldworkへ戻ることができます。

作業の選択、順序、粒度、方法は目的に照らして見直します。重要なDecisionはどの段階でも必要に応じて記録し、再評価します。

## Core concepts

### Workstream

ひとつのレビュー可能な目的を持つ仕事の単位です。複数のPhaseと、その間の判断履歴を保持します。

下位の目的や作業は、Workstreamの目的に従属します。

### Fieldwork

計画や実装に必要な現場の事実を集める活動です。

コード、テスト、実行結果、API挙動、依存関係、環境、履歴などを確認し、**Fact / Unknown / Observation** を分けます。

すべてを理解することではなく、現在の判断に必要な根拠を得ることを目的とします。

### Characterize

変更対象について、現在観測できる挙動を変更前の基準として固定する活動です。

Characterizationは「現在こう動いている」を記録するものであり、「今後もそう動くべき」という仕様承認とは区別します。

### Phase

単なる工程区分ではなく、**次へ進むか、方針を変えるか、止めるかを判断する単位**です。

Taskがすべて完了しても、自動的にPhase完了とはしません。

### Task

Phase内の独立して実行・確認できる作業単位です。原則として、一つの目的と主要なGateを持ちます。

作業の粒度は、判断の分離と総作業コストを考慮して選択します。

### Gate

TaskまたはPhaseの目的が成立したと判断するための確認条件です。

「実装した」「AIが成功と言った」だけでは完了とせず、確認可能な根拠を使います。

条件を満たしたかという充足性と、目的を適切に評価する条件かという妥当性を区別します。

### Decision

後続作業へ影響する重要な判断を記録します。

判断そのものだけでなく、理由・根拠・**Revisit when（どの条件が変わったら再評価するか）** を残します。

### Review

Phaseの結果や再構成の必要性を評価し、未解決事項、想定外の発見、既存Decisionを見直して、次の行動を決めます。

```text
Task Done
    ≠
Phase Complete
    ≠
Workstream Complete
```

## Minimal structure

```text
repo/
└─ plans/
   └─ <workstream>/
      ├─ overview.md
      ├─ decisions.md
      └─ phase1/
         ├─ overview.md
         ├─ tasks.md
         └─ review.md
```

FieldworkやCharacterizationの情報量が増えた場合だけ、必要に応じて分離します。

```text
phaseN/
├─ fieldwork.md
└─ characterization.md
```

WoDDは文書を増やすこと自体を目的にしません。小さなWorkstreamでは、FieldworkやCharacterizationを `overview.md` に直接記載して構いません。

この構造は、記録する情報の分類を示すものであり、ファイル数やディレクトリ構成を規定するものではありません。情報量が少なければ、一つのファイルにまとめることもできます。

## Principles

- **Workstream Principle** — 目的を作業の導出と評価の基準とし、下位の作業を上位の目的に従属させる。
- **Facts before Plan** — 判断に必要な事実を確認し、推測を事実として扱わない。
- **Characterize before Change** — 維持すべき現行挙動を把握してから変更する。
- **Explicit Scope** — 今回やることと、やらないことを分ける。
- **Phase as Decision Boundary** — 結果を再評価し、継続・変更・終了を判断する。
- **Task as Execution Unit** — 意味のある目的と確認条件を持つ作業単位として実行する。
- **Decisions are Revisitable** — 過去の判断を永久固定しない。
- **Evidence-backed Completion** — 評価条件の妥当性と充足性を区別し、根拠に基づいて完了を判断する。
- **Minimum Necessary Structure** — 作業や管理を目的化せず、目的達成経路全体に対する価値と総作業コストを評価する。

## Adaptive Application

WoDDは、すべての開発作業に同じ厳密さを要求しません。

目的に対する優先事項、現状の不確かさ、失敗した場合のコストに応じて、調査、記録、実装、検証の方法と深さを調整します。

不確実性の解消、実現可能性の確認、不要な作業の識別、既存根拠の再利用も進捗として扱います。ただし、認識上の進展と目的の成立は区別します。

必要な品質・安全性・要求を維持した上で、作業を通じて得られた事実や成果に応じて目的達成経路を再評価し、必要な作業を選択します。

## LoDDとの違い

WoDDは、LoDD（Locality-Oriented / Lock-down Driven Development）の単純な縮小版ではありません。

LoDDが主に、**定義済みの仕様に従ってAIを局所的に実装させること**を扱っていたのに対し、WoDDは、

**Fieldwork → Characterize → Decision → Execution → Review**

によって、**何を仕様として固定するか自体を段階的に決めること**を扱います。

強制的なContext Boundary、Read/Write制限、Agent構成、Knowledge階層などはWoDD Coreでは必須ではありません。必要なプロジェクトだけ追加します。

## Documents

- [WoDD Reference](./WoDD_Reference.md) — WoDDの概念、原則、設計思想を定義する原則集。
- [WoDD Operations Manual](./WoDD_Manual_Generic.md) — 特定のAIエージェントやツールに依存しない、運用方法の推奨と記録形式の例。
- [個人とAIによる協業環境の構築・運用・改善](./plans/ai_collaboration/overview.md) — WoDDを使って協業の進め方を見直した経緯と、次に確かめる問いをまとめた実践記録。

Referenceを原則の正本とし、具体的な運用方法はプロジェクトの特性に応じて調整できます。

---

**Status:** Draft

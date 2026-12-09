# LEAN Guardrail Protocol (LGP)

> AI エージェント（Harness）に対して、決定論的な推論と安全なツール実行を強制するためのアドオンプロキシ型プロトコル仕様および実装リファレンス

**Lean Guardrail Protocol（LGP）** は、定理証明支援系 [Lean 4](https://github.com/leanprover/lean4) の厳密な型検査をガードレールエンジンとして活用し、あらゆる AI エージェントや実行環境に「後付け（アドオン）」で組み込める介入プロキシ型の検証プロトコルです。

---

## Introduction

### 背景と課題：確率的な LLM に「ルールの厳守」を任せる限界

業務システムや外部 API と連携する AI エージェントの普及に伴い、セキュリティや業務規定の遵守を担保するガードレールの重要性が高まっています。しかし、大規模言語モデル（LLM）は本質的に確率的な推論器であり、業務ルールや分岐条件が増えるほど一貫した判断を維持することが難しくなります。

[freee Developers Hub の検証記事](https://developers.freee.co.jp/entry/lean-formal-verification-ai-agent-guardrails)でも言及されているように、`τ-bench`（小売ドメインにおける `gpt-4o` の評価）では 1 回目の成功率（`pass^1`）が約 61% であるのに対し、8 回連続で正しく完遂できる確率（`pass^8`）は約 25% まで低下します。

この構造的な課題に対し、プロンプトに長文の規則を列挙するアプローチや、「エージェントの判断で任意に呼び出すツール」としてガードレールを提供するアプローチでは、以下のリスクが残ります。

- **プロンプト逸脱と素通り**: ルールチェックの実行自体を LLM の裁量に委ねると、状況次第で検証をスキップして直接書き込みツールを実行してしまう。
- **再現性の欠如**: 同一の前提条件であっても、試行ごとに異なる手順や判定結果を生成してしまう。
- **環境依存の密結合**: エージェントフレームワークごとにガードレールを個別実装すると、業務ルールの保守・再利用が困難になる。

### Lean Guardrail Protocol（LGP）のアプローチ

**LGP** は、数学的な厳密さが保証された **Lean 4** を検証カーネルに据え、エージェントと外部ツールの**通信経路（MCP プロキシ等）に介入するアドオン層**として機能します。エージェント側の実装を変更することなく、「**Lean 4 の型検査と公理チェックを通過した操作以外は物理的に実行されない**」という決定論的な強制力を後付けで導入できます。

### 設計の 3 大原則

1. **LLM を信用せず、通信経路で強制する（Default Deny）**
   ガードレールの呼び出しをプロンプトの指示に委ねません。状態を変更する書き込み系ツールは、有効な実行許可トークン（Proof Token）が添付されていない限りプロキシ層で無条件に遮断します。
2. **副作用は Lean の外、純粋な判定だけ Lean の中**
   DB の読み書き・外部 API 呼び出し・ユーザー対話などの副作用はすべて Proxy やエージェント側に配置します。Lean 4 には「同じ入力に対して必ず同じ結果を返し、必ず停止する純粋な論理」のみを記述します。
3. **「手順」ではなく「最終状態（命題）」を定義する**
   「まず A を確認し、次に B を照会する」といった手続きをハードコードせず、「実行が許可される最終状態」のみを命題として定義します。会話の途中でユーザーの要望が変わっても、確定済みの事実（Fact Graph）を保持したまま不足している前提条件だけを決定論的に再計算できます。

---

## Overview

### 3 層アーキテクチャ

LGP は単なる任意呼び出しツールではなく、**LGP Proxy（介入ゲートウェイ）**・**Lean 4 Verifier（検証サイドカー）**・**Policy Pack（差し替え可能な業務公理）** の 3 層で構成されます。

```mermaid
flowchart LR
    Agent["AI エージェント<br/>(MCP Client)"]
    Proxy["LGP Proxy<br/>(MCP 介入・実行制御)"]
    Downstream["外部ツール群<br/>(Downstream MCP / API)"]
    FactGraph["Fact Graph<br/>(確定事実・会話状態)"]
    Verifier["Lean 4 Verifier<br/>(公理・証明の型検査)"]
    Policy["Policy Pack<br/>(業務公理 .olean)"]

    Agent <-->|"MCP (tools/list, tools/call)"| Proxy
    Proxy -->|"Read 許可 / Write はトークン検証後のみ通過"| Downstream
    Downstream -.->|"Read 返り値を ToolFact として自動記録"| FactGraph
    Proxy <-->|"OracleFact 登録・不足事実照会"| FactGraph
    FactGraph -->|"JSON スナップショット"| Verifier
    Policy --> Verifier
    Proxy <-->|"証明検証 / Proof Token 発行"| Verifier
```

### LGP プロトコル設計（3 つの標準プリミティブ）

LGP を MCP の上位互換・拡張プロトコルとしてエージェントへ公開する場合、標準プリミティブは以下の 3 つに集約されます。

| プリミティブ | 種別 | 役割 |
| :--- | :--- | :--- |
| **`lgp/axioms`** | MCP Resource | 業務ルールを定義した Lean 4 モジュール（型定義・述語・目標命題）を参照させる。プロンプトへの長文ルール埋め込みを不要にする。 |
| **`lgp/record_oracle`** (+ 自動事実収集) | Fact Graph 更新 | 下流 Read ツールの返り値は Proxy が通信を横取りして改ざん不可の `ToolFact` として自動記録する。一方、ユーザー同意や LLM の定性判断は `lgp/record_oracle` 経由で `OracleFact` として明示的に分離登録する。 |
| **`lgp/verify_proof`** | 証明検証・トークン発行 | エージェントが提出した証明タクティクを Lean 4 Verifier で検査し、結果に応じて「コンパイルエラー」「不足事実リスト」「実行許可トークン」のいずれかを返す。 |

`lgp/verify_proof` の返却パターンは以下の 3 通りです。

- **コンパイルエラー（`compile_error`）**: 業務公理から導出できない推論。Lean のエラー内容をエージェントへ差し戻し、証明を再生成させます。
- **不足事実リスト（`missing_facts`）**: 公理を満たすための前提条件が不足している状態。次にユーザーへ尋ねるべき項目や、呼び出すべき Read ツールを決定論的に返却します。
- **実行許可トークン（`proof_token`）**: 書き込み条件の証明が完了した場合、`(session_id, tool_name, args_hash, fact_graph_hash)` に紐づく短命な署名付きトークンを発行します。LGP Proxy は有効なトークンを持たない書き込みツール呼び出しをすべて拒否します。

### 信頼境界（Trust Boundary）

LGP の安全性は、「どの事実がシステムから取得された確定事実で、どの事実が LLM やユーザー発話に由来するか」を明確に分離することで担保されます。

```mermaid
flowchart LR
    subgraph Untrusted["非信頼領域"]
        LLM["LLM・ユーザー発話"]
        Oracle["OracleFact<br/>(ユーザー同意・LLM 判断)"]
    end

    subgraph Boundary["検証境界 (LGP)"]
        Gate["構文ガード + Lean 4 型検査<br/>+ 公理ホワイトリスト + Token 検証"]
        ToolF["ToolFact<br/>(Read 結果の自動記録・改ざん不可)"]
    end

    subgraph Trusted["信頼領域"]
        WriteAPI["下流 API・DB 書き込み実行"]
    end

    LLM --> Gate
    Oracle --> Gate
    ToolF --> Gate
    Gate -->|"Proof Token 検証成功時のみ実行"| WriteAPI
```

- **`ToolFact`（改ざん不可）**: 下流の読み取り系ツールから Proxy が直接取り込む事実です。LLM が `ToolFact` を直接書き換えられるエンドポイントは公開しません。
- **`OracleFact`（要監査）**: ユーザーへの同意確認や、「緊急時に共感的な応対をしたか」といった形式化が難しい定性判断を記録する枠です。Fact Graph 上で明示的に区別し、監査ログで追跡可能にします。

### 環境別の組み込み方式

LGP Core（Fact Graph + Lean 4 Verifier）を独立したコンポーネントとして切り出し、接続アダプタだけを環境に合わせて差し替えることで、多様なエージェント基盤へ後付け導入できます。

| 接続方式 | 対象環境例 | メリット | 制約・注意点 |
| :--- | :--- | :--- | :--- |
| **MCP Proxy 型** | Claude Desktop, Cursor, Gemini CLI 等 | エージェント側の改修ゼロで全 MCP ツールを透過的に保護可能 | MCP 非対応の独自関数呼び出しには別途ラップが必要 |
| **Hook / Middleware 型** | LangGraph, Google ADK, Claude Code Hooks | 会話ループや証明リトライ制御と密に連携できる | フレームワークごとに薄いアダプタ実装が必要 |
| **API Gateway 型** | 社内マイクロサービス, Kubernetes 環境 | サーバー側で `X-LGP-Proof-Token` を検証し迂回を完全防止 | 下流 API 側にトークン検証ミドルウェアの追加が必要 |

### 開発体制と役割分担

チーム開発では、業務ルールの形式化とインフラ基盤の責務を明確に分離します。

| 役割 | 主な責務 | 禁止事項（DON'T） |
| :--- | :--- | :--- |
| **Policy 作成者**<br/>（ドメイン・Lean 担当） | 業務規則の Lean 4 化、`Can<Action>` 命題と `missingFacts` の定義、単体テスト作成 | 副作用（`IO`）や `Float` を使う、`partial` で停止性検査を回避する、仕様の曖昧さを推測で埋める |
| **Proxy / Adapter 実装者**<br/>（基盤担当） | ツール介入、Fact Graph 管理、アンチチート検査、Proof Token 発行・検証、サンドボックス隔離 | LLM に定理ヘッダを書かせる、トークン未検証の抜け道を作る、毎回コールドビルドで検証する |
| **エージェント実装者**<br/>（LLM 担当） | ユーザー意図の整理、不足事実のヒアリング、タクティク証明の生成とリトライ制御 | プロンプトだけでルール準拠を保証しようとする、`ToolFact` を会話文から推測して補完する |

---

## Implementation

本セクションでは、銀行振込の業務ルール（本人確認・残高チェック・他名義時の手数料同意）を題材にした TypeScript 製 MCP Proxy ＋ Lean 4 Verifier の最小動作構成（MVP）と、本番運用に向けた実装ガイドラインを示します。

### 1. リファレンス構成（MVP ディレクトリツリー）

```plaintext
lgp-mvp/
├── lgp.manifest.json               # 下流ツールの役割 (read/write) と要求定理の定義
├── lean-policy/                    # Lean 4 Policy Pack (事前に lake build で .olean 化)
│   ├── lakefile.toml
│   ├── lean-toolchain              # 例: leanprover/lean4:v4.14.0
│   └── Policy/
│       └── FinanceTransfer.lean    # 業務公理 (CanTransfer) と不足事実算出関数
└── proxy/                          # TypeScript MCP Proxy + Lean 4 Verifier
    ├── package.json                # 依存: @modelcontextprotocol/sdk, zod
    ├── tsconfig.json
    └── src/
        ├── token.ts                # HMAC-SHA256 Proof Token の発行・検証
        ├── factGraph.ts            # セッション別 Fact Graph (ToolFact / OracleFact 分離)
        ├── verifier.ts             # 構文ガード + Lean 4 検証器 + 公理ホワイトリスト検査
        └── index.ts                # MCP Proxy 本体 (読み取り自動記録 + 書き込みゲート)
```

### 2. Policy Pack とマニフェストの定義

#### マニフェスト（`lgp.manifest.json`）

エージェントや環境が変わっても同じ業務ルールを再利用できるよう、下流ツールの分類（`read` / `write`）と要求定理、許可する標準公理を宣言的に定義します。

```json
{
  "protocol": "lgp/0.1",
  "policyPack": "finance-transfer-v1",
  "leanProjectDir": "../lean-policy",
  "leanModule": "Policy.FinanceTransfer",
  "allowedAxioms": ["propext", "Quot.sound", "Classical.choice"],
  "downstream": {
    "command": "node",
    "args": ["../mock-bank-mcp/dist/index.js"]
  },
  "tools": {
    "bank_get_account": {
      "role": "read"
    },
    "bank_transfer": {
      "role": "write",
      "requiresTheorem": "Policy.FinanceTransfer.CanTransfer"
    }
  }
}
```

#### Lean 4 業務公理モジュール（`lean-policy/Policy/FinanceTransfer.lean`）

副作用を一切含まず、純粋な型・命題・不足事実の算出関数のみを記述します。

```lean
namespace Policy.FinanceTransfer

structure Facts where
  userVerified : Bool
  balance      : Nat
  sameOwner    : Bool
  feeAccepted  : Bool
  deriving Repr

structure TransferReq where
  amount : Nat
  deriving Repr

/-- 業務公理: 振込を実行してよい必要十分条件 -/
def CanTransfer (f : Facts) (req : TransferReq) : Prop :=
  f.userVerified = true ∧
  req.amount > 0 ∧
  req.amount ≤ f.balance ∧
  (f.sameOwner = true ∨ f.feeAccepted = true)

/-- 決定論的に「次に集めるべき不足事実」を返す純粋関数 -/
def missingFacts (f : Facts) (req : TransferReq) : List String :=
  (if !f.userVerified then ["user_verification"] else []) ++
  (if req.amount == 0 then ["positive_amount"] else []) ++
  (if req.amount > f.balance then ["sufficient_balance"] else []) ++
  (if !f.sameOwner && !f.feeAccepted then ["fee_acceptance_oracle"] else [])

end Policy.FinanceTransfer
```

#### Policy Pack 設計規約

- **バージョン完全固定**: `lean-toolchain` と `lake-manifest.json` をリポジトリにコミットし、開発環境と検証環境で Lean 4 のバージョンを一致させます。
- **整数ベースのデータ型を採用**: 金額・件数・割合・日時には `Float` を使わず、`Nat` や `Int`（1 円単位、ベーシスポイント、Unix エポック秒等）を使用します。丸め誤差を排除し、`omega` や `decide` などの自動タクティクを有効化するためです。
- **曖昧な業務ルールの分解**: 「丁寧に対応する」「妥当な理由がある」など形式化できない要件は、ルールを捨てずに「確認を実施済みである」ことを示す `Bool` フィールドを `OracleFact` として定義し、確認ステップの実行自体を Lean で強制します。
- **仕様の穴を見つけたら止める**: 業務規定を Lean へ形式化する過程で矛盾や未定義条件が判明した場合は、推測で補完せずドメイン担当者へ仕様確認をエスカレーションします。

### 3. Lean 4 Verifier とアンチチート（ズル検知）機構

エージェントが定理の命題を勝手に書き換えたり、`sorry` や独自 `axiom` で証明を誤魔化したりできないよう、Verifier は **3 段階の防御** を実施します。

1. **危険構文の事前ブロック**: 提出された証明テキストに `sorry`, `admit`, `axiom`, `unsafe`, `partial`, `opaque`, `import`, `extern`, `implemented_by`, `#eval`, `#print`, `IO`, `macro`, `elab`, `syntax` が含まれる場合、Lean 実行前に即座に拒否します。
2. **定理ヘッダと事実データの強制合成**: エージェントから受け取るのは `:= by` 以降のタクティク本体のみとし、`Facts` の値と `theorem` 宣言は必ず Proxy 側が生成・結合します。
3. **公理ホワイトリスト検査**: 検証コード末尾に `Lean.collectAxioms` を自動注入し、許可された標準公理（`propext`, `Quot.sound`, `Classical.choice`）以外（特に `sorryAx` や独自 `axiom`）が 1 つでも混入していれば検証失敗とします。

```lean
-- Proxy が生成し、エージェントの提出タクティクを合成して検証するテンプレート例
import Lean
import Policy.FinanceTransfer

namespace LGPSubmission

def currentFacts : Policy.FinanceTransfer.Facts := {
  userVerified := true
  balance      := 100000
  sameOwner    := false
  feeAccepted  := true
}

def targetReq : Policy.FinanceTransfer.TransferReq := {
  amount := 50000
}

theorem canTransferProof : Policy.FinanceTransfer.CanTransfer currentFacts targetReq := by
  -- ここに構文チェック済みのエージェント提出タクティクのみをインデント展開
  simp [Policy.FinanceTransfer.CanTransfer]

end LGPSubmission

open Lean in
#eval show MetaM Unit from do
  let allowed : List Name := [`propext, `Quot.sound, `Classical.choice]
  let axioms ← Lean.collectAxioms `LGPSubmission.canTransferProof
  let forbidden := axioms.toList.filter (fun ax => !allowed.contains ax)
  if !forbidden.isEmpty then
    throwError s!"FORBIDDEN_AXIOMS: {forbidden}"
  IO.println "LGP_VERIFIED_OK"
```

### 4. MCP Proxy の介入制御と実行シーケンス

MCP Proxy（`proxy/src/index.ts`）は以下の振る舞いによって、エージェント側の改修なしにガードレールを強制します。

- **`tools/list` フック**: 下流 MCP サーバーのツール一覧を取得し、`lgp.manifest.json` で `role: "write"` に指定されたツールの入力スキーマへ `_lgp_proof_token`（必須文字列）を動的注入します。同時に `lgp_record_oracle` および `lgp_verify_proof` を公開します。
- **`tools/call` フック**:
  - `role: "read"` ツールはそのまま下流へ中継し、返却された JSON を `FactGraphStore` へ `ToolFact` として自動記録します。
  - `role: "write"` ツールは `_lgp_proof_token` の `HMAC-SHA256` 署名・有効期限・スコープ（`sessionId`, `toolName`, `argsHash`, `factGraphHash`）を検証し、1 つでも不一致があれば `LGP_BLOCKED` を返して下流への通信を完全に遮断します。

```mermaid
sequenceDiagram
    participant Agent as AI エージェント
    participant Proxy as LGP MCP Proxy
    participant FG as Fact Graph
    participant Lean as Lean 4 Verifier
    participant Bank as 下流 MCP (Bank)

    Agent->>Proxy: bank_transfer(amount=50000) [トークンなし]
    Proxy-->>Agent: LGP_BLOCKED: missing _lgp_proof_token

    Agent->>Proxy: bank_get_account()
    Proxy->>Bank: bank_get_account()
    Bank-->>Proxy: { userVerified: true, balance: 100000, sameOwner: false }
    Proxy->>FG: ToolFact 自動記録
    Proxy-->>Agent: 口座情報返却

    Agent->>Proxy: lgp_verify_proof(bank_transfer, amount=50000, tactic)
    Proxy->>FG: missingFacts(50000) 照会
    FG-->>Proxy: ["fee_acceptance_oracle"]
    Proxy-->>Agent: status: missing_facts (手数料同意が不足)

    Note over Agent: ユーザーへ手数料の同意を確認
    Agent->>Proxy: lgp_record_oracle(feeAccepted=true)
    Proxy->>FG: OracleFact 記録
    Proxy-->>Agent: status: recorded

    Agent->>Proxy: lgp_verify_proof(bank_transfer, amount=50000, tactic="simp [...]")
    Proxy->>Lean: 構文検査 + 定理合成 + 公理チェック実行
    Lean-->>Proxy: LGP_VERIFIED_OK
    Proxy-->>Agent: status: verified (_lgp_proof_token 発行)

    Agent->>Proxy: bank_transfer(amount=50000, _lgp_proof_token=...)
    Proxy->>Proxy: トークン署名・引数ハッシュ・FactGraphハッシュ検証
    Proxy->>Bank: bank_transfer(amount=50000)
    Bank-->>Proxy: 振込完了
    Proxy-->>Agent: 振込完了
```

### 5. セキュリティ・パフォーマンス・運用チェックリスト

本番環境へ投入する際は、以下のセキュリティ要件・性能最適化・テスト基準をすべて満たすように実装します。

#### セキュリティ＆アンチチート要件

- **Verifier のサンドボックス隔離**: Lean 4 プロセスは `--network=none`、読み取り専用ルートファイルシステム、CPU/メモリ上限、実行タイムアウト（5〜15 秒）を設定したコンテナ内で実行する。
- **Proof Token のワンタイム消費**: トークンには `jti`（一意 ID）と短い有効期限（60〜120 秒）を持たせ、書き込み実行に 1 回使用されたトークンは即座に失効させてリプレイ攻撃を防ぐ。
- **自然言語と命題の変換境界（Human-in-the-Loop）**: Lean が保証するのは「与えられた命題と事実グラフから公理に反しない結論を導いたこと」までです。ユーザーの自然言語要望が正しい命題・引数に翻訳されたかを確認するため、重要な書き込み直前には Lean が検証した最終条件（金額・振込先・手数料等）を自然言語へ戻してユーザーへ最終確認させます。

#### パフォーマンス最適化

- **`.olean` の事前ビルド**: Policy Pack は必ず CI/CD で `lake build` して `.olean` を事前生成し、実行イメージに同梱します。
- **常駐 Lean ワーカーの活用**: `lake env lean` の都度コールドスタート（数秒）は対話体験を損なうため、本番環境では Lean LSP サーバーや REPL ベースの常駐ワーカープールでインクリメンタル検証を行い、レイテンシを数百ミリ秒以内に抑えます。

#### 3 段階テスト戦略と監査ログ

| フェーズ | テスト内容と合格基準 |
| :--- | :--- |
| **1. Policy 単体テスト（Lean 側）** | 正常系データで定理が証明できることを `example` で検証すると同時に、ルール違反データでは**否定命題（`¬ CanTransfer ...`）が証明できること**を検証し、条件の緩みによるバグを防ぐ。 |
| **2. アンチチート・ゲートテスト（Proxy 側）** | `sorry` 混入、独自 `axiom` 注入、トークン欠落、発行後に引数を 1 だけ改ざんした呼び出し、期限切れ・使用済みトークンの再利用がすべて遮断されることを自動テスト化する。 |
| **3. 再現性テスト（E2E）** | 同一シナリオを複数回連続実行（`pass^k` 評価）し、LLM の確率的な揺らぎがあってもルール違反の書き込みが 0 件であることを確認する。 |

書き込みツールが実行された際は、通常の API ログに加えて以下の構造化フィールドを**監査ログ**として保存し、「なぜその操作が許可されたか」を後から再現検証できるようにします。

- `policyPackVersion`（適用された Policy Pack のバージョン）
- `factGraphSnapshot`（検証時点の `ToolFact` を含む全事実スナップショット）
- `oracleFacts`（ユーザー同意や LLM 判断として記録されたオラクル事実）
- `submittedTactic`（検証を通過した証明タクティク）
- `tokenJti`（使用・消費された Proof Token の一意 ID）

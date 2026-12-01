# orchestrator

> [!WARNING]
> このツールは、基本的に Agent CLI のパーミッション確認をバイパスして実行します。安全に隔離された環境で使用するか、自己責任で実行してください。

[English](README.md) | [日本語](README.ja.md)

複数の Agent CLI に作業を割り振るためのツールです。

このツールを呼び出したエージェントまたはセッションが **Commander** になります。Commander は実装単位ごとにリスクを判断し、それぞれ独立した git worktree で動く Agent CLI に作業を割り振ります。完了した作業はほかの処理を待たずに順次レビューし、必要なら `revise` で修正を依頼して、1 本の統合ブランチにマージします。既定の選択方針は後述します。

各 Agent CLI は直接起動します（`devin -p`、`claude -p`、`codex exec`、`cursor-agent -p`、`grok -p`、`opencode run`）。デーモンは使用しないため、デーモンの停止によって処理が進まなくなることはありません。

## インストール

```bash
git clone git@github.com:hckaye/orchestrator.git
cd orchestrator
# macOS / Linux
./install.sh
# Windows PowerShell: .\\install.ps1
```

`install.sh` は繰り返し実行できます。実行内容は次のとおりです。

- `orchestrator/` を `~/.orchestrator/` にコピーします。既存の `config.json` は保持します。
- `node-pty` の `npm install` を実行します。
- `orchestrator` コマンドを `~/.local/bin/` にインストールします。Windows では `%USERPROFILE%\\.local\\bin\\` を使用します。
- `PATH` に存在する Agent CLI を対象に、`npx skills add` で両方のスキルをグローバルにインストールします。

スキルだけが必要な場合は、直接インストールできます。

```bash
npx skills add hckaye/orchestrator --skill orchestrator --skill orchestrator-handoff --global --copy --full-depth --yes
```

Node.js（開発時は v25 を使用）と、使用する Agent CLI（`devin`、`claude`、`codex`、`cursor-agent`、`grok`、`opencode`）のインストールおよび認証が必要です。`opencode-go` と `zen` の worker type も `opencode` バイナリを使用します。

## 設定

`~/.orchestrator/config.json` の既定値は次のとおりです。

| worker  | CLI            | 既定のモデル       | effort                | パーミッション          |
|---------|----------------|---------------------|-----------------------|---------------------|
| devin   | `devin`        | `swe-2-flash`       | `high`                | `dangerous`（自動）  |
| codex   | `codex`        | `gpt-6-luna`        | `max`                 | 承認をバイパス       |
| cursor  | `cursor-agent` | `grok-4.7`          | `medium`              | `--yolo`             |
| claude  | `claude`       | `claude-opus-5-5`   | `high`                | `bypassPermissions` |
| grok    | `grok`         | `grok-4.7`          | `medium`              | `always-approve`     |
| opencode | `opencode`    | `opencode/deepseek-v4.1-flash-free` | —          | `--auto`             |
| opencode-go | `opencode` | `beam-free`（→ `opencode-go/beam-free`）| — | `--auto`             |
| zen     | `opencode`     | `deepseek-v4.1-flash-free`（→ `opencode/deepseek-v4.1-flash-free`）| —  | `--auto`             |

Commander の既定モデルは `claude-fable-5-2[1m]`、effort は `high` です。代わりに `gpt-6.2-astra` と `medium` も選択できます。統合ブランチのテンプレートは `integrate/${task}`、ベースブランチは `main` です。Devin は無料の `swe-2-flash`（有料の `swe-2` / `swe-2-1` はフォールバック）、OpenCode の worker も Free モデルを既定にし、有料の DeepSeek / GLM / Kimi はフォールバックとして残します。詳細は後述の [OpenCode の Free モデル](#opencode-の-free-モデル定型的な作業向け) にまとめています。

worker ごとのモデルは `--model`、effort は `--effort` で起動時に変更できます。

### 既定のモデル選択方針

作業を割り振る前に、実装単位ごとに分類します。定型的な作業（low tier）では **Devin** と **OpenCode** の無料モデルを積極的に優先して使い、**Claude**、**Codex**、**Cursor**（および **Grok**）は有料モデルをそのまま使用します。すべてのプロバイダーを使う必要はありません。

| 実装単位 | 既定の worker 候補 |
|---|---|
| 定型的な作業（low tier） | **無料を優先:** Devin SWE-2 Flash の `high`（無料）、OpenCode の Free モデル（`opencode` / `zen`: DeepSeek V4.1 Flash Free または Hy4 Flash Free、`opencode-go`: Beam Free）。**有料の次点・フォールバック:** Cursor Composer 2.5（`composer-2.5`、low tier 専用）、Cursor Grok 4.7 の `medium`、Cursor Gemini 4 Argon（`gemini-4-argon`）/ Hydrogen（`gemini-4-hydrogen`）の `medium`、Grok CLI Grok 4.7 の `medium`、有料の Devin SWE-2 / SWE-2.1・有料の OpenCode DeepSeek / GLM、最後の候補として Codex GPT-6 Luna の `xhigh` |
| 影響範囲が広い、重要、または難しい作業 | Cursor Grok 4.7 の `xhigh`、Cursor Gemini 4 Neon（`gemini-4-neon`）の `high` / `xhigh`、Grok CLI Grok 4.7 の `xhigh`、Codex GPT-6.2 Sol の `medium` |
| 間違えた場合に元に戻せない作業 | Codex GPT-6.2 Astra の `xhigh`、Claude Fable 5.2 の `xhigh`、Cursor Gemini 4 Carbon（`gemini-4-carbon`）の `xhigh` |

元に戻せない作業向けのモデルは、固定済みのフォーマット、ABI スキーマ、生成される契約の変更、健全性の中核、公開 ABI の変更など、通常の方法では失敗から復旧できない場合だけに使用します。単に難しいだけの作業には、中段のモデルを使用します。

新しい汎用モジュール、コードベースから広く再利用されるライブラリ、コードベースのアーキテクチャ設計、アーキテクチャの ADR の作成とレビューも、この段階のモデルで扱います。設計と実装の切り分けは次の基準です。

- 設計が固まれば、あとは機械的に実装が決まるものは、この段階では設計とレビューだけを行い、実装は下の段階の worker に割り振ります。
- どの層にあるかではなく、コード自体の性能が重要になるところ（ホットパスのアルゴリズム、アロケーション、内側のループなど）は、実装もこの段階で行います。

同名モデルに複数のバージョンがある場合は、原則として数値上もっとも新しいバージョンを使用します。モデル名が異なるものには置き換えません。たとえば Opus 4.8 より Opus 5.5、Fable 5.1 より Fable 5.2、GPT-6.1 Sol より GPT-6.2 Sol、GPT-6 Astra より GPT-6.2 Astra を使用しますが、GPT-6 Luna を GPT-6.2 Sol や GPT-6.2 Astra に、Claude Opus 5.5 を Claude Fable 5.2 に、あるいは Gemini 4 の Hydrogen / Argon / Neon / Carbon 同士を互いに置き換えることはできません。

Codex のカタログには `ultra` があります。これは別のエージェントへ作業を割り振る reasoning level なので、worker には使いません。

Cursor worker では、Grok、Composer（`composer-2.5`）、Fable（`claude-fable-5-2`）、Gemini（`gemini-4-*`）のモデルだけを使用できます。`cursor-agent --list-models` にほかのモデルが表示されても選択しないでください。`composer-2.5` は **定型的な作業（low tier）専用**とし、中段（広範囲・難関）や元に戻せない作業には使いません（Composer 2.5 には effort レベルがないため、adapter は `--effort` を付けずに渡します）。Cursor の Gemini はティアに合わせて使い分けます（定型作業フォールバック: `gemini-4-argon` / `gemini-4-hydrogen`、中段: `gemini-4-neon` の `high` / `xhigh`、元に戻せない作業: `gemini-4-carbon` の `xhigh`）。

Claude Opus は原則として実装ではなくレビューに使用します。利用できる worker が Claude だけの場合に限り、実装にも使用できます。

`cursor`（`cursor-agent`）と `grok`（`grok`）の両 worker type に対応しています。どちらも定型的な作業では `grok-4.7` の `medium`、中段では `xhigh` を使用し、orchestrator 全体の並列数制限は設けません。なお、Grok Build 2.0 で `cursor-agent` と `grok` は共通の `agent-host` バイナリに統合されました。統合済みの環境では両 worker type でアカウントと処理枠が共通になります。旧来の別バイナリで動かしている環境では並列枠が独立します。Devin の実装用 worker は、同じマシン上の他プロジェクトも合算し、通常は orchestrator 全体で同時に 5 個以下にします。レビュー用途には上限を設けません。作業の完了待ち、レビュー、引き継ぎなどで一時的に 5 個を超えることは許可し、CLI によるハード制限にはしません。Devin の worker は Devin CLI で無料の `SWE-2 Flash`（`swe-2-flash`、effort `high`、プラン枠を消費しない）を既定にし、より強い推論が必要な場合のフォールバックとして有料の `SWE-2`（`swe-2`）と `SWE-2.1`（`swe-2-1`）を残します。OpenCode は 1 つの `opencode` バイナリに 3 つの worker type があります。`opencode` は `provider/model` 形式のモデル ID をそのまま受け取り、`opencode-go` と `zen` はそれぞれ OpenCode Go（`opencode-go/…`）と OpenCode Zen（`opencode/…`）のプロバイダーに固定して、プロバイダーなしのモデル ID を受け取ります。3 つとも Free モデルを既定にします。`opencode` と `zen` は DeepSeek V4.1 Flash Free（ゼロデータ保持の第 2 候補として Hy4 Flash Free）、`opencode-go` は Beam Free です。有料の DeepSeek V4.1 Flash / GLM-5.3-Flash / Kimi K3.1 Pro は、Free 枠が使えないときのフォールバックとして残します。

#### OpenCode の Free モデル（定型的な作業向け）

定型的な作業（low tier）では、有料枠を消費する前に **OpenCode**（`opencode` / `opencode-go` / `zen`）と **Devin**（`swe-2-flash` の `high`）の無料モデルを積極的に優先します。**Claude**、**Codex**、**Cursor** は有料モデルを使います。OpenCode の Free モデルは既存の `opencode` / `opencode-go` / `zen` worker type で選ぶモデルの一種で、新しい worker type ではありません。Free 枠はベストエフォートです。待ち行列、レート制限、モデルの入れ替え、alpha / ステルスモデルの挙動変更を見込んでください。影響範囲が広い作業や元に戻せない作業には使いません。データの扱いにも注意が必要です。`deepseek-v4.1-flash-free` と `hy4-flash-free` はゼロデータ保持ですが、一部の期間限定・alpha・ステルス枠はプロンプトやフィードバックがモデル改善のために収集されるため、社外秘や非公開リポジトリでは避けてください。Free 枠が止まった場合は一度だけ `resume`（または Devin / OpenCode 間で別の無料枠へ切り替え）し、それでもだめなら有料の Devin SWE-2 / SWE-2.1、有料の DeepSeek / GLM、あるいは有料の Cursor / Grok へ切り替えます。下表の特性はカタログ上の位置づけとモデル系列の傾向に基づく選択指針で、ベンチマーク値ではありません。

Zen の Free モデルは `zen --model <id>`（または `opencode --model opencode/<id>`）、OpenCode Go の Free モデルは `opencode-go --model <id>`（または `opencode --model opencode-go/<id>`）で起動します。`orchestrator models --free` で無料のモデル一覧（Devin の SWE-2 Flash と OpenCode の Free モデル）と特性を確認できます。`./install.sh` を再実行すると、旧来の既定値が最新の既定値へ移行されます。独自に設定した値は変更しません。

| Free モデル | 起動例 | 性能特性 |
|---|---|---|
| DeepSeek V4.1 Flash Free | `zen --model deepseek-v4.1-flash-free`（既定） | Free 枠の第一候補（ゼロデータ保持）。コード向け flash で、Free 枠では編集とテスト修正の安定性がもっとも高い。 |
| Hy4 Flash Free | `zen --model hy4-flash-free` | ゼロデータ保持の第 2 候補。1M コンテキスト・マルチモーダル対応の高速モデル。DeepSeek Free の制限時に切り替えやすい。 |
| Beam Free | `opencode-go --model beam-free`（既定）または `zen --model beam-free` | 高速な汎用・推論向けモデル（1M コンテキスト）。混在した定型作業に向く。Go 経由は並列枠が別。 |
| Nemotron 3.5 Super VL Free | `zen --model nemotron-3.5-super-vl-free` | 視覚言語モデル。UI、スクリーンショット、画像ログの解析に向く。純粋なバックエンド論理の第一候補にはしない。 |
| Nemotron 3.5 Lightning Free | `zen --model nemotron-3.5-lightning-free` | 軽快な高速モデル。小規模な定型修正や確認作業向け。 |
| MiMo V2.6 Flash Free | `zen --model mimo-v2.6-flash-free` | マルチモーダル対応の flash（200K）。プロンプトやフィードバックが収集される場合があるため、機密リポジトリでは避ける。 |
| Flint 40B Free | `zen --model flint-40b-free` | 軽量な 40B コーディングモデル（262K）。プロンプトやフィードバックが収集される場合があるため、機密リポジトリでは避ける。 |
| Iceman Free / Contributor Free | `zen --model iceman-free` または `opencode-go --model iceman-contributor-free` | ステルス枠（262K）。プロンプトやフィードバックが収集される場合があるため、非機密の探索・定型作業のみ。 |
| Seaglass Alpha Free | `zen --model seaglass-alpha-free` | ステルス alpha 推論モデル（1M）。データ収集あり。探索や試作向けで、マージ前提や機密作業には使わない。 |
| Tidepool Alpha Free | `zen --model tidepool-alpha-free` | ステルス alpha 推論モデル（1M）。データ収集あり。探索や試作向けで、マージ前提や機密作業には使わない。 |

worker は、割り当てられた作業を自分で完了します。初回実行、再開、修正、引き継ぎのすべてで、別のエージェントへ作業を割り振らないよう supervisor が指示を追加します。worker からの `orchestrator spawn` と `orchestrator handoff-spawn` も拒否するため、新しい worker を起動できるのは Commander だけです。

Commander には Claude Fable 5.2 1M の `high` または GPT-6.2 Astra の `medium` を使用します。設定上の既定値は Fable/high で、Astra/medium も選択できます。`commander` の設定は参考値です。orchestrator は呼び出し元のセッションを起動したり置き換えたりしないため、利用環境が対応している場合は、セッション開始時にどちらかのモデルを選択してください。上記の 3 段階は、割り振り先の worker に適用します。Commander には適用しません。

### モデルと effort の指定

orchestrator では、モデルと effort を別々に指定します。

```bash
orchestrator spawn <type> --model <base-model> --effort <level> -- "<task>"
```

orchestrator に渡すモデル名へ `-xhigh` などの effort 名を追加しないでください。adapter は個別に指定された `--effort` を、各 Agent CLI に合った形式へ変換します。

| Worker | Agent CLI に渡す形式 |
|---|---|
| Devin | `--model <resolved-model-id>`。effort は一覧に存在する `<base>-<level>` バリエーション（例: `swe-2-flash-high`、`swe-2-1-high`）へ解決し、存在しない場合はモデルをそのまま使用 |
| Codex | `--model <m> -c 'model_reasoning_effort="<level>"'`。Codex CLI に `--effort` フラグはありません |
| Cursor | 統合版 Grok Build 2.0 では `--model <m> --effort <level>`、旧版 `cursor-agent` では一覧に存在する `<base>-<level>` または `[effort=<level>]` バリエーションを使用 |
| Claude | `--model <m> --effort <level>` |
| Grok | `--model <m> --effort <level>`。`--effort` は `--reasoning-effort` の別名 |
| OpenCode | `opencode run -m <provider>/<model> [--variant <level>]`。`opencode-go` / `zen` はプロバイダーなしのモデル ID に自身のプロバイダーを付与 |

Codex の正しい実行例は次のとおりです。

```bash
orchestrator spawn codex --model gpt-6-luna --effort max -- "implement an important cross-cutting change"
```

このコマンドは、`gpt-6-luna` と `model_reasoning_effort="max"` を別々に Codex へ渡します。`gpt-6-luna-max` というモデル名は渡しません。

## Commander からの使い方

詳しい仕様は `skill/SKILL.md` にあります。主なコマンドは次のとおりです。

```bash
orchestrator spawn devin  --model swe-2-flash -- "implement /api/orders in src/api/orders.ts"
orchestrator spawn codex  --model gpt-6-luna --effort max -- "implement an important cross-cutting change"
orchestrator spawn codex  --model gpt-6.2-sol --effort medium -- "implement a difficult cross-cutting refactor"
orchestrator spawn codex  --model gpt-6.2-astra --effort xhigh -- "implement an irreversible ABI or schema change"
orchestrator spawn claude --model claude-fable-5-2[1m] --effort xhigh -- "write an ADR for a new shared cache module; design the public API; DO NOT implement"
orchestrator spawn claude --model claude-fable-5-2[1m] --effort xhigh -- "review the ADR for the shared cache module; report findings only, do not implement"
orchestrator spawn codex  --model gpt-6.2-astra --effort xhigh -- "implement the hot-path lookup in the shared cache; the performance of this code matters"
orchestrator spawn cursor --model composer-2.5 -- "build a routine OrdersForm in src/ui/OrdersForm.tsx"
orchestrator spawn cursor --model grok-4.7 --effort medium -- "build OrdersForm in src/ui/OrdersForm.tsx"
orchestrator spawn cursor --model grok-4.7 --effort xhigh -- "implement a difficult architecture change"
orchestrator spawn cursor --model gemini-4-neon --effort high -- "implement a difficult cross-module refactor"
orchestrator spawn cursor --model gemini-4-carbon --effort xhigh -- "design and verify an irreversible protocol schema"
orchestrator spawn claude --model claude-opus-5-5 --effort high -- "review a difficult architecture change; report findings only, do not edit files"
orchestrator spawn grok   --model grok-4.7 --effort medium -- "review the integration tests and fix failures"
orchestrator spawn grok   --model grok-4.7 --effort xhigh -- "implement a difficult architecture change"
orchestrator spawn opencode    -- "fix a routine lint failure"                   # 既定: Free DeepSeek V4.1 Flash Free
orchestrator spawn opencode-go -- "implement a routine isolated unit"         # 既定: Free Beam Free
orchestrator spawn zen    -- "implement a routine isolated unit"                 # 既定: Free DeepSeek V4.1 Flash Free
orchestrator spawn zen    --model hy4-flash-free -- "apply a small routine fix"
orchestrator spawn zen    --model deepseek-v4.1-flash -- "fall back to paid capacity"

orchestrator models --free                # Free モデルと特性の一覧
orchestrator ls
orchestrator wait <id> --timeout 120      # reconcile loop での短い待機（全 worker の一括待機より優先）
orchestrator wait <id> --timeout 1800     # ID ごとにバックグラウンド通知する場合のみ、長い待機も使用可能
orchestrator pending                      # 応答待ちの worker（interactive mode）
orchestrator respond <id> "y"             # パーミッション確認や質問に回答

orchestrator review <id>                  # この worker が完了したら、すぐにレビュー
orchestrator diff   <id>                  # ベースブランチとの差分全体
orchestrator revise <id> -- "fix X in src/foo.ts: handle empty list"  # セッションを再開して修正を依頼
orchestrator resume <id>                              # rate limit や一時的な失敗の後に再開
orchestrator resume <id> -- "wait 2m then continue"   # 任意の再開メッセージ
orchestrator resumable                                # 再開可能な worker の一覧
orchestrator handoff <id>                             # 別 Agent への引き継ぎ情報を表示
orchestrator handoff-spawn cursor --from <id> -- "notes"  # 同じ worktree で別 worker を起動
orchestrator merge  <id>                  # レビューを通過した worker をすぐにマージ
orchestrator archive <id>                 # マージ後または再利用できない失敗の後に必ず実行（worktree を削除）
orchestrator integrate                    # 完了した worker を一括マージ（任意）
orchestrator finish  --base main          # 統合ブランチを push して PR を作成
orchestrator archive --older-than 1d      # 残った worker を整理するための補助機能（個別の archive の代用にはしない）
orchestrator archive --older-than 1d --dry-run  # 変更せずに対象を確認
```

Commander の監視方法は `skill/SKILL.md` の Phase 2 を参照してください。**spawn だけでは完了しません。** worker を割り振るたびに `wait` を設定します。割り振るだけでは完了通知を受け取れないことがあります。worker の一覧を管理し、一括待機しかできない環境では、短い `wait` と `ls` を繰り返します。1 回のツール呼び出しで複数の長い待機を実行し、すべてが戻るまでレビューを始めない運用は避けてください。最初に完了した worker から処理します。マージに成功した後は必ず `archive` を実行し、再利用できない失敗に終わった worker も archive します。使用済みの worktree を残さないでください。

### レビューと修正

worker は同じセッションで再開できます。worker の Agent CLI セッション ID は起動時に自動取得され、状態として保存されます。`orchestrator revise <id> -- "<feedback>"` は、同じ worktree とセッションで worker を再開し、修正依頼を適用して再度コミットします。その worker が完了条件を満たすまで `review → revise → wait` を繰り返し、確認できたら `merge` します。並行して動いているほかの worker の完了を待つ必要はありません。

worker が rate limit や一時的なネットワークエラーなどで途中停止した場合は、`orchestrator resume <id>` で同じ Agent CLI セッションを再開できます。既知の rate limit や一時的な失敗に該当する場合、状態は `failed-resumable` になります。再開可能な worker は `orchestrator resumable` で確認できます。

### 別の Agent CLI への引き継ぎ

`sessionId` がなく `resume` できない場合や、別の Agent CLI で作業を続ける場合は handoff を使用します。元の依頼、worker のログ末尾、ブランチの差分、worktree の未コミット変更、直前の状態を引き継ぎ情報にまとめ、同じ worktree で新しい worker を起動します。

```bash
orchestrator handoff <source-id>                      # 引き継ぎ情報を確認
orchestrator handoff-spawn codex --from <source-id>   # 引き継ぎ先を起動
```

詳しい手順は `orchestrator-handoff` スキルを参照してください。Agent CLI のセッション記憶は引き継がれません。git の状態と、作業状況から再構成した情報だけが新しい worker に渡されます。

### パーミッション確認への応答

- **既定（自動承認）:** worker は `-p` または print mode と自動承認フラグを使って動作します。確認プロンプトは表示されないため、応答待ちで停止しません。途中で操作せずに実装を任せる場合に使用します。
- **対話モード（応答可能）:** 起動時に `--interactive` を指定すると、worker は PTY で動作します。supervisor はパーミッション確認や質問を検出し、worker の状態を `awaiting-permission` または `awaiting-question` に変更します。`orchestrator respond <id> <answer>` で回答してください。worker の操作を確認したい場合だけ使用します。PTY に表示される確認の検出は常に成功するとは限りません。

## デスクトップ UI

worker のセッション、実行中のプロセス、親プロジェクトの情報を確認するための Electron アプリも利用できます。サイドバーとタブで表示します。

Terminal は、worker のログが変わるたびに表示を更新します。Devin/SWE の出力は一度だけ記録し、途中経過として読みやすく表示します。ファイル変更の通知を利用できない環境では、定期的な確認を続けます。

現在の OS 向けにデスクトップアプリをインストールするには、次のコマンドを実行します。

```bash
cd desktop
npm install
npm run install:app
```

現在のユーザー用にアプリをインストールして起動します。macOS では `.app`、Windows ではスタートメニューのアプリ、Linux では `.desktop` ランチャーを作成します。各 OS 向けの配布パッケージは、対応する OS 上で `npm run dist:mac`、`npm run dist:win`、`npm run dist:linux` のいずれかを実行して作成できます。

インストールせずに開発用として起動する場合は、次のコマンドを実行します。

```bash
cd desktop && npm start
```

詳しくは [desktop/README.md](desktop/README.md) を参照してください。

## ファイル構成

```
orchestrator/
  orchestrator.js        CLI のエントリーポイント（`orchestrator` コマンド）
  lib/
    cli-adapters.js      CLI ごとの引数生成、再開、セッション ID 取得
    worker.js            worker の管理（起動、状態、IPC、PTY 応答、自動コミット）
    git.js               worktree、統合ブランチへのマージ、PR
    state.js             状態ファイル、ログ、IPC socket
    resume.js            再開可能な失敗の検出と再開メッセージ
    handoff.js           ログ、差分、worktree の状態から引き継ぎ情報を作成
  package.json           node-pty の依存関係
  config.example.json    既定の設定（初回インストール時に使用）
desktop/                 Electron のセッション監視画面（サイドバーとタブ）
skill/
  SKILL.md               Commander 向けのスキル仕様
  handoff/SKILL.md       Agent CLI 間の引き継ぎスキル（orchestrator-handoff）
install.js               複数 OS 対応の CLI インストーラー
install.sh               macOS/Linux 用 CLI インストーラーのエントリーポイント
install.ps1              Windows PowerShell 用 CLI インストーラーのエントリーポイント
```

## 補足

- worker は完了時に自動でコミットします。マージ対象には常に差分が含まれます。
- worker ごとに worktree を 1 個使用し、設定されたベースブランチから分岐します。マージは一時的な統合用 worktree で行うため、Commander の作業ツリーには影響しません。
- デーモンは使用しません。`spawn` または `revise` を実行するたびに、1 個の Agent CLI プロセスを管理する独立した `worker.js` プロセスが起動します。Agent CLI の終了後に `worker.js` も終了します。

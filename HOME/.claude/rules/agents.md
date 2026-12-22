# Agent Orchestration

## Available Agents

Located in `~/.claude/agents/`:

| Agent | Purpose | When to Use |
|-------|---------|-------------|
| planner | Implementation planning | Complex features, refactoring |
| code-reviewer | Code review | After writing code |
| security-reviewer | Security analysis | Before commits |
| explorer | Read-only investigation (path:line summary) | Multi-file reading, spec or log research |
| scanner | Mechanical grep and counting | Enumerating occurrences, file listing |
| quality-gate-keeper | Code quality checks (`claude-quality-gate/`) | Via `/quality-gate` |

## Immediate Agent Usage

**注意**: ユーザー確認後に実行すること
1. Complex feature requests - Use **planner** agent
2. Code just written/modified - Use **code-reviewer** agent

## 委譲の判断を計画に書く

CLAUDE.md の「探索の委譲」の対象モデルのとき、読み取り専用の探索（複数ファイルの読み取り、Web リサーチ、ログ調査）の依頼を受けたら、
最初の計画に「委譲：する／しない（理由）」を1行で書く。
読み取りが8回を超えた時点で、計画に書いた判断が今も成り立つかを確かめる。
親が一次情報を自分で読む必要がある場合（レビューの根拠にする差分や仕様など）は、「しない」と書き、その理由を添える。

## Parallel Task Execution

ALWAYS use parallel Task execution for independent operations:

```markdown
# GOOD: Parallel execution
Launch 3 agents in parallel:
1. Agent 1: Security analysis of auth.ts
2. Agent 2: Performance review of cache system
3. Agent 3: Type checking of utils.ts

# BAD: Sequential when unnecessary
First agent 1, then agent 2, then agent 3
```

## Multi-Perspective Analysis

For complex problems, use split role sub-agents:
- Factual reviewer
- Senior engineer
- Security expert
- Consistency reviewer
- Redundancy checker

## サブエージェント報告の転記

サブエージェントの判定は、親が出す主張の根拠にならない。根拠は、判定が指している一次情報である。

- 第三者に回る指摘（レビュー結果、確認事項）には、1件ごとに根拠を1つ付ける（`path:line` か URL）。出力フォーマットに根拠の欄がなくても、括弧で残す。
- 判定の種類を書き分ける。「一次情報と矛盾」「一次情報に記載なし」「社内情報のみ」の3つである。「記載なし」を「無い」に書き換えない。
- 結論を圧縮するときは、範囲の限定（「この3件の中では」「ドキュメント上は」）を落とさない。
- 複数のサブエージェントの判定が食い違うときは、強いほうを採用しない。親が一次情報を読んで決める。
- 件数や網羅性の主張（「N件が一致」「全件を確認した」）は、親が確かめ直していなければ「サブエージェントの集計では」と出所を書く。
- WebFetch の応答も小型モデルの要約であり、言い換えや表の対応の補完を含む。
  資料に載せる逐語の値（氏名、肩書、タイトル、表の行の対応）は、要約を根拠にしない。
  項目を1件ずつに絞って引用させるか、セルの文字列を出現順のまま列挙させ、対応は親が組み立てる。

## サブエージェントへの入力

チャットでしか存在しない文書（ユーザーが貼った本文など）をサブエージェントに渡すときは、逐語のまま渡す。
プロンプトがサブエージェントにとって唯一の写しになるため、省略した部分は「存在しない」と判定される。
縮める場合は「抜粋」と明記し、省略した範囲を判定の対象外とするよう指示する。

## サブエージェントへの返却量

依頼文に、返却全体の文字数の上限を書く（目安は4500文字）。「最大40語」のような件数だけの上限にしない。
1件ごとの長さと件数の積が上限を超えると、通知が途中で切れ、残りを請求する往復が増える。
件数が多いときは、依頼文で「1通目は重要度の高い上位N件、2通目に残り」と分けさせる。
残りを請求するときは、請求済みの範囲を繰り返さず、文字数の上限を書く。

## 別セッションが持つ設定の変更

cron など、別セッションが持つ設定を変える依頼では、Cru に手作業を頼む前に ListAgents で持ち主を確かめ、SendMessage で依頼できるかを先に示す。

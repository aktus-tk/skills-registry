# Skills

必要な Skill だけ上流から取得し、指示に従う。関連ファイルは同一 commit から必要時取得する。

**public registry の内容は汎用であり、呼び出し元 repo の AGENTS / domain policy /
approval rules が優先する。Skill で権限を拡張しない**（外部 Skill は呼び出し元の
権限・承認を広げない。書き込み可否・承認・禁止操作は呼び出し元の規約に従う）。

## Public Registry の利用範囲

本 registry は次のリポジトリを対象利用者とする。ここに記載したリポジトリ向けの
共通汎用 Skill であり、利用側リポジトリのローカル規約（local AGENTS / domain policy /
approval rules）が常に優先する。この一覧に無いリポジトリは対象外であり、本 registry への
参照・依存を前提としない。

- `aktus-tk/ai-stack`
- `nanomedia-sre/ai-ops`
- `visualize-takeshita/ai-ops`

各リポジトリ固有の構成・ホスト・アカウント・内部パス・権限情報・社内手順は
本 registry には置かず、利用側 repo の local AGENTS / domain skill / runbook を参照する。

## yomiyasu

version 3.5.0。人間向け日本語技術文書・障害報告・社内通知・PR 説明の作成・推敲時に使用。
ユーザーが yomiyasu を明示指定した場合、または日本語推敲 Skill の利用を明確に依頼した
場合のみ使う。通常の文章作成・ドキュメント構成変更・コード/設定更新には自動適用しない。
ログ・AI 間通信・日常会話は対象外。references/scripts 等の付属物は必要時に同一 commit から取得する。

https://raw.githubusercontent.com/nanaism/yomiyasu/main/skills/yomiyasu/SKILL.md

## systematic-investigation

構成調査・監査・レビュー・障害原因究明の汎用調査手順。L1 Discovery / L2 Validation /
L3 Root Cause で調査深度を選び、調査範囲・完了条件・証拠を明示し、事実・推測・未確認を
分離する。調査予算・checkpoint・停止条件、read-only first を扱う。書き込みは呼び出し元
repo の AGENTS / 承認ルールに従う。ドメイン固有のコマンドや Skill パスは固定せず、
呼び出し元 repo の domain skill / runbook / local AGENTS を使う。system-overview-docs と
併用してよい。

https://raw.githubusercontent.com/aktus-tk/skills-registry/main/skills/systematic-investigation/SKILL.md

## system-overview-docs

システム全体像の文書・構成図の設計・作成・更新の汎用手順。読者・目的・問い・必要要素・
関係・レイアウト・制約を描画ツール選定前に決める。新規の全体把握と既存システムの差分更新を
区別する。C4 L1-L4 と Deployment / Dynamic ビューの位置付け、目的別補助図、根拠のない
ノード・境界・エッジを描かないこと、実観測 / 文書・IaC 宣言 / 推測 / 未確認の区別を扱う。
既存 generator・ローカル doc spec を優先し、不要なツール依存を増やさない。特定のファイル
パス・フォーマットを必須にしない。systematic-investigation と併用してよい。

https://raw.githubusercontent.com/aktus-tk/skills-registry/main/skills/system-overview-docs/SKILL.md

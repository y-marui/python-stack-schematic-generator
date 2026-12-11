---
description: AI ツール向けの共通コンテキスト。python-stack-schematic-generator（matplotlib で多層膜スタックの模式図を描く Python ライブラリ）の概要と主要ディレクトリ、参照順序、適用中の憲章、テスト・依存に関するプロジェクト固有の規則、AI ツールの担当、禁止事項を定める。
read_when: セッション開始時、およびプロジェクト固有のルールを確認・追記するとき。
---

# AI_CONTEXT.md

## Project Overview

Python library for generating schematic diagrams of multilayer (stack) structures using matplotlib.

- **Language:** Python 3.11+
- **Build:** hatchling / uv
- **Linting:** ruff
- **Type checking:** mypy
- **Testing:** pytest

### Key Directories

| Path | Contents |
|---|---|
| `stack_schematic_generator/` | Library source: `stack.py`, `layer.py`, `coordinate.py` |
| `tests/` | pytest tests |
| `docs/dev-charter/` | Shared dev charter (git subtree from y-marui/dev-charter) |

## Reference Order

AI はタスク開始時に以下の順で参照する:

1. README.md（概要・セットアップ）
2. DEVELOPING.md（ビルド・実装規約・命名規則）

必要に応じて以下を参照する（順不同）:
- CONTRIBUTING.md（PR・Issue ルール）
- docs/dev-charter/CHARTER_INDEX.md（憲章トピック検索）

### Charter Lookup

不明点が憲章に関係する場合は**全ファイルを検索せず**、以下の手順で参照する:

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（原則 1〜2 件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

推測で断定せず、憲章を参照してからユーザーに提案・質問する。

## Applied Charter Principles

憲章参照: `docs/dev-charter/CHARTER_INDEX.md` でトピックを特定してから該当ファイルのみ読む

- Code style: `docs/dev-charter/CODE_STYLE.md`
- AI collaboration rules: `docs/dev-charter/AI_COLLABORATION_RULES.md`
- Security: `docs/dev-charter/SECURITY_POLICY.md`
- Python dev env: `docs/dev-charter/topics/python/PYTHON_DEV_ENV.md`
- CI policy: `docs/dev-charter/topics/CI_POLICY.md`
- GitHub settings: `docs/dev-charter/topics/GITHUB_SETTINGS.md`

## Project-Specific Rules

- テストは `tests/conftest.py` で `matplotlib.use("Agg")` を設定し、ディスプレイなしで実行する
- `matplotlib-extension` は PyPI 未公開のため git URL で直接参照する
- `stack_schematic_generator/test_stack.py` は使用例スクリプト（pytest 対象外）

## AI Tool Assignments

- **使用ツール**：Claude Code、GitHub Copilot
- **標準担当の正本**：`docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **プロジェクト固有の上書き**：なし

## Document Sync Rule

仕様・ルール・構成に変更が生じたとき、変更と同じ作業内で関連ドキュメントを更新する。
対象は docs/ 内のファイルに限らず、AI_CONTEXT.md・README.md 等のルートファイルも含む。

## Prohibited Actions

- シークレット・認証情報のコミット
- `plt.show()` を含むテストの追加（ヘッドレス環境で失敗する）
- `docs/dev-charter/` 配下のファイルの直接編集（変更は dev-charter 本体に Issue を立て、`git subtree pull` で取り込む）

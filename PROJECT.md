# PROJECT.md — プロジェクト定義

> **このファイルがテンプレートの唯一のカスタマイズポイントです。**
> `.github/` 配下の instructions / prompts / skills はすべてこのファイルを参照します。
> 新しいプロダクトを作るときは `/customize` プロンプトで書き換えてください。
> `<!-- CUSTOMIZE -->` が付いたセクションがカスタマイズ対象です。

## プロダクト概要 <!-- CUSTOMIZE -->

| 項目 | 値 |
|------|----|
| プロダクト名 | （未設定 — `/customize` で設定） |
| 概要 | （このプロダクトが何をするか 1〜2 文で） |
| 主要機能 | （箇条書きで 3〜5 個） |

## 技術スタック <!-- CUSTOMIZE -->

デフォルトは以下の構成です。変更した場合は `.github/instructions/tdd-workflow.instructions.md` のコマンド類も追従させてください。

| 項目 | 値 |
|------|----|
| 言語 | TypeScript (Node.js v20+, ES Modules) |
| テスト | Vitest |
| Lint / Format | ESLint (typescript-eslint, eslint-plugin-security) / Prettier |
| ビルド | tsc |

### 標準コマンド

| 用途 | コマンド |
|------|---------|
| ビルド | `npm run build` |
| テスト（全件） | `npm test` |
| テスト（単体） | `npm test -- --run <test-file>` |
| Lint | `npm run lint` |
| Lint 自動修正 | `npx eslint --fix <changed-files>` |
| フォーマット | `npm run format` |
| 脆弱性スキャン | `npm audit` |

## 認証情報・シークレット <!-- CUSTOMIZE -->

| 項目 | 値 |
|------|----|
| 認証情報ディレクトリ | `~/.my-app/` （プロダクト名に合わせて変更。例: `~/.todo-app/`） |
| 格納ファイル | `credentials.json`（API クライアント設定）, `token.json`（アクセストークン） |

認証情報は必ずワークスペースの**外**（ホームディレクトリ配下）に置きます。理由と運用ルールは `.github/instructions/security.instructions.md` を参照。

## 外部 API 連携 <!-- CUSTOMIZE -->

| API | 用途 | 認証方式 |
|-----|------|---------|
| （なし — 必要に応じて追加） | | |

Google OAuth（Gmail / Calendar 等）を使う場合の具体的な実装例:
`.github/skills/setup/references/google-oauth-example.md`

## ディレクトリ構成（デフォルト）

```text
src/
├── index.ts        # エントリポイント
├── domain/         # ビジネスロジック（外部依存なし・テスト容易）
└── services/       # 外部 API・I/O との接続層
```

## Pre-PR チェックリスト

PR を作成する前に以下をすべて満たすこと:

- [ ] 全テストがパス（`npm test`）
- [ ] Lint エラーゼロ（`npm run lint`）
- [ ] `npm audit` で moderate 以上の脆弱性なし
- [ ] `eslint-plugin-security` の警告なし
- [ ] コード・ログ・チャット出力にシークレットが含まれない

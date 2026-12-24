# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

`pwdev` — Playwright CLI の開発者向けラッパー CLI ツール。
AIエージェントによるブラウザ操作を開発用途に最適化する。

参照: [`tasks/docs/concept.md`](tasks/docs/concept.md)

### pwdev が解決する課題

| 課題 | 方針 |
|---|---|
| Headless 起動 | `open` コマンドに `--headed` を自動注入 |
| セッション未維持 | `open` コマンドに `--profile ~/.pwdev/profiles/<name>` を自動注入 |
| localhost 警告 | (未実装・フェーズ2) |

## 開発コマンド

```bash
npm run build      # dist/index.js を生成
npm run dev        # ウォッチビルド
npm install -g .   # グローバル再インストール（変更を pwdev コマンドに反映）
```

## アーキテクチャ

### 構造

```
src/index.ts         ── エントリーポイント（引数処理と open への注入、コマンドの振り分け）
src/login.ts         ── login コマンド（erakis のプロファイルで kintone にログイン）
src/playwrightCli.ts ── playwright-cli の実行（cross-spawn）
dist/index.js        ── ビルド成果物（package.json の bin に指定）
```

### 引数処理フロー（src/index.ts）

1. `process.argv` から `--profile <name>` を抽出（pwdev 独自オプション）
2. `<name>` を `~/.pwdev/profiles/<name>` に展開
3. 残引数から `open` コマンドを検出
4. `login` の場合は `src/login.ts` で処理し、playwright-cli へはそのまま委譲しない
5. `open` の場合のみ `--headed --profile <path>` を直後に注入
6. `cross-spawn` で `playwright-cli` に委譲

```
pwdev open https://example.com
  → playwright-cli open --headed --profile ~/.pwdev/profiles/default https://example.com

pwdev --profile customer-a open https://example.com
  → playwright-cli open --headed --profile ~/.pwdev/profiles/customer-a https://example.com

pwdev snapshot
  → playwright-cli snapshot   （そのまま委譲）
```

### 技術スタック

- **言語**: TypeScript → CommonJS (tsup でビルド)
- **依存**: `cross-spawn`（Windows の `.cmd` バイナリ対応）
- **前提**: `playwright-cli` がグローバルインストール済みであること

### Windows の注意点

Node.js の `child_process.spawn` は Windows の `.cmd` ファイルを直接起動できないため、`cross-spawn` を使用している。`shell: true` は Node.js 22 で非推奨警告が出るため使用しない。

### login コマンドの決まりごと

- **認証値を出力・ファイル・コマンドライン引数に出さない。** `run-code` は実行したコードを出力に表示するので、値をコードに埋め込まない。
  一度だけ応答する localhost サーバーを立て、run-code のコードが `page.context().request.get()` で受け取る（run-code の vm には `require` / `process` が無い。`fetch` も `@playwright/cli` 0.1.8 には無い）
- **ヘッダーは `route('<origin>/**')` で付ける。** `setExtraHTTPHeaders` は外部の CDN などにも送られる
- **run-code のコードは1行にして引数で渡す。** cross-spawn は `.cmd` を cmd.exe 経由で起動するので、複数行だと1行目で切れる。`--filename` は、セッションを起動したフォルダの外のファイルだと `outside allowed roots` で拒否される
- **開くページやドメインもサーバーから受け取る。** URL の `&` や `%` を cmd.exe に通さないため
- **erakis は依存に入れない。** カレントディレクトリ → グローバル → npx キャッシュの順に `erakis/profile` を探す
- **password は最後に触る。** erakis のプロファイルの password は資格情報ストアから遅延で読まれるので、引数の確認を済ませてから読む

# 開発パイプラインの設定

流れは `~/.claude/guide4pipeline.md`。ここにはこのプロジェクトの差し替え部品だけを書く。

| 項目 | このプロジェクト |
|---|---|
| 課題の入口 | GitHub Issue 直 |
| 書き戻し | なし（Issue を閉じて終わり） |
| 開発サイクル | 人のレビュアー＋CC |

| 役割 | 環境名 | ツールのモード | 反映のしかた |
|---|---|---|---|
| 開発 | ローカル | なし | `npm run build` → `node dist/index.js <command>` |
| 検証 | 開発と兼用 | なし | `dev/<version>` で `npm run build` → `npm install -g .` → `docs/verification.md` の手順 |
| 本番 | npm | なし | main で `package.json` の version と CHANGELOG を上げる → `npm publish` → タグとリリース |

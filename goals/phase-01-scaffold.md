# Phase 1: プロジェクト雛形

## 目標
Tauri 2 + React + TypeScript + Rust のプロジェクトを初期化し、`pnpm dev` でウィンドウが表示される状態にする。

## /goal 条件
```
pnpm dev launches a Tauri window showing "Deep Net Salvager" title text, pnpm test passes with at least one test, and cargo test passes with at least one test. Stop after 20 turns.
```

## Deliverables
- [ ] `pnpm create tauri-app` でプロジェクト初期化（React + TypeScript テンプレート）
- [ ] Tailwind CSS + Framer Motion + Zustand + PixiJS インストール
- [ ] `src-tauri/` に rusqlite 依存追加
- [ ] CLAUDE.md のアーキテクチャ通りのディレクトリ構造作成
- [ ] メインウィンドウに「Deep Net Salvager」タイトルとプレースホルダーUI表示
- [ ] TypeScript 側に最低1つのテスト（Vitest）
- [ ] Rust 側に最低1つのテスト（cargo test）
- [ ] `pnpm dev` でエラーなくウィンドウ起動

## やらないこと
- ゲームロジックの実装
- アセット画像の生成
- SQLite のスキーマ作成（次フェーズ）

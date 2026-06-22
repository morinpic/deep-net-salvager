# CLAUDE.md — Deep Net Salvager

デスクトップ常駐型サーチ＆回収ゲーム。沈んだインターネットの深海を潜り、データの残骸をサルベージする。

## プロジェクト概要

- **ジャンル**: デスクトップ常駐型 × サーチ＆回収（放置 + テトリスインベントリ + Steam経済）
- **世界観**: 2089年、崩壊したインターネットの深層を「電脳深海」として潜航し、失われたデータやデジタル遺物をサルベージする
- **プラットフォーム**: Steam (Windows / macOS)
- **エンジン**: Tauri 2 (Rust backend + TypeScript/React frontend)
- **言語**: Rust (ゲームロジック・シミュレーション) + TypeScript (UI・レンダリング)

## 技術スタック（固定・変更禁止）

```
Framework:  Tauri 2
Frontend:   React 19 + TypeScript + Vite
UI:         Tailwind CSS + Framer Motion
2D描画:     PixiJS 8 (Canvas/WebGL — インベントリ・探索ビジュアル)
State:      Zustand
Backend:    Rust (Tauri commands)
DB:         SQLite (rusqlite) — セーブデータ・アイテムDB
Test:       Vitest (frontend) + cargo test (backend)
Package:    pnpm
```

## アーキテクチャ

```
src/
├── main.tsx              # React エントリ
├── App.tsx               # メインルーター
├── components/
│   ├── Desktop/          # 常駐ウィジェット（タスクバー・通知）
│   ├── Expedition/       # 探索画面（派遣・判断・帰還）
│   ├── Stash/            # スタッシュ画面（グリッドインベントリ）
│   ├── Workshop/         # ワークショップ（鑑定・修理・合成）
│   ├── Market/           # マーケット（売買・オークション）
│   └── Collection/       # コレクション（博物館・図鑑）
├── engine/               # ゲームロジック（TS側）
│   ├── expedition.ts     # 探索シミュレーション
│   ├── inventory.ts      # グリッドインベントリ管理
│   ├── items.ts          # アイテム定義・生成
│   └── economy.ts        # 経済システム
├── hooks/                # React hooks
├── stores/               # Zustand stores
├── types/                # 型定義
└── assets/               # 画像・音声
src-tauri/
├── src/
│   ├── main.rs           # Tauri エントリ
│   ├── commands/         # Tauri IPC commands
│   ├── db/               # SQLite 操作
│   ├── simulation/       # 探索シミュレーション（Rust側）
│   └── system_tray.rs    # システムトレイ
├── Cargo.toml
└── tauri.conf.json
```

## ゲーム設計

詳細は `docs/` 配下を参照:
- `docs/GDD.md` — ゲームデザインドキュメント（世界観・コアループ・システム設計）
- `docs/TECH_SPEC.md` — 技術仕様（アーキテクチャ詳細・データモデル）
- `docs/ASSET_PROMPTS.md` — ビジュアルアセット生成用プロンプト集

## 開発フェーズ

`goals/` 配下にフェーズごとのゴールファイルがある。順番に実行する:

1. `goals/phase-01-scaffold.md` — プロジェクト雛形・ビルド通る状態
2. `goals/phase-02-core-loop.md` — コアゲームループ MVP（探索→回収→スタッシュ）
3. `goals/phase-03-desktop-widget.md` — デスクトップ常駐・システムトレイ
4. `goals/phase-04-content.md` — アイテム・エリア・イベントのコンテンツ充実
5. `goals/phase-05-economy.md` — 経済システム・マーケット
6. `goals/phase-06-visual.md` — ビジュアルアセット生成・UI仕上げ
7. `goals/phase-07-polish.md` — 演出・SE・チュートリアル・最終調整

## ルール（絶対厳守）

- 技術スタックを変更しない。上記スタック以外のフレームワーク・ライブラリを導入しない
- 各フェーズの goals/*.md を読んでからそのフェーズの作業を開始する
- `pnpm dev` でエラーなく起動する状態を常に維持する
- `pnpm test` と `cargo test` が通る状態を常に維持する
- コミットは機能単位で細かく。1つの巨大コミットにしない
- スコープを広げない。各フェーズの deliverables に書かれたものだけを作る
- 完璧を目指さない。動く状態を優先する
- 詰まったら 3回リトライして駄目なら最小限の実装でスキップし、次に進む
- アセット画像は `/gpt-image-bridge` スキルで生成する。`docs/ASSET_PROMPTS.md` のプロンプトを使う
- git commit に `Co-Authored-By: Claude` を含めない

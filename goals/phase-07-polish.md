# Phase 7: 演出・チュートリアル・最終仕上げ

## 目標
チュートリアル、SE、演出の最終仕上げ。「朝起きたら遊べるゲーム」の状態にする。

## /goal 条件
```
The game has a first-time tutorial that guides new players through their first expedition, stash placement, and item sale. Sound effects play for key actions (notification, item pickup, item sell, rare discovery). The game saves and loads correctly across restarts. A README with setup instructions exists. pnpm build produces a working distributable. All tests pass. Stop after 25 turns.
```

## Deliverables

### チュートリアル
- [ ] 初回起動検知
- [ ] ステップバイステップガイド:
  1. 「ようこそ ECHO DEPTH へ」導入テキスト
  2. ドローンの紹介
  3. 初回探索の開始（表層、30秒）
  4. 帰還 → アイテム確認
  5. スタッシュへの配置体験
  6. 鑑定の実行
  7. マーケットでの売却
  8. 「探索を続けてください」で自由プレイへ
- [ ] ツールチップ/ヘルプ:
  - 各UI要素にホバーツールチップ
  - 「?」アイコンで詳細説明

### サウンド
- [ ] Web Audio API でSE再生
- [ ] SE（フリー素材 or 生成）:
  - ソナーピン音（通知）
  - アイテムピックアップ音
  - アイテム配置音
  - 売却チャリン音
  - レア発見ファンファーレ
  - 判断ポイント警告音
  - 帰還完了音
- [ ] BGM: 深海アンビエント（ローファイ + 水中音）
- [ ] 音量設定（マスター / SE / BGM）
- [ ] ミュート切替

### セーブ・ロード
- [ ] 自動セーブ（操作ごと + 1分間隔）
- [ ] 起動時の自動ロード
- [ ] セーブデータの整合性チェック
- [ ] 新規ゲーム開始オプション

### 設定画面
- [ ] 音量設定
- [ ] ウィンドウモード設定
- [ ] 通知ON/OFF
- [ ] 自動常駐ON/OFF
- [ ] セーブデータリセット

### ビルド・配布
- [ ] `pnpm build` で Tauri バイナリ生成
- [ ] README.md に:
  - プロジェクト概要
  - セットアップ手順
  - 開発コマンド一覧
  - ビルド手順
  - スクリーンショット

### 最終チェック
- [ ] メモリリーク確認（長時間起動）
- [ ] エラーハンドリング（ネットワークなし、ファイル破損）
- [ ] 全画面の動作確認
- [ ] コンパクト/フルモード切替の安定性

## 完了条件
朝起きた人間が `pnpm dev` を実行し、チュートリアルを完了し、3回探索して、スタッシュ整理を楽しめる状態。

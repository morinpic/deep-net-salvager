# Phase 3: デスクトップ常駐・システムトレイ

## 目標
ゲームがデスクトップに常駐し、システムトレイから操作でき、探索中にOS通知が飛ぶ状態。

## /goal 条件
```
The game runs as a system tray application with a tray icon. Right-clicking the tray shows a menu with status and "Open Game" option. The game has two window modes: a compact mini-widget (300x200) and a full window (1280x720). OS notifications fire when an expedition completes. All tests pass. Stop after 25 turns.
```

## Deliverables
- [ ] システムトレイ実装（Tauri tray API）:
  - トレイアイコン表示
  - 右クリックメニュー: ステータス / ゲームを開く / 終了
  - アイコンにバッジ表示（探索中インジケータ）
- [ ] ウィンドウモード切替:
  - コンパクトモード（300×200）: ソナー表示 + 深度 + 通知のみ
  - フルモード（1280×720）: 全機能アクセス
  - トレイメニューまたはUI内ボタンで切替
- [ ] バックグラウンド探索:
  - ウィンドウを閉じても探索が進行（Rust 側でタイマー管理）
  - 帰還時にOS通知（Tauri notification API）
- [ ] コンパクトウィジェットUI:
  - 現在の探索ステータス（深度、バッテリー、残り時間）
  - ソナー風のアニメーション（簡易）
  - クイックアクションボタン（帰還指示）
- [ ] 起動時の自動常駐オプション

## やらないこと
- 判断ポイントの通知（Phase 4 で追加）
- Always-on-top の高度な制御
- macOS / Windows の個別最適化（基本動作のみ）

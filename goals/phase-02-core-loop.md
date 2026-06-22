# Phase 2: コアゲームループ MVP

## 目標
探索→回収→スタッシュ整理の基本ループが動く状態。プレースホルダーUIで良いが、ゲームとして「遊べる」こと。

## /goal 条件
```
The game has a working core loop: player can start an expedition (with a timer countdown), expedition returns items after the timer, items appear in a grid-based stash where they can be dragged and placed like Tetris pieces, and items can be sold for Bits currency. All existing tests pass. Stop after 30 turns.
```

## Deliverables
- [ ] SQLite スキーマ作成（docs/TECH_SPEC.md 参照）
- [ ] Zustand ストア: PlayerState, ExpeditionState, StashState
- [ ] 探索システム基本実装:
  - ドローン派遣（エリア選択 → タイマー開始）
  - タイマー進行（実時間、最短30秒でテスト可能に）
  - 帰還時にランダムアイテム生成（3-5個）
- [ ] アイテム生成システム:
  - レアリティ抽選（C/B/A/S/SS）
  - 形状ランダム生成（1×1, 1×2, 2×2, L字 など5種以上）
  - カテゴリ・名前・値段の自動設定
- [ ] スタッシュ（グリッドインベントリ）:
  - 10×10 グリッド表示
  - アイテムのドラッグ＆ドロップ配置
  - 回転（90度ずつ）
  - 衝突判定（重なり防止）
  - 配置済みアイテムの移動・取り出し
- [ ] 基本経済:
  - NPC売却（アイテム → Bits）
  - 通貨表示
- [ ] 画面遷移: 探索画面 ↔ スタッシュ画面 ↔ ショップ画面
- [ ] セーブ/ロード（SQLite 経由）

## やらないこと
- 判断ポイント（Phase 4）
- 回路基板パターン（Phase 4）
- 鑑定・修理システム（Phase 4）
- デスクトップ常駐（Phase 3）
- ビジュアルアセット（Phase 6）

## 技術メモ
- スタッシュのグリッドは PixiJS で描画。React と PixiJS の橋渡しは @pixi/react を使用
- アイテムの形状は 2D boolean 配列で表現
- ドラッグ＆ドロップは PixiJS の interaction system を使用

# Phase 5: 経済システム・マーケット

## 目標
プレイヤー間のオークション、コレクション図鑑、ドローン強化の経済循環を完成させる。

## /goal 条件
```
The game has a marketplace where items can be listed for sale and bought by simulated NPC buyers with price fluctuations. A collection/museum screen shows discovered item types with completion percentage. Drones can be upgraded with equipment purchased using Bits. The economy loop is complete: dive -> sell -> upgrade -> dive deeper. All tests pass. Stop after 30 turns.
```

## Deliverables

### マーケット
- [ ] NPC即売（固定価格、即時）
- [ ] オークション風システム:
  - アイテムを出品（開始価格設定）
  - シミュレートNPC買い手が入札（時間経過で価格変動）
  - 落札通知
  - 手数料（売値の10%）
- [ ] 未鑑定売り:
  - 未鑑定アイテムをそのまま出品可能
  - NPC買い手はレアリティに応じた確率で高値/安値入札
- [ ] マーケット価格の動的変動:
  - 供給過多のアイテムは値下がり
  - レアアイテムは時間経過で値上がり
- [ ] 売買履歴表示

### コレクション図鑑
- [ ] 全アイテムタイプの図鑑画面
- [ ] 発見済み/未発見の表示
- [ ] コンプリート率表示
- [ ] カテゴリ別フィルタ
- [ ] レアリティ別フィルタ
- [ ] 初発見時の演出（NEW バッジ）
- [ ] コレクション報酬（特定コンプでボーナスアイテム）

### ドローン強化
- [ ] 装備ショップ:
  - ソナー（発見確率UP）
  - アーム（回収速度UP）
  - バッテリー（行動力UP）
  - シールド（リスク軽減）
- [ ] 装備のグレード（Mk.I → Mk.II → Mk.III）
- [ ] 装備の着脱UI
- [ ] ドローン名のカスタマイズ
- [ ] ステータス比較表示

### 進行システム
- [ ] 各層の解放条件UI
- [ ] 進行度表示（全体の達成率）
- [ ] 統計画面（総潜航回数、総回収数、最深記録など）

## やらないこと
- Steam マーケット連携（将来拡張）
- リアルマネー要素
- マルチプレイヤー

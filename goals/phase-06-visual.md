# Phase 6: ビジュアルアセット生成・UI仕上げ

## 目標
gpt-image-bridge でビジュアルアセットを生成し、プレースホルダーを全て本物のアートに置換。UIの見た目を製品品質に仕上げる。

## /goal 条件
```
All placeholder graphics have been replaced with generated artwork. The game has a cohesive cyberpunk deep-sea visual theme. The stash grid shows circuit patterns with glowing effects. Item icons are distinct per rarity tier. The sonar widget has an animated radar sweep. The game looks visually polished and ready for Steam screenshots. All tests pass. Stop after 30 turns.
```

## Deliverables

### アセット生成（/gpt-image-bridge 使用）
`docs/ASSET_PROMPTS.md` のプロンプトを使って以下を生成:
- [ ] アプリアイコン（512x512 + 32x32 トレイ用）
- [ ] メインウィンドウ背景
- [ ] スタッシュ画面背景（回路基板パターン）
- [ ] サルベージドローン（デフォルト + アップグレード）
- [ ] アイテムアイコン（各レアリティ代表 5種以上）
- [ ] ソナー画面テクスチャ
- [ ] 深度メーター
- [ ] 通知バナー
- [ ] エリアイラスト（表層 + 深層 の最低2枚）

### UI ビジュアル仕上げ
- [ ] カラーパレット統一:
  - 背景: #0a1628 (deep navy)
  - アクセント: #00f0ff (cyan)
  - サブ: #7b2fff (purple)
  - 警告: #ff3366 (red-pink)
  - 成功: #00ff88 (green)
  - レジェンダリー: #ffd700 (gold)
- [ ] フォント設定（等幅フォント: JetBrains Mono or similar）
- [ ] CRT スキャンライン効果（CSS/PixiJS フィルタ）
- [ ] アイテムレアリティの視覚的区別（枠色 + グロー強度）
- [ ] 回路基板のグロー演出（PixiJS filters: GlowFilter）
- [ ] 探索中のアンビエントアニメーション（浮遊パーティクル）
- [ ] 鑑定結果判明の演出（カード反転 + フラッシュ）
- [ ] レジェンダリー発見の特別演出（画面全体フラッシュ + パーティクル爆発）

### Framer Motion アニメーション
- [ ] 画面遷移トランジション
- [ ] アイテムドロップ時のバウンスアニメーション
- [ ] 通知の出現/消失アニメーション
- [ ] ボタンのホバー/タップ効果
- [ ] 数値変化（通貨増減）のカウントアップアニメーション

## 注意
- 生成した画像は `src/assets/` 配下に保存
- 各画像は適切なサイズに圧縮（WebP 推奨）
- アセットのロードにはプレースホルダー → 実アセットのフォールバック対応を入れる

# Technical Specification — Deep Net Salvager

## データモデル

### Item
```typescript
interface Item {
  id: string
  name: string
  description: string
  category: 'data_fragment' | 'hardware_relic' | 'software_artifact' | 'crypto_asset' | 'anomaly'
  rarity: 'C' | 'B' | 'A' | 'S' | 'SS'
  shape: number[][]          // 2D grid shape (e.g. [[1,1],[1,0]] for L-shape)
  width: number
  height: number
  condition: number          // 0-100
  identified: boolean        // 鑑定済みか
  encrypted: boolean         // 暗号化されているか
  encryptionLevel: number    // 0-5
  provenance: {
    layer: string            // 発見層
    area: string             // 発見エリア
    depth: number            // 発見深度
    timestamp: number        // 発見日時
  }
  baseValue: number          // 基本価値（Bit）
  circuitBonus: number       // 回路接続ボーナス倍率
  iconAsset: string          // アセットパス
}
```

### StashGrid
```typescript
interface StashGrid {
  width: number
  height: number
  cells: (string | null)[][]       // item.id or null
  circuitPattern: boolean[][]      // 回路パターン（通電可能セル）
  placedItems: PlacedItem[]
}

interface PlacedItem {
  itemId: string
  x: number
  y: number
  rotation: 0 | 90 | 180 | 270
  powered: boolean                  // 回路上に配置されているか
  connections: string[]             // 接続されている他アイテムのID
}
```

### Expedition
```typescript
interface Expedition {
  id: string
  status: 'preparing' | 'diving' | 'returning' | 'completed' | 'failed'
  droneId: string
  targetLayer: string
  targetDepth: number
  startTime: number
  estimatedDuration: number        // ms
  currentDepth: number
  battery: number                  // 0-100
  cargo: Item[]
  cargoCapacity: number
  events: ExpeditionEvent[]
  decisionPoints: DecisionPoint[]
}

interface DecisionPoint {
  id: string
  type: 'scan' | 'explore' | 'pursue' | 'compress' | 'retreat'
  description: string
  risk: number                     // 0-1
  reward: number                   // 0-1
  batteryCost: number
  timeCost: number
  resolved: boolean
  choice: 'accept' | 'decline' | 'auto' | null
  expiresAt: number                // 自動選択までの時間
}

interface ExpeditionEvent {
  type: 'discovery' | 'hazard' | 'rival' | 'anomaly'
  description: string
  timestamp: number
  outcome: string
}
```

### Drone
```typescript
interface Drone {
  id: string
  name: string
  equipment: {
    sonar: Equipment | null        // 発見確率UP
    arm: Equipment | null          // 回収速度UP
    battery: Equipment | null      // 行動力UP
    shield: Equipment | null       // リスク軽減
  }
  stats: {
    maxDepth: number
    cargoCapacity: number
    batteryCapacity: number
    scanRange: number
  }
  skin: string                     // 外装
}
```

### Player
```typescript
interface PlayerState {
  bits: number                     // 基本通貨
  echoCoins: number                // プレミアム通貨
  stash: StashGrid
  drones: Drone[]
  activeExpeditions: Expedition[]
  collection: CollectionEntry[]    // 図鑑
  unlockedLayers: string[]
  stats: {
    totalDives: number
    totalItemsRecovered: number
    totalBitsEarned: number
    deepestDepth: number
    rareFinds: number
  }
}
```

## SQLite スキーマ

```sql
CREATE TABLE items (
  id TEXT PRIMARY KEY,
  data TEXT NOT NULL  -- JSON serialized Item
);

CREATE TABLE stash (
  id INTEGER PRIMARY KEY DEFAULT 1,
  data TEXT NOT NULL  -- JSON serialized StashGrid
);

CREATE TABLE expeditions (
  id TEXT PRIMARY KEY,
  data TEXT NOT NULL  -- JSON serialized Expedition
);

CREATE TABLE player (
  id INTEGER PRIMARY KEY DEFAULT 1,
  data TEXT NOT NULL  -- JSON serialized PlayerState
);

CREATE TABLE market_listings (
  id TEXT PRIMARY KEY,
  item_id TEXT NOT NULL,
  price INTEGER NOT NULL,
  listed_at INTEGER NOT NULL,
  sold_at INTEGER,
  buyer TEXT
);

CREATE TABLE collection (
  item_type TEXT PRIMARY KEY,
  first_found_at INTEGER,
  count INTEGER DEFAULT 0,
  best_condition INTEGER DEFAULT 0
);
```

## Tauri IPC Commands

### 探索系
- `start_expedition(drone_id, layer, target_depth)` → `Expedition`
- `get_expedition_status(expedition_id)` → `Expedition`
- `resolve_decision(expedition_id, decision_id, choice)` → `ExpeditionEvent`
- `abort_expedition(expedition_id)` → `Expedition`
- `complete_expedition(expedition_id)` → `Item[]`

### スタッシュ系
- `get_stash()` → `StashGrid`
- `place_item(item_id, x, y, rotation)` → `PlacedItem`
- `remove_item(item_id)` → `Item`
- `identify_item(item_id)` → `Item`
- `repair_item(item_id)` → `Item`
- `check_connections()` → `Connection[]`

### 経済系
- `sell_item(item_id)` → `{ bits: number }`
- `list_market()` → `MarketListing[]`
- `buy_item(listing_id)` → `Item`

### システム
- `get_player_state()` → `PlayerState`
- `save_game()` → `void`
- `load_game()` → `PlayerState`
- `get_notifications()` → `Notification[]`

## デスクトップ常駐の実装方針

### システムトレイ
- Tauri のシステムトレイ API を使用
- トレイアイコンに深度メーター表示（アイコン動的更新）
- 右クリックメニュー: ステータス確認、クイック判断、ゲーム画面を開く

### 通知
- Tauri の通知 API（OS ネイティブ通知）
- 判断ポイント到達時にトースト通知
- 帰還完了時にサウンド付き通知

### ウィンドウモード
- **コンパクトモード**: 300×200px のミニウィジェット（常に手前表示可能）
- **フルモード**: 1280×720px のメインウィンドウ（スタッシュ整理・マーケット）
- モード切替はシステムトレイから

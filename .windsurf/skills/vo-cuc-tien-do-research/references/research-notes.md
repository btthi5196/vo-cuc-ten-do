# Vô Cực Tiên Đồ - Research Notes & Design Proposal

## Research Summary

### Original Game Sources
- **Official Name**: Vô Cực Tiên Đồ CMN (Original: Great Immortal Emperor)
- **Developer**: WINDFORCE INC. (CMN Online)
- **Genre**: Idle cultivation RPG with chat/social features
- **Platform**: Mobile (Android/iOS) with PC emulation support
- **Core Theme**: Tu tiên chân chính (authentic cultivation) from mortal to immortal emperor

### Key Game Mechanics Found

#### 1. Core Idle Loop
- **Offline Progress**: Players gain cultivation base even when offline
- **Passive Cultivation**: Auto-gains every 5 seconds with random ranges
- **DIY Element**: Players can design and customize their immortal mansion (Gia Viên Đông Phủ)

#### 2. Cultivation Realm System (Based on Xianxia Standards)
```
Luyện Khí (1-9 tầng) → Trúc Cơ → Kim Đan → Nguyên Anh → Hóa Thần/Phân Thần → 
Hợp Thể → Luyện Hư → Đại Thừa → Độ Kiếp → Tiên Nhân → Tiên Vương → Vô Cực...
```

#### 3. Core Features Identified
- **Breakthrough System**: Realm advancement with success/failure mechanics
- **Resource Management**: Spirit stones, herbs, pills, treasures
- **Companion System**: Spirit beasts for combat and cultivation assistance
- **Alchemy**: Pill refinement for cultivation boosts
- **Secret Realms**: Time-limited instances for resource gathering

## Proposed Design for React Implementation

### 1. State Management Architecture (Zustand)

```typescript
interface GameState {
  player: {
    name: string
    realm: string
    realmLevel: number
    cultivationBase: number
    maxCultivationBase: number
    breakthroughAttempts: number
    // Character stats
    level: number
    attributes: {
      chanKhi: number      // Chân Khí
      cotCan: number       // Cốt Căn
      thePhach: number     // Thể Phách
      thanPhap: number     // Thân Pháp
      linhLuc: number      // Linh Lực
    }
    combatStats: {
      congKich: number     // Công Kích
      phongThu: number     // Phòng Thủ
      tocDo: number        // Tốc Độ
      hp: number
      maxHp: number
      mp: number
      maxMp: number
    }
    equipment: EquipmentSlots
  }
  resources: {
    spiritStones: number
    herbs: Herb[]
    pills: Pill[]
    treasures: Treasure[]
  }
  companions: SpiritBeast[]
  mansion: MansionState
  inventory: InventoryState
  lastOnline: timestamp
  settings: {
    autoSave: boolean
    notifications: boolean
  }
}

interface EquipmentSlots {
  vuKhi: EquipmentItem | null     // Vũ Khí
  phapBao: EquipmentItem | null   // Pháp Bảo
  yPhuc: EquipmentItem | null     // Y Phục
  hoThanh: EquipmentItem | null   // Hộ Thân
  trangSuc: EquipmentItem | null  // Trang Sức
  daiTay: EquipmentItem | null     // Đài Tay
  hai: EquipmentItem | null        // Hài
  itemDacBiet: EquipmentItem | null // Item Đặc Biệt
}

interface InventoryState {
  slots: (Item | null)[]
  maxSlots: number
  selectedCategory: ItemCategory
  sortBy: 'rarity' | 'type' | 'level' | 'recent'
}

interface Item {
  id: string
  name: string
  description: string
  type: ItemType
  rarity: 'common' | 'uncommon' | 'rare' | 'epic' | 'legendary'
  quantity: number
  stackable: boolean
  icon: string
  stats?: ItemStats
}

interface EquipmentItem extends Item {
  slot: EquipmentSlotType
  requirements: {
    level?: number
    realm?: string
    attributes?: Partial<CharacterAttributes>
  }
}

type ItemCategory = 'all' | 'weapons' | 'armor' | 'pills' | 'herbs' | 'treasures' | 'materials'
type ItemType = 'vuKhi' | 'phapBao' | 'yPhuc' | 'danDuoc' | 'tienThao' | 'linhThach' | 'nguyenLieu'
type EquipmentSlotType = 'vuKhi' | 'phapBao' | 'yPhuc' | 'hoThanh' | 'trangSuc' | 'daiTay' | 'hai' | 'itemDacBiet'

interface CharacterAttributes {
  chanKhi: number
  cotCan: number
  thePhach: number
  thanPhap: number
  linhLuc: number
}

interface ItemStats {
  congKich?: number
  phongThu?: number
  tocDo?: number
  hp?: number
  mp?: number
  chanKhi?: number
  cotCan?: number
  thePhach?: number
  thanPhap?: number
  linhLuc?: number
}
```

### 2. Core Component Design

#### Main Layout
- **Mobile-first responsive design**
- **Dark theme with purple/gold/cyan gradients**
- **Bottom navigation for mobile, sidebar for desktop**
- **Always-visible cultivation progress bar**

#### Key Components
1. **CultivationProgress**: Main progress bar with auto-cultivation toggle
2. **RealmDisplay**: Current realm with breakthrough button
3. **ResourcePanel**: Spirit stones, herbs, pills inventory
4. **CompanionGrid**: Spirit beast management
5. **MansionBuilder**: DIY immortal mansion customization
6. **ChatPanel**: Social interaction system
7. **AlchemyLab**: Pill refinement interface
8. **SecretRealmEntry**: Instance portal with timers

### 2.1 Character UI Design (Nhân Vật Tab)

#### Character Sheet Layout
```
┌─────────────────────────────────────┐
│           CHARACTER INFO             │
│  [Avatar]  Name: [Tên Nhân Vật]     │
│            Realm: Kim Đan Tầng 3     │
│            Level: 156                │
├─────────────────────────────────────┤
│         CORE ATTRIBUTES              │
│  Chân Khí:     1,250 (+150)         │
│  Cốt Căn:      980 (+120)           │
│  Thể Phách:    1,100 (+100)         │
│  Thân Pháp:    850 (+80)            │
│  Linh Lực:     2,000 (+200)         │
├─────────────────────────────────────┤
│      EQUIPMENT SLOTS                 │
│  [Vũ Khí]    [Pháp Bảo]              │
│  [Mũ]         [Hộ Thân]              │
│  [Trang Sức]  [Đài Tay]              │
│  [Hài]       [Item Đặc Biệt]         │
├─────────────────────────────────────┤
│      COMBAT STATS                    │
│  Công Kích:  2,500                  │
│  Phòng Thủ:  1,800                  │
│  Tốc Độ:     1,200                  │
│  HP:         15,000/15,000          │
│  MP:         8,000/8,000            │
└─────────────────────────────────────┘
```

#### Character Visual Design
- **Avatar**: Animated character sprite that changes based on realm
- **Equipment Visualization**: 2D paper doll system showing equipped items
- **Realm Effects**: Visual aura/particles around character based on cultivation level
- **Attribute Bars**: Color-coded progress bars for each core attribute
- **Equipment Rarity**: Border colors (White → Green → Blue → Purple → Gold)

### 2.2 Inventory System Design

#### Inventory Layout
```
┌─────────────────────────────────────┐
│  INVENTORY        [Filter] [Sort]   │
│  ┌─────────────────────────────────┐ │
│  │ [Item] [Item] [Item] [Item] [Item]│ │
│  │ [Item] [Item] [Item] [Item] [Item]│ │
│  │ [Item] [Item] [Item] [Item] [Item]│ │
│  │ [Item] [Item] [Item] [Item] [Item]│ │
│  │ [Item] [Item] [Item] [Item] [Item]│ │
│  │ [Item] [Item] [Item] [Item] [Item]│ │
│  └─────────────────────────────────┘ │
├─────────────────────────────────────┤
│  CATEGORIES                         │
│  [All] [Weapons] [Armor] [Pills]   │
│  [Herbs] [Treasures] [Materials]   │
├─────────────────────────────────────┤
│  SELECTED ITEM DETAILS              │
│  ┌─────────────────────────────────┐ │
│  │ [Item Icon]  Tên Item           │ │
│  │              Rarity: ★★★☆☆     │ │
│  │              Type: Vũ Khí       │ │
│  │              Stats: +150 Công Kích│ │
│  │              Description:        │ │
│  │              Thanh kiếm cổ       │ │
│  │              chứa linh khí...    │ │
│  │              [Equip] [Sell] [Fuse]│ │
│  └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

#### Inventory Features
- **Grid System**: 6x6 grid (36 slots) with expandable storage
- **Item Stacking**: Auto-stack for consumables (pills, herbs)
- **Drag & Drop**: Equip items by dragging to equipment slots
- **Quick Sort**: By rarity, type, level, recently obtained
- **Item Comparison**: Show stat differences when hovering over equipment slot
- **Bulk Operations**: Select multiple items for selling/fusing

#### Item Categories & Icons
- **Vũ Khí**: ⚔️ Swords, staves, spears
- **Pháp Bảo**: 📜 Talismans, seals, magical items
- **Y Phục**: 🧥 Robes, armor, cultivation garments
- **Đan Dược**: 💊 Pills, elixirs, cultivation aids
- **Tiên Thảo**: 🌿 Herbs, spiritual plants
- **Linh Thạch**: 💎 Spirit stones, currency
- **Nguyên Liệu**: 🔨 Crafting materials

### 2.3 React Component Implementation

#### CharacterSheet Component
```typescript
interface CharacterSheetProps {
  player: PlayerState
  onEquipmentChange: (slot: EquipmentSlotType, item: EquipmentItem | null) => void
}

const CharacterSheet: React.FC<CharacterSheetProps> = ({ player, onEquipmentChange }) => {
  return (
    <div className="character-sheet bg-gradient-to-b from-purple-900/90 to-purple-950/90 rounded-lg p-4 text-white">
      {/* Character Info */}
      <div className="flex items-center gap-4 mb-6">
        <div className="relative">
          <div className="w-20 h-20 rounded-full bg-gradient-to-br from-purple-400 to-purple-600 flex items-center justify-center">
            <span className="text-2xl">👤</span>
          </div>
          {/* Realm aura effect */}
          <div className={`absolute inset-0 rounded-full ${getRealmAuraClass(player.realm)} animate-pulse`} />
        </div>
        <div>
          <h2 className="text-xl font-bold">{player.name}</h2>
          <p className="text-purple-300">{player.realm} Tầng {player.realmLevel}</p>
          <p className="text-sm text-gray-400">Level {player.level}</p>
        </div>
      </div>

      {/* Core Attributes */}
      <div className="mb-6">
        <h3 className="text-lg font-semibold mb-3 text-purple-300">Thuộc Tính Cốt Lõi</h3>
        <div className="space-y-2">
          {Object.entries(player.attributes).map(([key, value]) => (
            <div key={key} className="flex justify-between items-center">
              <span className="text-sm">{getAttributeDisplayName(key)}</span>
              <div className="flex items-center gap-2">
                <div className="w-24 h-2 bg-gray-700 rounded-full overflow-hidden">
                  <div 
                    className="h-full bg-gradient-to-r from-purple-400 to-purple-600 transition-all duration-300"
                    style={{ width: `${(value / getAttributeMax(key)) * 100}%` }}
                  />
                </div>
                <span className="text-sm font-mono">{formatNumber(value)}</span>
              </div>
            </div>
          ))}
        </div>
      </div>

      {/* Equipment Slots */}
      <div className="mb-6">
        <h3 className="text-lg font-semibold mb-3 text-purple-300">Trang Bị</h3>
        <div className="grid grid-cols-4 gap-2">
          {Object.entries(player.equipment).map(([slot, item]) => (
            <EquipmentSlot
              key={slot}
              slot={slot as EquipmentSlotType}
              item={item}
              onEquip={(newItem) => onEquipmentChange(slot as EquipmentSlotType, newItem)}
            />
          ))}
        </div>
      </div>

      {/* Combat Stats */}
      <div>
        <h3 className="text-lg font-semibold mb-3 text-purple-300">Thông Số Chiến Đấu</h3>
        <div className="grid grid-cols-2 gap-4">
          <div className="space-y-2">
            <div className="flex justify-between">
              <span className="text-sm">Công Kích</span>
              <span className="text-sm font-bold text-red-400">{formatNumber(player.combatStats.congKich)}</span>
            </div>
            <div className="flex justify-between">
              <span className="text-sm">Phòng Thủ</span>
              <span className="text-sm font-bold text-blue-400">{formatNumber(player.combatStats.phongThu)}</span>
            </div>
            <div className="flex justify-between">
              <span className="text-sm">Tốc Độ</span>
              <span className="text-sm font-bold text-green-400">{formatNumber(player.combatStats.tocDo)}</span>
            </div>
          </div>
          <div className="space-y-2">
            <div className="flex justify-between">
              <span className="text-sm">HP</span>
              <span className="text-sm font-bold text-red-400">
                {formatNumber(player.combatStats.hp)}/{formatNumber(player.combatStats.maxHp)}
              </span>
            </div>
            <div className="flex justify-between">
              <span className="text-sm">MP</span>
              <span className="text-sm font-bold text-blue-400">
                {formatNumber(player.combatStats.mp)}/{formatNumber(player.combatStats.maxMp)}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};
```

#### InventoryGrid Component
```typescript
interface InventoryGridProps {
  inventory: InventoryState
  selectedItem: Item | null
  onItemSelect: (item: Item | null) => void
  onItemUse: (item: Item) => void
  onItemEquip: (item: EquipmentItem) => void
}

const InventoryGrid: React.FC<InventoryGridProps> = ({
  inventory,
  selectedItem,
  onItemSelect,
  onItemUse,
  onItemEquip
}) => {
  const filteredItems = getFilteredItems(inventory);
  
  return (
    <div className="inventory bg-gradient-to-b from-gray-900/90 to-gray-950/90 rounded-lg p-4 text-white">
      {/* Header */}
      <div className="flex justify-between items-center mb-4">
        <h3 className="text-lg font-semibold">Hành Trang</h3>
        <div className="flex gap-2">
          <select
            value={inventory.selectedCategory}
            onChange={(e) => updateCategory(e.target.value as ItemCategory)}
            className="bg-gray-800 text-white px-3 py-1 rounded text-sm"
          >
            <option value="all">Tất Cả</option>
            <option value="weapons">Vũ Khí</option>
            <option value="armor">Giáp Trụ</option>
            <option value="pills">Đan Dược</option>
            <option value="herbs">Tiên Thảo</option>
            <option value="treasures">Bảo Vật</option>
            <option value="materials">Nguyên Liệu</option>
          </select>
          <select
            value={inventory.sortBy}
            onChange={(e) => updateSort(e.target.value as any)}
            className="bg-gray-800 text-white px-3 py-1 rounded text-sm"
          >
            <option value="rarity">Độ Hiếm</option>
            <option value="type">Loại</option>
            <option value="level">Cấp</option>
            <option value="recent">Gần Đây</option>
          </select>
        </div>
      </div>

      {/* Item Grid */}
      <div className="grid grid-cols-6 gap-2 mb-4">
        {inventory.slots.map((item, index) => (
          <ItemSlot
            key={index}
            item={item}
            isSelected={selectedItem?.id === item?.id}
            onClick={() => onItemSelect(item)}
          />
        ))}
      </div>

      {/* Item Details */}
      {selectedItem && (
        <ItemDetails
          item={selectedItem}
          onUse={() => onItemUse(selectedItem)}
          onEquip={() => selectedItem.type === 'vuKhi' || selectedItem.type === 'yPhuc' ? 
            onItemEquip(selectedItem as EquipmentItem) : null
          }
        />
      )}
    </div>
  );
};

const ItemSlot: React.FC<{
  item: Item | null
  isSelected: boolean
  onClick: () => void
}> = ({ item, isSelected, onClick }) => {
  if (!item) {
    return (
      <div className="w-12 h-12 bg-gray-800 rounded border border-gray-700" />
    );
  }

  return (
    <div
      onClick={onClick}
      className={`w-12 h-12 rounded border-2 flex items-center justify-center cursor-pointer transition-all
        ${getRarityBorderClass(item.rarity)}
        ${isSelected ? 'ring-2 ring-purple-400' : ''}
        hover:scale-105
      `}
    >
      <div className="text-center">
        <div className="text-lg">{getItemIcon(item.type)}</div>
        {item.quantity > 1 && (
          <div className="text-xs text-white bg-gray-900 rounded px-1">
            {item.quantity}
          </div>
        )}
      </div>
    </div>
  );
};
```

#### ItemDetails Component
```typescript
const ItemDetails: React.FC<{
  item: Item
  onUse: () => void
  onEquip: (() => void) | null
}> = ({ item, onUse, onEquip }) => {
  return (
    <div className="bg-gray-800 rounded-lg p-4 border border-gray-700">
      <div className="flex gap-4">
        <div className={`w-16 h-16 rounded ${getRarityBgClass(item.rarity)} flex items-center justify-center text-2xl`}>
          {getItemIcon(item.type)}
        </div>
        <div className="flex-1">
          <h4 className="font-bold text-lg">{item.name}</h4>
          <div className="flex items-center gap-2 mb-2">
            <span className={`text-sm ${getRarityTextColor(item.rarity)}`}>
              {getRarityStars(item.rarity)}
            </span>
            <span className="text-xs text-gray-400">{getItemTypeDisplayName(item.type)}</span>
          </div>
          <p className="text-sm text-gray-300 mb-3">{item.description}</p>
          
          {/* Item Stats */}
          {item.stats && (
            <div className="mb-3">
              <div className="text-xs text-gray-400 mb-1">Thuộc tính:</div>
              <div className="grid grid-cols-2 gap-1 text-sm">
                {Object.entries(item.stats).map(([stat, value]) => (
                  <div key={stat} className="text-green-400">
                    +{value} {getStatDisplayName(stat)}
                  </div>
                ))}
              </div>
            </div>
          )}

          {/* Action Buttons */}
          <div className="flex gap-2">
            {onEquip && (
              <button
                onClick={onEquip}
                className="px-3 py-1 bg-purple-600 hover:bg-purple-700 rounded text-sm transition-colors"
              >
                Trang Bị
              </button>
            )}
            {onUse && (
              <button
                onClick={onUse}
                className="px-3 py-1 bg-blue-600 hover:bg-blue-700 rounded text-sm transition-colors"
              >
                Sử Dụng
              </button>
            )}
            <button
              className="px-3 py-1 bg-gray-600 hover:bg-gray-700 rounded text-sm transition-colors"
            >
              Bán
            </button>
          </div>
        </div>
      </div>
    </div>
  );
};
```

### 2.4 Utility Functions

```typescript
// Rarity helpers
const getRarityBorderClass = (rarity: string) => {
  const classes = {
    common: 'border-gray-500',
    uncommon: 'border-green-500',
    rare: 'border-blue-500',
    epic: 'border-purple-500',
    legendary: 'border-yellow-500'
  };
  return classes[rarity as keyof typeof classes] || 'border-gray-500';
};

const getRarityBgClass = (rarity: string) => {
  const classes = {
    common: 'bg-gray-600',
    uncommon: 'bg-green-600',
    rare: 'bg-blue-600',
    epic: 'bg-purple-600',
    legendary: 'bg-yellow-600'
  };
  return classes[rarity as keyof typeof classes] || 'bg-gray-600';
};

const getRarityStars = (rarity: string) => {
  const stars = {
    common: '★☆☆☆☆',
    uncommon: '★★☆☆☆',
    rare: '★★★☆☆',
    epic: '★★★★☆',
    legendary: '★★★★★'
  };
  return stars[rarity as keyof typeof stars] || '★☆☆☆☆';
};

// Item helpers
const getItemIcon = (type: ItemType) => {
  const icons = {
    vuKhi: '⚔️',
    phapBao: '📜',
    yPhuc: '🧥',
    danDuoc: '💊',
    tienThao: '🌿',
    linhThach: '💎',
    nguyenLieu: '🔨'
  };
  return icons[type] || '📦';
};

const getItemTypeDisplayName = (type: ItemType) => {
  const names = {
    vuKhi: 'Vũ Khí',
    phapBao: 'Pháp Bảo',
    yPhuc: 'Y Phục',
    danDuoc: 'Đan Dược',
    tienThao: 'Tiên Thảo',
    linhThach: 'Linh Thạch',
    nguyenLieu: 'Nguyên Liệu'
  };
  return names[type] || 'Khác';
};

// Attribute helpers
const getAttributeDisplayName = (key: string) => {
  const names = {
    chanKhi: 'Chân Khí',
    cotCan: 'Cốt Căn',
    thePhach: 'Thể Phách',
    thanPhap: 'Thân Pháp',
    linhLuc: 'Linh Lực'
  };
  return names[key as keyof typeof names] || key;
};

const getAttributeMax = (key: string) => {
  // Max values based on realm
  return 9999;
};

// Realm visual helpers
const getRealmAuraClass = (realm: string) => {
  const auras = {
    'Luyện Khí': 'bg-gray-400',
    'Trúc Cơ': 'bg-green-400',
    'Kim Đan': 'bg-yellow-400',
    'Nguyên Anh': 'bg-blue-400',
    'Hóa Thần': 'bg-purple-400',
    'Hợp Thể': 'bg-red-400',
    'Luyện Hư': 'bg-indigo-400',
    'Đại Thừa': 'bg-cyan-400',
    'Độ Kiếp': 'bg-orange-400',
    'Tiên Nhân': 'bg-pink-400',
    'Tiên Vương': 'bg-rose-400',
    'Vô Cực': 'bg-gradient-to-r from-purple-400 to-yellow-400'
  };
  return auras[realm as keyof typeof auras] || 'bg-gray-400';
};
```

### 3. Game Mechanics Implementation

#### Cultivation System
```typescript
// Idle calculation based on time offline
const calculateOfflineProgress = (lastOnline: number) => {
  const timeDiff = Date.now() - lastOnline;
  const baseRate = getCultivationRate(player.realm, player.realmLevel);
  const companionBonus = calculateCompanionBonus(companions);
  const totalGain = (timeDiff / 5000) * baseRate * (1 + companionBonus);
  return Math.floor(totalGain);
};
```

#### Breakthrough System
```typescript
const attemptBreakthrough = () => {
  const baseChance = 0.7; // 70% base success
  const realmPenalty = player.realmLevel * 0.05; // Harder for higher levels
  const finalChance = Math.max(0.3, baseChance - realmPenalty);
  
  if (Math.random() < finalChance) {
    // Success: advance realm
    advanceRealm();
    triggerSuccessAnimation();
  } else {
    // Failure: cultivation setback or temporary debuff
    applyCultivationSetback();
    triggerFailureAnimation();
  }
};
```

#### Companion System
```typescript
interface SpiritBeast {
  id: string;
  name: string;
  rank: number; // 1-5 stars
  evolution: number;
  cultivationBonus: number; // % bonus to cultivation rate
  combatPower: number;
  abilities: Ability[];
}
```

#### Alchemy System
```typescript
const refinePill = (recipe: PillRecipe, herbs: Herb[]) => {
  const successChance = calculateAlchemySuccess(player.alchemySkill, recipe.difficulty);
  const qualityRoll = Math.random();
  
  let quality: 'common' | 'good' | 'perfect';
  if (qualityRoll > 0.9) quality = 'perfect';
  else if (qualityRoll > 0.6) quality = 'good';
  else quality = 'common';
  
  return {
    success: Math.random() < successChance,
    quality,
    potency: recipe.basePotency * qualityMultiplier[quality]
  };
};
```

### 4. UI/UX Design Specifications

#### Color Scheme
- **Primary**: Purple gradient (#6B46C1 → #9333EA)
- **Secondary**: Gold accents (#F59E0B)
- **Background**: Dark with subtle particle effects
- **Text**: White with cyan highlights for important values

#### Animation Requirements
- **Breakthrough**: Screen shake + particle burst + success/fail modal
- **Cultivation**: Smooth progress bar with glow effect
- **Realm Advancement**: Fade transition with new realm announcement
- **Resource Gain**: Floating text notifications

#### Layout Structure
```
┌─────────────────────────────────────┐
│ Cultivation Progress Bar (Always)   │
├─────────────────────────────────────┤
│                                     │
│        Main Content Area             │
│   (Tab: Tu Luyện | Nhân Vật |       │
│    Động Phủ | Linh Thú | Đan Dược   │
│    | Bí Cảnh | Tán Gẫu | Phi Thăng) │
│                                     │
├─────────────────────────────────────┤
│     Bottom Navigation (Mobile)      │
└─────────────────────────────────────┘
```

### 5. Balance Guidelines

#### Early Game (Luyện Khí → Kim Đan)
- Fast progression to keep players engaged
- High breakthrough success rates (70-80%)
- Generous resource drops
- Simple companion system (1-2 beasts)

#### Mid Game (Kim Đan → Hóa Thần)
- Moderate progression speed
- Breakthrough success rates 50-70%
- Require strategic resource management
- Unlock alchemy and secret realms
- Companion evolution system

#### Late Game (Hóa Thần → Vô Cực)
- Slow, meaningful progression
- Breakthrough success rates 30-50%
- Complex optimization required
- Rare resource hunting
- Advanced companion mechanics (reincarnation)

### 6. Technical Implementation Notes

#### Performance Optimization
- **React.memo** for expensive components
- **useMemo** for complex calculations
- **Debounced auto-save** (every 30 seconds or on breakthrough)
- **Local storage** for game state persistence
- **Service Worker** for background cultivation calculations

#### Mobile Considerations
- **Touch-friendly** UI elements (minimum 44px)
- **Swipe gestures** for tab navigation
- **Haptic feedback** for breakthrough attempts
- **Battery optimization** for idle gameplay

#### Accessibility
- **High contrast** mode option
- **Text scaling** support
- **Screen reader** compatibility for game stats
- **Keyboard navigation** for desktop users

## Questions for Thi (Design Refinement)

1. **Realm Progression**: Do you want the exact same realm names as the original, or can we modify some for better flow?

2. **Breakthrough Difficulty**: Should early game be even easier (80-90% success) or keep the 70% baseline?

3. **Social Features**: Do you want real multiplayer chat or simulated NPC chat for single-player experience?

4. **Mansion Customization**: How deep should the DIY mansion system be? Simple decoration or full resource management?

5. **Monetization**: Are we planning any premium features or should everything be unlockable through gameplay?

6. **End Game**: What should happen after reaching "Vô Cực"? New game+ or infinite progression?

## Next Steps

1. **Confirm core mechanics** with Thi
2. **Create component architecture** diagram
3. **Set up Zustand store** structure
4. **Implement cultivation core** system
5. **Design UI mockups** for each tab
6. **Start with MVP**: Tu Luyện tab + basic breakthrough system

---

*Research conducted from official sources: vocuctiendo.cmn.vn, Google Play Store, gameplay guides, and cultivation game mechanics analysis.*

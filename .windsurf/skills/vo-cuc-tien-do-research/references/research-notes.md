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

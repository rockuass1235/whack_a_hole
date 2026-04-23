# 打地鼠 Whack-a-Mole 🐹🔨

經典打地鼠網頁遊戲，使用純 HTML/CSS/JavaScript 實作，無需任何建構工具即可遊玩。

![遊戲截圖](./screenshot.png)

---

## 🎮 遊戲說明

地鼠會隨機從洞裡探出頭來，玩家需要在地鼠縮回去之前點擊牠們獲得分數。在時間結束前盡可能獲得更高的分數！

### 遊戲目標
- 在地鼠探出頭時點擊牠們
- 連續命中可獲得連擊加成
- 在時間結束前創造最高分紀錄

---

## ✨ 功能特色

### 遊戲機制
| 功能 | 說明 |
|------|------|
| **三種難度** | 簡單（40 秒）、普通（30 秒）、困難（25 秒） |
| **連擊系統** | 連續命中有分數加成，最高 +20 分/隻 |
| **最高分記錄** | 使用 localStorage 永久保存 |
| **即時統計** | 命中次數、命中率、最高連擊 |

### 視覺效果
- 🎨 **手繪 SVG 地鼠** — 可愛的卡通風格，有耳朵、眼睛、腮紅、鬍鬚
- 🌈 **大地色系配色** — 草地綠、泥土棕、天空藍，舒適視覺體驗
- ✨ **流暢動畫** — 地鼠從洞口平滑冒出、擊中時的震動回饋、Combo 特效
- 📱 **響應式設計** — 支援桌面、平板、手機，自動調整尺寸

### 無障礙設計
- 支援 `prefers-reduced-motion`（減少動畫）
- 鍵盤導航支援（focus-visible 狀態）
- 清晰的視覺回饋（計分、計時、警告）

---

## 🚀 快速開始

### 方法一：直接開啟（推薦）
```bash
# 直接用瀏覽器開啟 index.html
open projects/whack_a_mole/index.html  # macOS
start projects/whack_a_mole/index.html  # Windows
xdg-open projects/whack_a_mole/index.html  # Linux
```

### 方法二：本機伺服器
```bash
# 使用 Python 快速啟動本機伺服器
cd projects/whack_a_mole
python3 -m http.server 8000

# 開啟瀏覽器訪問
# http://localhost:8000
```

### 方法三：雙擊檔案
直接在檔案總管中找到 `index.html`，雙擊即可在瀏覽器中開啟。

---

## 🛠️ 技術架構

### 技術棧
| 項目 | 技術 |
|------|------|
| **結構** | HTML5 (單一檔案) |
| **樣式** | CSS3 (CSS Variables、Grid、Animation) |
| **互動** | Vanilla JavaScript (ES6+) |
| **圖形** | SVG (手繪地鼠角色) |
| **儲存** | localStorage (最高分記錄) |

### 檔案結構
```
whack_a_mole/
├── index.html          # 完整遊戲（HTML + CSS + JS）
└── README.md           # 本文件
```

### 核心程式碼結構

#### CSS 設計系統
```css
:root {
    /* 顏色 */
    --grass: #4CAF50;
    --dirt: #8D6E63;
    --sky-top: #87CEEB;
    --accent: #FF6F00;
    
    /* 動畫 */
    --ease-bounce: cubic-bezier(0.34, 1.56, 0.64, 1);
    --duration-fast: 150ms;
}
```

#### 遊戲狀態管理
```javascript
let state = {
    score: 0,           // 當前分數
    combo: 0,           // 當前連擊
    maxCombo: 0,        // 最高連擊
    hits: 0,            // 命中次數
    timeLeft: 30,       // 剩餘時間
    difficulty: 'normal', // 難度
    isPlaying: false,   // 遊戲進行中
    activeMoles: new Set(), // 活躍地鼠
    cooldownSlots: new Set() // 冷卻中的洞
};
```

#### 地鼠動畫狀態
```css
/* 隱藏在洞裡 */
.mole { transform: translateY(100%) scale(0); opacity: 0; }

/* 探出頭來（可攻擊） */
.mole.active { transform: translateY(-65%) scale(1); opacity: 1; }

/* 被擊中 */
.mole.whacked { transform: rotate(12deg) scale(0.85); }

/* 縮回洞裡 */
.mole.hiding { transform: translateY(100%) scale(0); opacity: 0; }
```

---

## 🎯 遊戲規則

### 難度設定
| 難度 | 遊戲時間 | 地鼠速度 | 同時出現 |
|------|---------|---------|---------|
| 簡單 | 40 秒 | 慢 | 最多 1 隻 |
| 普通 | 30 秒 | 中 | 最多 2 隻 |
| 困難 | 25 秒 | 快 | 最多 3 隻 |

### 計分系統
- **基礎分**：10 分/隻
- **連擊加成**：每連擊 +1，額外 +2 分（最高 +20 分）
- **公式**：`10 + Math.min(combo - 1, 10) × 2`

### 連擊規則
- 連續命中地鼠：連擊 +1
- 地鼠自行縮回：連擊重置為 0
- 點擊空洞：連擊重置為 0
- 連擊 ≥3 時顯示 Combo 指示器

---

## 📊 遊戲統計

遊戲結束後會顯示以下統計資料：

| 統計項目 | 說明 |
|---------|------|
| 最終分數 | 本局總得分 |
| 命中次數 | 成功擊中的地鼠數量 |
| 最高連擊 | 本局最高連續命中次數 |
| 命中率 | 命中次數 ÷ 總點擊數 × 100% |

---

## 🎨 自訂與擴充

### 修改難度
在 `index.html` 中找到 `DIFFICULTY` 常數：
```javascript
const DIFFICULTY = {
    easy:   { showTime: 1500, interval: 1200, maxActive: 1, gameDuration: 40 },
    normal: { showTime: 1000, interval: 900,  maxActive: 2, gameDuration: 30 },
    hard:   { showTime: 650,  interval: 600,  maxActive: 3, gameDuration: 25 }
};
```

### 修改顏色
在 `:root` 中修改 CSS 變數：
```css
:root {
    --grass: #4CAF50;      /* 草地顏色 */
    --dirt: #8D6E63;       /* 泥土顏色 */
    --accent: #FF6F00;     /* 強調色 */
}
```

### 修改地鼠數量
修改 `.grid` 的 JavaScript 迴圈（預設 9 個）：
```javascript
for (let i = 0; i < 9; i++) {  // 改為 16 可變成 4x4
    // ...
}
```

---

## 🐛 已知問題與限制

| 問題 | 狀態 | 備註 |
|------|------|------|
| Safari 私密模式 localStorage 不可用 | 已處理 | 使用 try-catch 保護 |
| 舊版瀏覽器 aspect-ratio 支援 | 已處理 | 加入 min-width/min-height fallback |
| 減少動畫模式 | 已支援 | `prefers-reduced-motion` |

---

## 📝 開發筆記

### 核心技術挑戰與解決方案

#### 1. 防止重複擊中同一地鼠
**問題：** 在動畫播放期間，同一地鼠可被重複點擊刷分
**解決：** 點擊時立即從 `activeMoles` 移除，而非等待動畫結束

#### 2. 防止 slot 重用 race condition
**問題：** 地鼠被擊中後，spawner 立即在同一位置生成新地鼠，導致動畫衝突
**解決：** 加入 `cooldownSlots` 機制，動畫結束後才釋放 slot

#### 3. 資源清理
**問題：** 遊戲結束時，未清理的 setTimeout 會繼續執行
**解決：** 使用 `Map` 管理所有 timeout ID，`endGame()` 時統一清理

#### 4. localStorage 相容性
**問題：** Safari 私密模式、iframe 環境可能無法存取
**解決：** 所有 localStorage 操作都用 try-catch 包裹

### 效能優化
- 使用 CSS transform + opacity 動畫（GPU 加速）
- 避免強制重排（reflow），使用 class 切換狀態
- 冷卻機制防止過度頻繁的 DOM 操作

---

## 📄 授權

本專案為學習與娛樂目的，可自由修改與散布。

---

## 🙏 致謝

- 靈感來源：經典街機打地鼠遊戲
- 字體：[Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans)（Google Fonts）
- 地鼠角色：手繪 SVG 設計

---

**享受打地鼠的樂趣！** 🎮🐹🔨

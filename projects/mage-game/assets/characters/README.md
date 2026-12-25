# 角色素材與遊戲接入說明

## 已完成素材
- 初心者
- 一轉法師
- 二轉冰雷法師、火毒法師、祭司
- 三轉冰雷魔導士、火毒魔導士、祭司長老

## 檔案
- `mage-classes-atlas.png`：4 欄 × 2 列的像素角色圖集，288 × 192 px，每格 72 × 96 px。
- `sprite-manifest.json`：角色 ID、中文名稱、裁切位置與尺寸。
- 對話交付的素材 ZIP 另包含 8 張較高解析度的獨立透明 PNG。

## 接入方式
遊戲端需載入 `mage-classes-atlas.png`，再依 manifest 的 frame 座標建立角色貼圖。角色 ID 建議分別對應 `beginner`、`mage`、`ice-lightning-mage`、`fire-poison-mage`、`priest`、`ice-lightning-archmage`、`fire-poison-archmage`、`bishop`。

## 尚未完成
目前 Repository 只有設計文件，遊戲本體在 Muse Space，未提供遊戲原始碼或可呼叫的編輯介面。因此本次完成的是角色素材與載入規格，尚未把角色替換到 Muse Space 的執行遊戲，也沒有行走／攻擊動畫影格。取得可編輯的遊戲本體後，才能接上轉職資料、角色渲染元件與動畫狀態。

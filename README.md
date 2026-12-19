# 無限城

無限等級 RPG，手機／電腦瀏覽器直接玩，單一 `index.html`。

## 玩法
- 主畫面三大分類：擂台／野外／隱藏任務，另有裝備同角色頁
- 經驗曲線 100 × 等級^1.35，無限級；怪物跟玩家 ±5 級，精英怪、每10級 Boss
- 普通怪都打得死你：死亡扣金幣同經驗，Boss 扣得更重
- 閃避有 0.8 秒無敵幀（冷卻 1.5 秒），成功閃避開反擊窗口；藥水冷卻 8 秒、每場最多 3 瓶
- 裝備掉落率跟品質表，有保底（11次必稀有、51次必傳說），可強化至 +20，換裝繼承 50% 強化
- 技能書、隱藏任務、70 級後巔峰點數
- 百層擂台每日 20:00–21:00（香港時間）開放，前100名有獎勵同排行榜；網頁單機版，對手係模擬 NPC，唔係真人即時配對
- 進度存 localStorage

## 真人擂台／排行榜（Firebase，可選）
未設定時係模擬模式（NPC 對手），遊戲會標明模式。啟用真人模式：
1. 去 https://console.firebase.google.com 開新專案
2. 加 Web app（</>），抄低 `firebaseConfig`
3. 左邊 Build → Firestore Database → 建立資料庫
4. 將 `index.html` 入面 `const FIREBASE_CONFIG=null;` 換成你嘅 config 物件
5. Firestore → Rules 貼上（只開遊戲集合，正式上線前再收緊）：
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /infiniteCityPlayers/{player} {
      allow read, write: if true;
    }
  }
}
```
之後擂台對手會來自真人玩家快照（非同步，唔係即時連線對戰），排行榜顯示真人前 100 名。注意：上面 Rules 係公開讀寫，任何人都可以改分數，只適合朋友之間玩；要防作弊需要 Firebase Auth + 伺服器驗證。

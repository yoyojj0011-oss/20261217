---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

## 作品資訊

- 課程：程式設計與實習（一）｜2026/12/17｜期末挑戰
- [作品網站](https://yoyojj0011-oss.github.io/20261217/)
- [GitHub 原始碼](https://github.com/yoyojj0011-oss/20261217)
- HackMD：尚未取得發布網址。

以下前四筆保留提示教練原始紀錄的提示、時間與結果。原紀錄的問題描述空白、程式版本與截圖缺漏，不以事後重建內容冒充當時紀錄。後續實作步驟依本次遊戲現存原始碼拆解，並非前四次 AI 問答的歷史版本。

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:25:49

:::success
```tex!


【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
（提示教練未記錄此次程式變更；無法還原當時版本）
:::
::::

**截圖_1：** 原始紀錄未附截圖，待補實際操作畫面。

---

## 詢問AI_2

> 求助（三句話問題描述）｜結果：成功｜2026/12/17 14:26:22

:::success
```tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】

【回覆方式】
請先用白話說明可能的原因，再修正；提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明問題出在哪裡、你改了什麼。
```
:::

## 詢問後_程式碼_2
::::spoiler 按下顯示_程式碼_2
:::info
（提示教練未記錄此次程式變更；無法還原當時版本）
:::
::::

**截圖_2：** 原始紀錄未附截圖，待補實際操作畫面。

---

## 詢問AI_3

> 求助（三句話問題描述）｜結果：成功｜2026/12/17 14:39:56

:::success
```tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】

【回覆方式】
請先用白話說明可能的原因，再修正；提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明問題出在哪裡、你改了什麼。
```
:::

## 詢問後_程式碼_3
::::spoiler 按下顯示_程式碼_3
:::info
（提示教練未記錄此次程式變更；無法還原當時版本）
:::
::::

**截圖_3：** 原始紀錄未附截圖，待補實際操作畫面。

---

## 詢問AI_4

> 求助（三句話問題描述）｜結果：成功｜2026/12/17 14:43:22

:::success
```tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】

【回覆方式】
請先用白話說明可能的原因，再修正；提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明問題出在哪裡、你改了什麼。
```
:::

## 詢問後_程式碼_4
::::spoiler 按下顯示_程式碼_4
:::info
（提示教練未記錄此次程式變更；無法還原當時版本）
:::
::::

**截圖_4：** 原始紀錄未附截圖，待補實際操作畫面。

---


## 逐步實作紀錄：本次小鎮電玩店

### Step 0｜開啟專案與設定目標

本次目標是將 Three.js 小鎮與 p5.js 闖關遊戲整合，完成角色移動、碰撞、開門、闖關返回及手機操作，並發布 GitHub Pages。保留老師提供的 game/ 與 lib/ 資料夾，以 index.html 為網站入口。

<details>
<summary>起始首頁（首次發布版本）</summary>

```html
<!DOCTYPE html>
<html lang="zh-Hant">
<head><meta charset="UTF-8"><title>小鎮電玩店</title></head>
<body>
<p>從這裡開始：用提示教練寫提示，請 AI 做出你的 3D 小鎮。</p>
</body>
</html>

```

</details>


### Step 1｜建立 3D 小鎮

使用 Three.js 建立場景、透視相機和渲染器。以內建幾何形狀組成電玩店、書店、兩棟民宅與街道、樹木。

```js
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 天空藍
    scene.fog = new THREE.Fog(0x87ceeb, 35, 75);  // 遠方加上微微霧氣，更有空間感

    // 透視相機
    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      200
    );

    // WebGL 渲染器
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
```

```js
    createArcadeShop(-9.5, -9.5);                    // 左上：電玩店
    createBookStore(9.5, -9.5);                      // 右上：書店
    createNormalHouse(-9.5, 9.5, 0xf2cc8f, 0xbc4749); // 左下：米黃色民宅
    createNormalHouse(9.5, 9.5, 0x8ecae6, 0x1d3557);  // 右下：水藍色民宅
```


學習重點：場景容納物件、相機決定視角、渲染器負責將畫面呈現在瀏覽器。

### Step 2｜角色控制、碰撞偵測與相機

以 Group 組合角色。透過鍵盤及動畫迴圈更新角色，使用矩形碰撞範圍限制角色移動，並讓相機平滑跟隨。

```js
    function addCollider(cx, cz, width, depth) {
      colliders.push({
        minX: cx - width / 2,
        maxX: cx + width / 2,
        minZ: cz - depth / 2,
        maxZ: cz + depth / 2
      });
    }

    // 通用碰撞檢查函式（可供主角、動物與鎮民共用）
    function canMoveTo(nx, nz, radius = 0.45) {
      // 不能走出 40x40 的小鎮範圍（留一點邊距）
      if (nx < -19 || nx > 19 || nz < -19 || nz > 19) return false;

      for (const c of colliders) {
        if (
          nx + radius > c.minX &&
          nx - radius < c.maxX &&
          nz + radius > c.minZ &&
          nz - radius < c.maxZ
        ) {
          return false;
        }
      }
      return true;
```

```js
      const targetCamPos = new THREE.Vector3().copy(player.position).add(camOffset);
      camera.position.lerp(targetCamPos, 0.08);

      const lookAtPos = new THREE.Vector3(
        player.position.x,
        player.position.y + 1.4,
        player.position.z
      );
      camera.lookAt(lookAtPos);

      renderer.render(scene, camera);
```


學習重點：先判斷下一個位置是否有效，再更新座標；lerp 可使相機移動較平滑。

### Step 3｜電玩店開門與遊戲載入

靠近門口時才接受開門互動，切換 entering 模式，設定門旋轉角度；透過 iframe 載入原有遊戲。

```js
    function tryInteractDoor() {
      if (mode !== 'explore' || !nearbyDoor) return;
      activeDoor = nearbyDoor;
      mode = 'entering';
      animTimer = 0;
      clickTarget = null;
      clickMarker.visible = false;
      hintBox.style.display = 'none';
      // 門繞著門邊向外轉開 90 度
      activeDoor.targetAngle = -Math.PI * 0.58;
    }

    // 載入 iframe 遊戲並自動取得鍵盤焦點
    function openGameFrame(url) {
      gameFrame.src = url;
      gameFrame.style.display = 'block';
      gameFrame.onload = () => {
        try {
          gameFrame.contentWindow.focus();
        } catch (err) {
          // 忽略跨網域例外
        }
      };
    }
```


學習重點：用狀態區分探索、進入、遊戲與退出，避免重複觸發。

### Step 4｜闖關結束與分數回傳

使用 message 事件接收 game-cleared 或 math-cleared，關閉 iframe，將角色放回門內準備離店，顯示得分。

```js
    // 監聽來自 game/index.html 或 math/index.html 的 postMessage 訊息
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || typeof data !== 'object') return;

      // 收到電玩店破關或書店數學完成訊息
      if (data.type === 'game-cleared' || data.type === 'math-cleared') {
        const score = typeof data.score === 'number' ? data.score : 0;
        const total = typeof data.total === 'number' ? data.total : 3;

        // 關閉 iframe
        gameFrame.style.display = 'none';
        gameFrame.src = 'about:blank';

        // 確保 activeDoor 有值
        if (!activeDoor) {
          activeDoor = data.type === 'math-cleared' ? interactiveDoors[1] : interactiveDoors[0];
        }

        // 把主角放回門內準備跑出來
        player.position.copy(activeDoor.exitSpawnPos);
        player.rotation.y = Math.PI; // 面向 +Z 往外跑
        activeDoor.targetAngle = -Math.PI * 0.58;
        mode = 'exiting';
        animTimer = 0;

        // 畫面淡回明亮
        fadeOverlay.classList.remove('active');

        // 顯示過關橫幅
        if (data.type === 'game-cleared') {
          showBanner(`闖關完成！得分 ${score} / 3`);
        } else {
          showBanner(`數學問答完成！得分 ${score} / ${total}`);
        }
      }
    });
```


學習重點：不同網頁可以藉由 postMessage 傳遞結構化資料，讓 3D 場景與小遊戲相互連動。

### Step 5｜延伸書店、動物及居民

現存程式另外加入書店數學問答、跟隨角色的狗、五隻自由活動的動物及三名居民。

<details>
<summary>書店數學問答完整 HTML（現存檔案）</summary>

```html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>書店數學問答</title>
  <style>
    /* 書店溫馨風格介面 */
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: linear-gradient(135deg, #1d3557, #2a9d8f);
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      color: #fff;
      padding: 20px;
    }
    .card {
      background: rgba(255, 255, 255, 0.14);
      backdrop-filter: blur(10px);
      border: 2px solid rgba(255, 255, 255, 0.35);
      border-radius: 20px;
      padding: 32px;
      width: 100%;
      max-width: 440px;
      text-align: center;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
    }
    h1 {
      margin-top: 0;
      font-size: 26px;
      color: #ffd166;
    }
    .progress {
      font-size: 15px;
      opacity: 0.9;
      margin-bottom: 18px;
    }
    .question {
      font-size: 38px;
      font-weight: bold;
      margin: 24px 0;
      letter-spacing: 2px;
    }
    .options {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }
    button {
      padding: 14px;
      font-size: 22px;
      font-weight: bold;
      border: none;
      border-radius: 12px;
      background: #f4a261;
      color: #1d3557;
      cursor: pointer;
      transition: transform 0.1s, background 0.2s;
    }
    button:hover {
      background: #ffd166;
      transform: translateY(-2px);
    }
    .feedback {
      margin-top: 18px;
      font-size: 18px;
      min-height: 28px;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>📚 書店數學問答</h1>
    <div class="progress" id="progress">第 1 / 4 題</div>
    <div class="question" id="question">準備中...</div>
    <div class="options" id="options"></div>
    <div class="feedback" id="feedback"></div>
  </div>

  <script>
    // 題庫設計：包含加、減、乘、除四題
    const questions = [
      { q: '12 + 15 = ?', ans: 27, choices: [25, 27, 29, 31] },
      { q: '45 - 18 = ?', ans: 27, choices: [23, 27, 28, 33] },
      { q: '8 × 7 = ?',   ans: 56, choices: [48, 54, 56, 64] },
      { q: '72 ÷ 9 = ?',  ans: 8,  choices: [6, 7, 8, 9] }
    ];

    let currentIndex = 0;
    let score = 0;
    let locked = false;

    const progressEl = document.getElementById('progress');
    const questionEl = document.getElementById('question');
    const optionsEl = document.getElementById('options');
    const feedbackEl = document.getElementById('feedback');

    // 顯示目前題目
    function renderQuestion() {
      const item = questions[currentIndex];
      progressEl.textContent = `第 ${currentIndex + 1} / ${questions.length} 題`;
      questionEl.textContent = item.q;
      feedbackEl.textContent = '';
      optionsEl.innerHTML = '';
      locked = false;

      item.choices.forEach((val) => {
        const btn = document.createElement('button');
        btn.textContent = val;
        btn.onclick = () => checkAnswer(val, item.ans);
        optionsEl.appendChild(btn);
      });
    }

    // 檢查答案並進入下一題
    function checkAnswer(selected, correct) {
      if (locked) return;
      locked = true;

      if (selected === correct) {
        score++;
        feedbackEl.textContent = '答對了！好棒！';
        feedbackEl.style.color = '#80ed99';
      } else {
        feedbackEl.textContent = `可惜，正確答案是 ${correct}`;
        feedbackEl.style.color = '#ff8fa3';
      }

      setTimeout(() => {
        currentIndex++;
        if (currentIndex < questions.length) {
          renderQuestion();
        } else {
          finishQuiz();
        }
      }, 900);
    }

    // 完成全部題目，通知外層 3D 小鎮
    function finishQuiz() {
      progressEl.textContent = '全部完成！';
      questionEl.textContent = `得分：${score} / ${questions.length}`;
      optionsEl.innerHTML = '';
      feedbackEl.textContent = '正在回到小鎮...';

      setTimeout(() => {
        if (window.parent !== window) {
          window.parent.postMessage(
            { type: 'math-cleared', score: score, total: questions.length },
            '*'
          );
        }
      }, 1000);
    }

    renderQuestion();
  </script>
</body>
</html>
```

</details>


靜態檢查曾發現：兩份 3D 首頁均載入 math/index.html，而原有數學問答檔名是 math/gemini-code-1797489518776.html。已新增 math/index.html，完整複製原有數學問答，保留原檔及兩份首頁的引用。GitHub 重新讀取驗證兩份數學 HTML 內容與 blob SHA（b1f048fd391d9b81a8e2745187a7985c79942359）一致。路徑缺檔已修復；公開部署與實際闖關仍待驗收。

### Step 6｜手機操作

以 pointerdown、pointerup、pointerleave、pointercancel 管理方向按鈕狀態，另設 E 按鈕。程式含視窗尺寸更新邏輯。

```js
    function bindHoldButton(id, keyName) {
      const btn = document.getElementById(id);
      const start = (e) => { e.preventDefault(); keys[keyName] = true; clickTarget = null; btn.classList.add('pressed'); };
      const end = (e) => { e.preventDefault(); keys[keyName] = false; btn.classList.remove('pressed'); };
      btn.addEventListener('pointerdown', start);
      btn.addEventListener('pointerup', end);
      btn.addEventListener('pointerleave', end);
      btn.addEventListener('pointercancel', end);
    }
    bindHoldButton('btn-up', 'up');
    bindHoldButton('btn-down', 'down');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');
```

```js
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
```


學習重點：觸控按鈕須在放開或取消時恢復狀態，避免角色持續移動。

---

## 詢問AI_5｜第一次修正 GitHub 首頁

> 結果：GitHub 原始碼提交成功，公開網站尚未驗證｜2026/12/17

實際需求：將 20261217 專案首頁換成 gemini-code-1797490232449.html。確認檔案已存在後，先透過 index.html 自動跳轉。

<details>
<summary>詢問後_程式碼_5（完整首頁）</summary>

```html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="refresh" content="0; url=./gemini-code-1797490232449.html">
  <title>小鎮電玩店與書店 - 3D 互動網頁</title>
</head>
<body>
  <p><a href="./gemini-code-1797490232449.html">進入 3D 互動網頁</a></p>
</body>
</html>

```

</details>


[提交紀錄](https://github.com/yoyojj0011-oss/20261217/commit/2473010ac79dbdddd9a4e1c8a97c13a810a3ef72)

截圖：待補當次真實畫面。

## 詢問AI_6｜第二次修正 GitHub 首頁

> 結果：GitHub 原始碼比對成功，公開網站尚未驗證｜2026/12/17

實際回饋：「還是一樣」。第一次修正後，公開網址仍維持原樣。改以完整新版 HTML 覆蓋 index.html，避免依賴跳轉。重新讀取兩個 HTML 檔案，確認內容與 blob SHA 完全一致。

<details>
<summary>詢問後_程式碼_6／最終 index.html 完整原始碼</summary>

```html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>小鎮電玩店與書店 - 3D 互動網頁</title>

  <!-- 使用 importmap 指定本機的 three.js 檔案，不使用 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 基本版面設定：全螢幕、隱藏捲軸、禁止手機選取文字 */
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #87ceeb; /* 天空藍底色 */
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }

    /* 3D 畫布佔滿全螢幕 */
    #canvas-container {
      width: 100%;
      height: 100%;
      display: block;
    }

    /* 提示文字：電腦版在畫面下方中央 */
    #hint-box {
      position: fixed;
      bottom: 32px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(20, 20, 35, 0.85);
      color: #ffffff;
      padding: 12px 24px;
      border-radius: 999px;
      font-size: 18px;
      font-weight: bold;
      letter-spacing: 1px;
      border: 2px solid #ff66cc;
      box-shadow: 0 4px 15px rgba(0, 0, 0, 0.4);
      display: none;
      z-index: 20;
      pointer-events: none;
      white-space: nowrap;
    }

    /* 過關橫幅：在畫面上方中央 */
    #banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(135deg, #6a00f4, #ff007f);
      color: #ffffff;
      padding: 14px 32px;
      border-radius: 16px;
      font-size: 22px;
      font-weight: bold;
      box-shadow: 0 8px 25px rgba(0, 0, 0, 0.45);
      border: 2px solid #ffffff;
      display: none;
      z-index: 30;
      text-align: center;
      white-space: nowrap;
    }

    /* 轉場黑幕：進出店面時淡入淡出 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.6s ease;
      z-index: 40;
    }
    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 全螢幕遊戲 / 數學問答 iframe */
    #game-frame {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      background: #000000;
      display: none;
      z-index: 50;
    }

    /* 手機觸控按鈕容器（預設隱藏，在小螢幕或觸控裝置顯示） */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 25;
    }

    /* 左下角方向鍵區域 */
    .dpad {
      position: fixed;
      bottom: 24px;
      left: 24px;
      width: 156px;
      height: 156px;
      pointer-events: auto;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 6px;
    }

    .dpad button {
      background: rgba(255, 255, 255, 0.78);
      border: 2px solid #333;
      border-radius: 12px;
      font-size: 24px;
      font-weight: bold;
      color: #222;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
      box-shadow: 0 3px 8px rgba(0, 0, 0, 0.3);
    }

    .dpad button:active, .dpad button.pressed {
      background: #ff66cc;
      color: #fff;
      transform: scale(0.95);
    }

    /* 方向鍵在 3x3 網格中的位置 */
    #btn-up    { grid-column: 2; grid-row: 1; }
    #btn-left  { grid-column: 1; grid-row: 2; }
    #btn-right { grid-column: 3; grid-row: 2; }
    #btn-down  { grid-column: 2; grid-row: 3; }

    /* 右下角圓形「E」開門按鈕 */
    #btn-action {
      position: fixed;
      bottom: 42px;
      right: 28px;
      width: 82px;
      height: 82px;
      border-radius: 50%;
      background: rgba(255, 0, 128, 0.85);
      border: 3px solid #fff;
      color: #fff;
      font-size: 28px;
      font-weight: bold;
      pointer-events: auto;
      touch-action: none;
      box-shadow: 0 4px 15px rgba(0, 0, 0, 0.4);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    #btn-action:active {
      background: #ff66cc;
      transform: scale(0.92);
    }

    /* 手機版（寬度小於 768px 或觸控裝置）調整 */
    @media (max-width: 768px), (pointer: coarse) {
      #mobile-controls {
        display: block;
      }
      /* 手機時提示文字改放畫面上方，避免被按鈕擋住 */
      #hint-box {
        bottom: auto;
        top: 18px;
        font-size: 16px;
        padding: 10px 18px;
      }
      #banner {
        top: 68px;
        font-size: 18px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 場景容器 -->
  <div id="canvas-container"></div>

  <!-- 靠近門口時的提示文字 -->
  <div id="hint-box">按 E 開門</div>

  <!-- 闖關完成或答題完成的橫幅 -->
  <div id="banner"></div>

  <!-- 進出店面時的黑色淡入淡出遮罩 -->
  <div id="fade-overlay"></div>

  <!-- 載入 p5.js 遊戲或數學問答的全螢幕 iframe -->
  <iframe id="game-frame" title="店內遊戲"></iframe>

  <!-- 手機觸控按鈕 -->
  <div id="mobile-controls">
    <div class="dpad">
      <button id="btn-up" aria-label="往前">↑</button>
      <button id="btn-left" aria-label="左轉">←</button>
      <button id="btn-right" aria-label="右轉">→</button>
      <button id="btn-down" aria-label="往後">↓</button>
    </div>
    <button id="btn-action" aria-label="開門">E</button>
  </div>

  <!-- 主要的 3D 小鎮程式（使用 ES Module） -->
  <script type="module">
    import * as THREE from 'three';

    // =========================================================
    // 1. 基本場景、相機與渲染器設定
    // =========================================================
    const container = document.getElementById('canvas-container');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 天空藍
    scene.fog = new THREE.Fog(0x87ceeb, 35, 75);  // 遠方加上微微霧氣，更有空間感

    // 透視相機
    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      200
    );

    // WebGL 渲染器
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // 燈光設定：環境光 + 太陽光（方向光）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.7);
    scene.add(ambientLight);

    const sunLight = new THREE.DirectionalLight(0xfff5e0, 1.1);
    sunLight.position.set(18, 28, 15);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 2048;
    sunLight.shadow.mapSize.height = 2048;
    sunLight.shadow.camera.near = 1;
    sunLight.shadow.camera.far = 80;
    const d = 25;
    sunLight.shadow.camera.left = -d;
    sunLight.shadow.camera.right = d;
    sunLight.shadow.camera.top = d;
    sunLight.shadow.camera.bottom = -d;
    scene.add(sunLight);

    // =========================================================
    // 2. 地板（40x40 草地與十字道路）
    // =========================================================
    const groundGroup = new THREE.Group();
    scene.add(groundGroup);

    // 40x40 草地
    const grassGeo = new THREE.PlaneGeometry(40, 40);
    const grassMat = new THREE.MeshStandardMaterial({ color: 0x56ab48, roughness: 0.9 });
    const grassMesh = new THREE.Mesh(grassGeo, grassMat);
    grassMesh.rotation.x = -Math.PI / 2;
    grassMesh.receiveShadow = true;
    groundGroup.add(grassMesh);

    // 十字道路（南北向 + 東西向）
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x55555e, roughness: 0.85 });
    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(40, 4.4), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.y = 0.02; // 稍微抬高避免 Z-fighting 閃爍
    roadEW.receiveShadow = true;
    groundGroup.add(roadEW);

    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(4.4, 40), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.y = 0.02;
    roadNS.receiveShadow = true;
    groundGroup.add(roadNS);

    // 道路中間虛線（白色）
    const stripeMat = new THREE.MeshBasicMaterial({ color: 0xf5f5f5 });
    for (let i = -18; i <= 18; i += 3) {
      if (Math.abs(i) < 3) continue; // 十字路口中央留空
      const s1 = new THREE.Mesh(new THREE.PlaneGeometry(1.5, 0.2), stripeMat);
      s1.rotation.x = -Math.PI / 2;
      s1.position.set(i, 0.03, 0);
      groundGroup.add(s1);

      const s2 = new THREE.Mesh(new THREE.PlaneGeometry(0.2, 1.5), stripeMat);
      s2.rotation.x = -Math.PI / 2;
      s2.position.set(0, 0.03, i);
      groundGroup.add(s2);
    }

    // =========================================================
    // 3. 工具函式：用 CanvasTexture 製作發光招牌與碰撞箱
    // =========================================================
    function createSignTexture(text, bgColor, textColor, borderColor) {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 160;
      const ctx = canvas.getContext('2d');

      // 背景底色
      ctx.fillStyle = bgColor;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      // 外框
      ctx.strokeStyle = borderColor;
      ctx.lineWidth = 10;
      ctx.strokeRect(8, 8, canvas.width - 16, canvas.height - 16);

      // 霓虹文字效果
      ctx.font = 'bold 64px "Microsoft JhengHei", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.shadowColor = textColor;
      ctx.shadowBlur = 18;
      ctx.fillStyle = textColor;
      ctx.fillText(text, canvas.width / 2, canvas.height / 2);

      const texture = new THREE.CanvasTexture(canvas);
      texture.needsUpdate = true;
      return texture;
    }

    // 碰撞箱陣列：記錄每棟房子與樹幹的範圍 { minX, maxX, minZ, maxZ }
    const colliders = [];

    function addCollider(cx, cz, width, depth) {
      colliders.push({
        minX: cx - width / 2,
        maxX: cx + width / 2,
        minZ: cz - depth / 2,
        maxZ: cz + depth / 2
      });
    }

    // 通用碰撞檢查函式（可供主角、動物與鎮民共用）
    function canMoveTo(nx, nz, radius = 0.45) {
      // 不能走出 40x40 的小鎮範圍（留一點邊距）
      if (nx < -19 || nx > 19 || nz < -19 || nz > 19) return false;

      for (const c of colliders) {
        if (
          nx + radius > c.minX &&
          nx - radius < c.maxX &&
          nz + radius > c.minZ &&
          nz - radius < c.maxZ
        ) {
          return false;
        }
      }
      return true;
    }

    // =========================================================
    // 4. 建立 4 棟房子（包含電玩店、書店與兩棟民宅）
    // =========================================================

    // 儲存可以互動的門（電玩店與書店）
    const interactiveDoors = [];

    // --- 房子 1：電玩店（深紫色大房子 + 霓虹粉紅招牌）---
    function createArcadeShop(x, z) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 房子本體（深紫色）
      const bodyGeo = new THREE.BoxGeometry(7, 5, 6);
      const bodyMat = new THREE.MeshStandardMaterial({ color: 0x3b1e54, roughness: 0.6 });
      const body = new THREE.Mesh(bodyGeo, bodyMat);
      body.position.y = 2.5;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 四角錐屋頂
      const roofGeo = new THREE.ConeGeometry(5.5, 2.8, 4);
      const roofMat = new THREE.MeshStandardMaterial({ color: 0x241038, roughness: 0.7 });
      const roof = new THREE.Mesh(roofGeo, roofMat);
      roof.position.y = 6.4;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      // 屋頂招牌：使用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）
      const signTex = createSignTexture('GAME 電玩店', '#140822', '#ff44aa', '#ff44aa');
      const signMat = new THREE.MeshBasicMaterial({ map: signTex });
      const signFrame = new THREE.Mesh(new THREE.BoxGeometry(5.2, 1.6, 0.25), new THREE.MeshStandardMaterial({ color: 0x111111 }));
      signFrame.position.set(0, 6.2, 3.1);
      group.add(signFrame);

      const signFront = new THREE.Mesh(new THREE.PlaneGeometry(4.9, 1.4), signMat);
      signFront.position.set(0, 6.2, 3.24);
      group.add(signFront);

      // 門框與黑色門洞（視覺上讓主角看起來走進店裡）
      const doorHole = new THREE.Mesh(
        new THREE.PlaneGeometry(1.5, 2.6),
        new THREE.MeshBasicMaterial({ color: 0x050208 })
      );
      doorHole.position.set(0, 1.3, 3.01);
      group.add(doorHole);

      // 可以繞著「左邊門邊」旋轉的門（pivot 設在門的左側）
      const doorPivot = new THREE.Group();
      doorPivot.position.set(-0.75, 0, 3.03);
      const doorMesh = new THREE.Mesh(
        new THREE.BoxGeometry(1.5, 2.6, 0.12),
        new THREE.MeshStandardMaterial({ color: 0xff44aa, roughness: 0.35 })
      );
      doorMesh.position.set(0.75, 1.3, 0); // 向右偏移半個門寬，讓轉軸剛好在門邊
      doorMesh.castShadow = true;
      doorPivot.add(doorMesh);
      group.add(doorPivot);

      scene.add(group);
      addCollider(x, z, 7.2, 6.2);

      // 記錄電玩店門口資訊
      interactiveDoors.push({
        id: 'arcade',
        name: '電玩店',
        url: 'game/index.html',
        doorPivot,
        doorWorldPos: new THREE.Vector3(x, 0, z + 3.0),
        enterTargetPos: new THREE.Vector3(x, 0, z + 2.2),
        exitSpawnPos: new THREE.Vector3(x, 0, z + 2.2),
        exitRunToPos: new THREE.Vector3(x, 0, z + 5.2),
        currentAngle: 0,
        targetAngle: 0
      });
    }

    // --- 房子 2：書店（多邊形方塊 + 圓形屋頂 + 數學問答）---
    function createBookStore(x, z) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 多邊形方塊本體（八角柱，溫暖木色/青綠）
      const bodyGeo = new THREE.CylinderGeometry(3.5, 3.5, 4.6, 8);
      const bodyMat = new THREE.MeshStandardMaterial({ color: 0x2a9d8f, roughness: 0.7 });
      const body = new THREE.Mesh(bodyGeo, bodyMat);
      body.position.y = 2.3;
      body.rotation.y = Math.PI / 8;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 圓形屋頂（半球體）
      const roofGeo = new THREE.SphereGeometry(3.7, 24, 16, 0, Math.PI * 2, 0, Math.PI / 2);
      const roofMat = new THREE.MeshStandardMaterial({ color: 0xe76f51, roughness: 0.6 });
      const roof = new THREE.Mesh(roofGeo, roofMat);
      roof.position.y = 4.6;
      roof.castShadow = true;
      group.add(roof);

      // 書店招牌：CanvasTexture
      const signTex = createSignTexture('BOOK 書店數學', '#1d3557', '#ffd166', '#ffd166');
      const signFront = new THREE.Mesh(new THREE.PlaneGeometry(4.4, 1.3), new THREE.MeshBasicMaterial({ map: signTex }));
      signFront.position.set(0, 5.4, 3.35);
      group.add(signFront);

      // 門洞（朝向 +Z 十字道路方向）
      const doorHole = new THREE.Mesh(
        new THREE.PlaneGeometry(1.5, 2.5),
        new THREE.MeshBasicMaterial({ color: 0x101820 })
      );
      doorHole.position.set(0, 1.25, 3.24);
      group.add(doorHole);

      // 可旋轉的木門
      const doorPivot = new THREE.Group();
      doorPivot.position.set(-0.75, 0, 3.26);
      const doorMesh = new THREE.Mesh(
        new THREE.BoxGeometry(1.5, 2.5, 0.12),
        new THREE.MeshStandardMaterial({ color: 0xf4a261, roughness: 0.6 })
      );
      doorMesh.position.set(0.75, 1.25, 0);
      doorMesh.castShadow = true;
      doorPivot.add(doorMesh);
      group.add(doorPivot);

      scene.add(group);
      addCollider(x, z, 6.6, 6.6);

      // 記錄書店門口資訊
      interactiveDoors.push({
        id: 'math',
        name: '書店',
        url: 'math/index.html',
        doorPivot,
        doorWorldPos: new THREE.Vector3(x, 0, z + 3.25),
        enterTargetPos: new THREE.Vector3(x, 0, z + 2.3),
        exitSpawnPos: new THREE.Vector3(x, 0, z + 2.3),
        exitRunToPos: new THREE.Vector3(x, 0, z + 5.5),
        currentAngle: 0,
        targetAngle: 0
      });
    }

    // --- 房子 3 & 4：一般彩色民宅（方塊 + 四角錐屋頂）---
    function createNormalHouse(x, z, wallColor, roofColor) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(5.5, 4, 5),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.75 })
      );
      body.position.y = 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(4.4, 2.5, 4),
        new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.7 })
      );
      roof.position.y = 5.25;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      // 小裝飾門（面向道路）
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2.1, 0.1),
        new THREE.MeshStandardMaterial({ color: 0x6d4c41 })
      );
      door.position.set(0, 1.05, -2.52);
      group.add(door);

      scene.add(group);
      addCollider(x, z, 5.7, 5.2);
    }

    // 擺放 4 棟房子（四個象限各一棟，面向中央道路）
    createArcadeShop(-9.5, -9.5);                    // 左上：電玩店
    createBookStore(9.5, -9.5);                      // 右上：書店
    createNormalHouse(-9.5, 9.5, 0xf2cc8f, 0xbc4749); // 左下：米黃色民宅
    createNormalHouse(9.5, 9.5, 0x8ecae6, 0x1d3557);  // 右下：水藍色民宅

    // =========================================================
    // 5. 建立 8 棵樹
    // =========================================================
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      // 樹幹
      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.32, 0.42, 2.2, 8),
        new THREE.MeshStandardMaterial({ color: 0x6b4423, roughness: 0.9 })
      );
      trunk.position.y = 1.1;
      trunk.castShadow = true;
      tree.add(trunk);

      // 樹冠（兩層圓錐）
      const leavesMat = new THREE.MeshStandardMaterial({ color: 0x2d6a4f, roughness: 0.8 });
      const leaves1 = new THREE.Mesh(new THREE.ConeGeometry(1.7, 2.6, 8), leavesMat);
      leaves1.position.y = 3.0;
      leaves1.castShadow = true;
      tree.add(leaves1);

      const leaves2 = new THREE.Mesh(new THREE.ConeGeometry(1.2, 2.0, 8), leavesMat);
      leaves2.position.y = 4.4;
      leaves2.castShadow = true;
      tree.add(leaves2);

      scene.add(tree);
      addCollider(x, z, 1.0, 1.0); // 樹幹碰撞範圍
    }

    const treePositions = [
      [-16, -6], [-16, 6], [16, -6], [16, 6],
      [-5, -16], [5, -16], [-5, 16], [5, 16]
    ];
    treePositions.forEach(([tx, tz]) => createTree(tx, tz));

    // =========================================================
    // 6. 建立主角（方塊身體、球形頭、圓柱手腳、紅色帽子）
    // =========================================================
    const player = new THREE.Group();
    player.position.set(0, 0, 7); // 出生在南邊道路上，正面朝向電玩店與書店

    // 身體（方塊，藍色衣服）
    const pBody = new THREE.Mesh(
      new THREE.BoxGeometry(0.85, 1.05, 0.5),
      new THREE.MeshStandardMaterial({ color: 0x2b6cb0 })
    );
    pBody.position.y = 1.25;
    pBody.castShadow = true;
    player.add(pBody);

    // 頭（球形）
    const pHead = new THREE.Mesh(
      new THREE.SphereGeometry(0.38, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xffd1b3 })
    );
    pHead.position.y = 2.12;
    pHead.castShadow = true;
    player.add(pHead);

    // 紅色帽子（圓帽 + 帽簷）
    const hatMat = new THREE.MeshStandardMaterial({ color: 0xe63946 });
    const hatTop = new THREE.Mesh(new THREE.CylinderGeometry(0.36, 0.39, 0.25, 16), hatMat);
    hatTop.position.y = 2.42;
    player.add(hatTop);

    const hatBrim = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.06, 0.38), hatMat);
    hatBrim.position.set(0, 2.31, -0.25); // 往前伸出的帽簷（主角面朝 -Z）
    player.add(hatBrim);

    // 眼睛（幫助判斷主角面朝哪裡）
    const eyeMat = new THREE.MeshBasicMaterial({ color: 0x111111 });
    const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.05, 8, 8), eyeMat);
    eyeL.position.set(-0.13, 2.16, -0.34);
    const eyeR = new THREE.Mesh(new THREE.SphereGeometry(0.05, 8, 8), eyeMat);
    eyeR.position.set(0.13, 2.16, -0.34);
    player.add(eyeL, eyeR);

    // 手臂（圓柱，建立樞紐點方便擺動與舉起雙手）
    const armMat = new THREE.MeshStandardMaterial({ color: 0xffd1b3 });
    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.55, 1.65, 0);
    const leftArm = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.11, 0.72, 10), armMat);
    leftArm.position.y = -0.32;
    leftArm.castShadow = true;
    leftArmPivot.add(leftArm);
    player.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.55, 1.65, 0);
    const rightArm = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.11, 0.72, 10), armMat);
    rightArm.position.y = -0.32;
    rightArm.castShadow = true;
    rightArmPivot.add(rightArm);
    player.add(rightArmPivot);

    // 雙腿（圓柱）
    const legMat = new THREE.MeshStandardMaterial({ color: 0x1e293b });
    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.22, 0.75, 0);
    const leftLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.12, 0.75, 10), legMat);
    leftLeg.position.y = -0.37;
    leftLeg.castShadow = true;
    leftLegPivot.add(leftLeg);
    player.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.22, 0.75, 0);
    const rightLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.12, 0.75, 10), legMat);
    rightLeg.position.y = -0.37;
    rightLeg.castShadow = true;
    rightLegPivot.add(rightLeg);
    player.add(rightLegPivot);

    scene.add(player);

    // =========================================================
    // 7. 建立陪伴主角的小狗 + 小鎮裡的貓、狗、兔子動物群
    // =========================================================
    function createAnimalModel(type, bodyColor, accentColor) {
      const group = new THREE.Group();
      const mainMat = new THREE.MeshStandardMaterial({ color: bodyColor, roughness: 0.8 });
      const subMat = new THREE.MeshStandardMaterial({ color: accentColor, roughness: 0.8 });

      if (type === 'dog') {
        // 狗身體、頭、垂耳、尾巴與四隻腳（動物正面朝 -Z）
        const body = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.35, 0.72), mainMat);
        body.position.y = 0.38;
        body.castShadow = true;
        group.add(body);

        const head = new THREE.Mesh(new THREE.BoxGeometry(0.36, 0.34, 0.36), mainMat);
        head.position.set(0, 0.58, -0.4);
        head.castShadow = true;
        group.add(head);

        const earL = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.2, 0.1), subMat);
        earL.position.set(-0.16, 0.62, -0.42);
        const earR = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.2, 0.1), subMat);
        earR.position.set(0.16, 0.62, -0.42);
        group.add(earL, earR);

        const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.05, 0.32, 6), subMat);
        tail.position.set(0, 0.58, 0.38);
        tail.rotation.x = 0.5;
        group.add(tail);

        const legs = [];
        [[-0.14, -0.22], [0.14, -0.22], [-0.14, 0.22], [0.14, 0.22]].forEach(([lx, lz]) => {
          const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.05, 0.25, 6), mainMat);
          leg.position.set(lx, 0.12, lz);
          group.add(leg);
          legs.push(leg);
        });

        return { group, tail, legs, hop: false };
      }

      if (type === 'cat') {
        // 貓身體、圓頭、尖耳朵、細長尾巴與四隻腳
        const body = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.28, 0.56), mainMat);
        body.position.y = 0.3;
        body.castShadow = true;
        group.add(body);

        const head = new THREE.Mesh(new THREE.SphereGeometry(0.22, 12, 12), mainMat);
        head.position.set(0, 0.48, -0.3);
        head.castShadow = true;
        group.add(head);

        const earGeo = new THREE.ConeGeometry(0.08, 0.16, 4);
        const earL = new THREE.Mesh(earGeo, subMat);
        earL.position.set(-0.12, 0.7, -0.28);
        const earR = new THREE.Mesh(earGeo, subMat);
        earR.position.set(0.12, 0.7, -0.28);
        group.add(earL, earR);

        const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.025, 0.035, 0.42, 6), subMat);
        tail.position.set(0, 0.52, 0.32);
        tail.rotation.x = -0.45;
        group.add(tail);

        const legs = [];
        [[-0.11, -0.18], [0.11, -0.18], [-0.11, 0.18], [0.11, 0.18]].forEach(([lx, lz]) => {
          const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.045, 0.04, 0.2, 6), mainMat);
          leg.position.set(lx, 0.1, lz);
          group.add(leg);
          legs.push(leg);
        });

        return { group, tail, legs, hop: false };
      }

      // 兔子：球形身體、長耳朵、圓球尾巴，走路時會一跳一跳
      const body = new THREE.Mesh(new THREE.SphereGeometry(0.26, 12, 12), mainMat);
      body.scale.set(0.9, 0.85, 1.2);
      body.position.y = 0.26;
      body.castShadow = true;
      group.add(body);

      const head = new THREE.Mesh(new THREE.SphereGeometry(0.19, 12, 12), mainMat);
      head.position.set(0, 0.44, -0.26);
      head.castShadow = true;
      group.add(head);

      const earGeo = new THREE.BoxGeometry(0.06, 0.32, 0.06);
      const earL = new THREE.Mesh(earGeo, subMat);
      earL.position.set(-0.08, 0.68, -0.24);
      earL.rotation.x = 0.15;
      const earR = new THREE.Mesh(earGeo, subMat);
      earR.position.set(0.08, 0.68, -0.24);
      earR.rotation.x = 0.15;
      group.add(earL, earR);

      const tail = new THREE.Mesh(new THREE.SphereGeometry(0.08, 8, 8), subMat);
      tail.position.set(0, 0.28, 0.3);
      group.add(tail);

      const legs = [];
      [[-0.1, -0.14], [0.1, -0.14], [-0.11, 0.16], [0.11, 0.16]].forEach(([lx, lz]) => {
        const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.045, 0.05, 0.16, 6), mainMat);
        leg.position.set(lx, 0.08, lz);
        group.add(leg);
        legs.push(leg);
      });

      return { group, tail, legs, hop: true };
    }

    // 1. 陪伴主角的小狗
    const companionDog = createAnimalModel('dog', 0xd4a373, 0x8d5524);
    companionDog.group.position.set(1.2, 0, 7.6);
    scene.add(companionDog.group);

    // 2. 小鎮裡自由散步的貓、狗、兔子
    const roamingAnimals = [];

    function spawnRoamingAnimal(type, bodyColor, accentColor, startX, startZ, speed) {
      const model = createAnimalModel(type, bodyColor, accentColor);
      model.group.position.set(startX, 0, startZ);
      scene.add(model.group);

      roamingAnimals.push({
        model,
        speed,
        heading: Math.random() * Math.PI * 2,
        targetHeading: Math.random() * Math.PI * 2,
        decisionTimer: 1.0 + Math.random() * 2.5,
        isMoving: true,
        phase: Math.random() * Math.PI * 2
      });
    }

    spawnRoamingAnimal('cat', 0xff9f1c, 0xe76f51, -4, -3, 1.8);   // 橘貓
    spawnRoamingAnimal('cat', 0xadb5bd, 0x495057, 4, 4, 1.6);     // 灰貓
    spawnRoamingAnimal('dog', 0xf8f9fa, 0x6c757d, -5, 4, 2.1);    // 白狗
    spawnRoamingAnimal('rabbit', 0xffffff, 0xffb3c1, 3, -5, 2.3); // 小白兔
    spawnRoamingAnimal('rabbit', 0xc9ada7, 0x9a8c98, -2, -12, 2.0);// 奶茶兔

    // =========================================================
    // 8. 建立從一個點走到另一個點的鎮民（NPC）
    // =========================================================
    const npcs = [];

    function createTownsperson(shirtColor, pantsColor, hatColor, pointA, pointB, speed = 2.0) {
      const group = new THREE.Group();
      group.position.set(pointA.x, 0, pointA.z);

      // 身體
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(0.75, 0.95, 0.45),
        new THREE.MeshStandardMaterial({ color: shirtColor })
      );
      body.position.y = 1.15;
      body.castShadow = true;
      group.add(body);

      // 頭
      const head = new THREE.Mesh(
        new THREE.SphereGeometry(0.34, 14, 14),
        new THREE.MeshStandardMaterial({ color: 0xffd1b3 })
      );
      head.position.y = 1.95;
      head.castShadow = true;
      group.add(head);

      // 帽子
      const hat = new THREE.Mesh(
        new THREE.CylinderGeometry(0.32, 0.35, 0.2, 12),
        new THREE.MeshStandardMaterial({ color: hatColor })
      );
      hat.position.y = 2.22;
      group.add(hat);

      // 左右手臂樞紐（正面朝 -Z）
      const armMat = new THREE.MeshStandardMaterial({ color: 0xffd1b3 });
      const leftArmPivot = new THREE.Group();
      leftArmPivot.position.set(-0.48, 1.52, 0);
      const leftArm = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.1, 0.65, 8), armMat);
      leftArm.position.y = -0.28;
      leftArmPivot.add(leftArm);
      group.add(leftArmPivot);

      const rightArmPivot = new THREE.Group();
      rightArmPivot.position.set(0.48, 1.52, 0);
      const rightArm = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.1, 0.65, 8), armMat);
      rightArm.position.y = -0.28;
      rightArmPivot.add(rightArm);
      group.add(rightArmPivot);

      // 左右腿樞紐
      const legMat = new THREE.MeshStandardMaterial({ color: pantsColor });
      const leftLegPivot = new THREE.Group();
      leftLegPivot.position.set(-0.2, 0.68, 0);
      const leftLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.11, 0.68, 8), legMat);
      leftLeg.position.y = -0.34;
      leftLegPivot.add(leftLeg);
      group.add(leftLegPivot);

      const rightLegPivot = new THREE.Group();
      rightLegPivot.position.set(0.2, 0.68, 0);
      const rightLeg = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.11, 0.68, 8), legMat);
      rightLeg.position.y = -0.34;
      rightLegPivot.add(rightLeg);
      group.add(rightLegPivot);

      scene.add(group);

      npcs.push({
        group,
        leftArmPivot,
        rightArmPivot,
        leftLegPivot,
        rightLegPivot,
        pointA: new THREE.Vector3(pointA.x, 0, pointA.z),
        pointB: new THREE.Vector3(pointB.x, 0, pointB.z),
        goingToB: true,
        speed,
        waitTimer: 0,
        walkPhase: Math.random() * Math.PI * 2
      });
    }

    // 安排幾位鎮民在兩個點之間來回走動
    createTownsperson(0xef476f, 0x26547c, 0xffd166, { x: -14, z: 0 }, { x: 14, z: 0 }, 2.1);
    createTownsperson(0x06d6a0, 0x118ab2, 0x073b4c, { x: 0, z: -14 }, { x: 0, z: 14 }, 1.9);
    createTownsperson(0x8338ec, 0x3a86ff, 0xffbe0b, { x: -14, z: -3.5 }, { x: 14, z: -3.5 }, 1.7);

    // =========================================================
    // 9. 操作狀態（鍵盤、手機觸控、滑鼠點擊移動）
    // =========================================================
    const keys = { up: false, down: false, left: false, right: false };
    let clickTarget = null; // 滑鼠點擊地面後要走去的目的地

    // 鍵盤事件
    window.addEventListener('keydown', (e) => {
      const code = e.code;
      if (code === 'ArrowUp' || code === 'KeyW') { keys.up = true; clickTarget = null; }
      if (code === 'ArrowDown' || code === 'KeyS') { keys.down = true; clickTarget = null; }
      if (code === 'ArrowLeft' || code === 'KeyA') { keys.left = true; clickTarget = null; }
      if (code === 'ArrowRight' || code === 'KeyD') { keys.right = true; clickTarget = null; }
      if (code === 'KeyE') {
        tryInteractDoor();
      }
    });

    window.addEventListener('keyup', (e) => {
      const code = e.code;
      if (code === 'ArrowUp' || code === 'KeyW') keys.up = false;
      if (code === 'ArrowDown' || code === 'KeyS') keys.down = false;
      if (code === 'ArrowLeft' || code === 'KeyA') keys.left = false;
      if (code === 'ArrowRight' || code === 'KeyD') keys.right = false;
    });

    // 手機觸控按鈕綁定
    function bindHoldButton(id, keyName) {
      const btn = document.getElementById(id);
      const start = (e) => { e.preventDefault(); keys[keyName] = true; clickTarget = null; btn.classList.add('pressed'); };
      const end = (e) => { e.preventDefault(); keys[keyName] = false; btn.classList.remove('pressed'); };
      btn.addEventListener('pointerdown', start);
      btn.addEventListener('pointerup', end);
      btn.addEventListener('pointerleave', end);
      btn.addEventListener('pointercancel', end);
    }
    bindHoldButton('btn-up', 'up');
    bindHoldButton('btn-down', 'down');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');

    document.getElementById('btn-action').addEventListener('pointerdown', (e) => {
      e.preventDefault();
      tryInteractDoor();
    });

    // 滑鼠點擊草地或道路：使用 Raycaster 讓主角走到點擊位置
    const raycaster = new THREE.Raycaster();
    const mouse = new THREE.Vector2();
    const clickMarker = new THREE.Mesh(
      new THREE.RingGeometry(0.25, 0.4, 24),
      new THREE.MeshBasicMaterial({ color: 0xffff00, side: THREE.DoubleSide })
    );
    clickMarker.rotation.x = -Math.PI / 2;
    clickMarker.position.y = 0.05;
    clickMarker.visible = false;
    scene.add(clickMarker);

    renderer.domElement.addEventListener('pointerdown', (e) => {
      // 只在可以自由走動時處理點擊移動
      if (mode !== 'explore') return;
      // 如果點到的是 UI 按鈕就不處理
      if (e.target !== renderer.domElement) return;

      mouse.x = (e.clientX / window.innerWidth) * 2 - 1;
      mouse.y = -(e.clientY / window.innerHeight) * 2 + 1;

      raycaster.setFromCamera(mouse, camera);
      const hits = raycaster.intersectObject(grassMesh);
      if (hits.length > 0) {
        const pt = hits[0].point;
        clickTarget = new THREE.Vector3(pt.x, 0, pt.z);
        clickMarker.position.set(pt.x, 0.05, pt.z);
        clickMarker.visible = true;
      }
    });

    // =========================================================
    // 10. 遊戲狀態機：explore / entering / inside / exiting
    // =========================================================
    let mode = 'explore';
    let activeDoor = null;
    let nearbyDoor = null;
    let animTimer = 0;
    let walkPhase = 0;

    const hintBox = document.getElementById('hint-box');
    const banner = document.getElementById('banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameFrame = document.getElementById('game-frame');

    // 顯示上方過關橫幅
    function showBanner(text) {
      banner.textContent = text;
      banner.style.display = 'block';
      setTimeout(() => {
        banner.style.display = 'none';
      }, 4500);
    }

    // 按下 E 開門
    function tryInteractDoor() {
      if (mode !== 'explore' || !nearbyDoor) return;
      activeDoor = nearbyDoor;
      mode = 'entering';
      animTimer = 0;
      clickTarget = null;
      clickMarker.visible = false;
      hintBox.style.display = 'none';
      // 門繞著門邊向外轉開 90 度
      activeDoor.targetAngle = -Math.PI * 0.58;
    }

    // 載入 iframe 遊戲並自動取得鍵盤焦點
    function openGameFrame(url) {
      gameFrame.src = url;
      gameFrame.style.display = 'block';
      gameFrame.onload = () => {
        try {
          gameFrame.contentWindow.focus();
        } catch (err) {
          // 忽略跨網域例外
        }
      };
    }

    // 監聽來自 game/index.html 或 math/index.html 的 postMessage 訊息
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || typeof data !== 'object') return;

      // 收到電玩店破關或書店數學完成訊息
      if (data.type === 'game-cleared' || data.type === 'math-cleared') {
        const score = typeof data.score === 'number' ? data.score : 0;
        const total = typeof data.total === 'number' ? data.total : 3;

        // 關閉 iframe
        gameFrame.style.display = 'none';
        gameFrame.src = 'about:blank';

        // 確保 activeDoor 有值
        if (!activeDoor) {
          activeDoor = data.type === 'math-cleared' ? interactiveDoors[1] : interactiveDoors[0];
        }

        // 把主角放回門內準備跑出來
        player.position.copy(activeDoor.exitSpawnPos);
        player.rotation.y = Math.PI; // 面向 +Z 往外跑
        activeDoor.targetAngle = -Math.PI * 0.58;
        mode = 'exiting';
        animTimer = 0;

        // 畫面淡回明亮
        fadeOverlay.classList.remove('active');

        // 顯示過關橫幅
        if (data.type === 'game-cleared') {
          showBanner(`闖關完成！得分 ${score} / 3`);
        } else {
          showBanner(`數學問答完成！得分 ${score} / ${total}`);
        }
      }
    });

    // =========================================================
    // 11. 主迴圈（animate）
    // =========================================================
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = performance.now();

      let isMoving = false;

      // --- 狀態 1：自由探索 ---
      if (mode === 'explore') {
        const moveSpeed = 6.2;
        const turnSpeed = 2.6;

        // 鍵盤左右轉彎
        if (keys.left) player.rotation.y += turnSpeed * dt;
        if (keys.right) player.rotation.y -= turnSpeed * dt;

        // 前進 / 後退向量（主角正面是 -Z）
        const forward = new THREE.Vector3(
          -Math.sin(player.rotation.y),
          0,
          -Math.cos(player.rotation.y)
        );

        let dx = 0;
        let dz = 0;

        if (keys.up) {
          dx += forward.x * moveSpeed * dt;
          dz += forward.z * moveSpeed * dt;
          isMoving = true;
        }
        if (keys.down) {
          dx -= forward.x * moveSpeed * dt;
          dz -= forward.z * moveSpeed * dt;
          isMoving = true;
        }

        // 滑鼠點擊目的地移動
        if (clickTarget && !isMoving) {
          const toTarget = new THREE.Vector3().subVectors(clickTarget, player.position);
          toTarget.y = 0;
          const dist = toTarget.length();
          if (dist < 0.25) {
            clickTarget = null;
            clickMarker.visible = false;
          } else {
            toTarget.normalize();
            // 主角自動轉向目的地
            player.rotation.y = Math.atan2(-toTarget.x, -toTarget.z);
            dx = toTarget.x * moveSpeed * dt;
            dz = toTarget.z * moveSpeed * dt;
            isMoving = true;
          }
        }

        // 分軸做碰撞檢查，讓主角貼著牆滑動不會卡死
        if (dx !== 0 || dz !== 0) {
          const tryX = player.position.x + dx;
          if (canMoveTo(tryX, player.position.z, 0.45)) {
            player.position.x = tryX;
          }
          const tryZ = player.position.z + dz;
          if (canMoveTo(player.position.x, tryZ, 0.45)) {
            player.position.z = tryZ;
          }
        }

        // 檢查是否靠近任何一扇可互動的門（2 公尺內）
        nearbyDoor = null;
        for (const d of interactiveDoors) {
          const dist = player.position.distanceTo(d.doorWorldPos);
          if (dist < 2.2) {
            nearbyDoor = d;
            break;
          }
        }

        if (nearbyDoor) {
          hintBox.textContent = `按 E 開門（進入${nearbyDoor.name}）`;
          hintBox.style.display = 'block';
        } else {
          hintBox.style.display = 'none';
        }
      }

      // --- 狀態 2：開門並自動走進店裡 ---
      else if (mode === 'entering' && activeDoor) {
        animTimer += dt;
        // 等待 0.45 秒門開了之後，主角自動走進門裡
        if (animTimer > 0.45) {
          const target = activeDoor.enterTargetPos;
          const toDoor = new THREE.Vector3().subVectors(target, player.position);
          toDoor.y = 0;
          if (toDoor.length() > 0.15) {
            toDoor.normalize();
            player.rotation.y = Math.atan2(-toDoor.x, -toDoor.z);
            player.position.addScaledVector(toDoor, 4.0 * dt);
            isMoving = true;
          }
        }
        // 畫面變黑
        if (animTimer > 0.9) {
          fadeOverlay.classList.add('active');
        }
        // 載入對應的遊戲或數學問答頁面
        if (animTimer > 1.55) {
          mode = 'inside';
          openGameFrame(activeDoor.url);
        }
      }

      // --- 狀態 3：通關後從店裡跑出來、跳躍並舉起雙手 ---
      else if (mode === 'exiting' && activeDoor) {
        animTimer += dt;
        if (animTimer < 0.75) {
          // 往外跑
          const toOut = new THREE.Vector3().subVectors(activeDoor.exitRunToPos, player.position);
          toOut.y = 0;
          if (toOut.length() > 0.1) {
            toOut.normalize();
            player.position.addScaledVector(toOut, 4.5 * dt);
            isMoving = true;
          }
        } else if (animTimer < 1.55) {
          // 跳一下並舉起雙手慶祝
          const p = (animTimer - 0.75) / 0.8;
          player.position.y = Math.sin(p * Math.PI) * 1.1;
          leftArmPivot.rotation.x = -Math.PI + 0.3;
          rightArmPivot.rotation.x = -Math.PI + 0.3;
        } else {
          // 慶祝結束，關門並恢復自由移動
          player.position.y = 0;
          leftArmPivot.rotation.x = 0;
          rightArmPivot.rotation.x = 0;
          activeDoor.targetAngle = 0;
          activeDoor = null;
          mode = 'explore';
        }
      }

      // --- 主角手腳擺動動畫 ---
      if (isMoving) {
        walkPhase += dt * 11;
        const swing = Math.sin(walkPhase) * 0.65;
        leftArmPivot.rotation.x = swing;
        rightArmPivot.rotation.x = -swing;
        leftLegPivot.rotation.x = -swing;
        rightLegPivot.rotation.x = swing;
      } else if (mode === 'explore') {
        leftArmPivot.rotation.x *= 0.82;
        rightArmPivot.rotation.x *= 0.82;
        leftLegPivot.rotation.x *= 0.82;
        rightLegPivot.rotation.x *= 0.82;
      }

      // --- 門的平滑旋轉動畫 ---
      for (const d of interactiveDoors) {
        d.currentAngle += (d.targetAngle - d.currentAngle) * 0.12;
        d.doorPivot.rotation.y = d.currentAngle;
      }

      // --- 陪伴主角的小狗跟隨動畫 ---
      const desiredDogPos = new THREE.Vector3(
        player.position.x + Math.cos(player.rotation.y) * 1.2 + Math.sin(player.rotation.y) * 0.9,
        0,
        player.position.z - Math.sin(player.rotation.y) * 1.2 + Math.cos(player.rotation.y) * 0.9
      );
      const dogDist = companionDog.group.position.distanceTo(desiredDogPos);
      if (dogDist > 0.2) {
        const dir = new THREE.Vector3().subVectors(desiredDogPos, companionDog.group.position).normalize();
        companionDog.group.position.addScaledVector(dir, Math.min(dogDist, 5.2 * dt));
        companionDog.group.rotation.y = Math.atan2(-dir.x, -dir.z);
        companionDog.tail.rotation.z = Math.sin(elapsed * 0.015) * 0.5;
        companionDog.legs.forEach((leg, idx) => {
          leg.rotation.x = Math.sin(elapsed * 0.015 + idx * Math.PI) * 0.4;
        });
      } else {
        companionDog.tail.rotation.z = Math.sin(elapsed * 0.008) * 0.3;
      }

      // --- 小鎮裡貓、狗、兔子的自由散步與動畫 ---
      for (const a of roamingAnimals) {
        a.decisionTimer -= dt;
        if (a.decisionTimer <= 0) {
          a.decisionTimer = 1.2 + Math.random() * 2.5;
          a.isMoving = Math.random() > 0.25;
          a.targetHeading += (Math.random() - 0.5) * Math.PI * 1.3;
        }

        // 平滑轉向目標方向
        let diff = a.targetHeading - a.heading;
        while (diff > Math.PI) diff -= Math.PI * 2;
        while (diff < -Math.PI) diff += Math.PI * 2;
        a.heading += diff * Math.min(1, dt * 4);
        a.model.group.rotation.y = a.heading;

        if (a.isMoving) {
          const fx = -Math.sin(a.heading);
          const fz = -Math.cos(a.heading);
          const nx = a.model.group.position.x + fx * a.speed * dt;
          const nz = a.model.group.position.z + fz * a.speed * dt;

          if (canMoveTo(nx, nz, 0.35)) {
            a.model.group.position.x = nx;
            a.model.group.position.z = nz;
            a.phase += dt * (a.model.hop ? 13 : 10);

            if (a.model.hop) {
              // 兔子跳躍動作
              a.model.group.position.y = Math.max(0, Math.sin(a.phase)) * 0.22;
            }
            a.model.legs.forEach((leg, idx) => {
              leg.rotation.x = Math.sin(a.phase + idx * Math.PI) * 0.45;
            });
            a.model.tail.rotation.z = Math.sin(a.phase * 1.4) * 0.4;
          } else {
            // 碰到障礙物或邊界就換方向
            a.targetHeading += Math.PI * (0.6 + Math.random() * 0.6);
            a.model.group.position.y = 0;
          }
        } else {
          a.model.group.position.y = 0;
          a.model.legs.forEach((leg) => { leg.rotation.x *= 0.8; });
          a.model.tail.rotation.z = Math.sin(elapsed * 0.007 + a.phase) * 0.25;
        }
      }

      // --- 鎮民從一個點走到另一個點 ---
      for (const npc of npcs) {
        const goal = npc.goingToB ? npc.pointB : npc.pointA;
        const toGoal = new THREE.Vector3().subVectors(goal, npc.group.position);
        toGoal.y = 0;
        const dist = toGoal.length();

        if (dist < 0.3) {
          // 抵達目標點後稍作停留，再折返走向另一個點
          npc.waitTimer += dt;
          npc.leftArmPivot.rotation.x *= 0.82;
          npc.rightArmPivot.rotation.x *= 0.82;
          npc.leftLegPivot.rotation.x *= 0.82;
          npc.rightLegPivot.rotation.x *= 0.82;

          if (npc.waitTimer >= 1.0) {
            npc.waitTimer = 0;
            npc.goingToB = !npc.goingToB;
          }
        } else {
          toGoal.normalize();
          npc.group.rotation.y = Math.atan2(-toGoal.x, -toGoal.z);

          const stepX = npc.group.position.x + toGoal.x * npc.speed * dt;
          const stepZ = npc.group.position.z + toGoal.z * npc.speed * dt;

          if (canMoveTo(stepX, npc.group.position.z, 0.4)) {
            npc.group.position.x = stepX;
          }
          if (canMoveTo(npc.group.position.x, stepZ, 0.4)) {
            npc.group.position.z = stepZ;
          }

          // 鎮民走路手腳擺動
          npc.walkPhase += dt * 8.5;
          const swing = Math.sin(npc.walkPhase) * 0.55;
          npc.leftArmPivot.rotation.x = swing;
          npc.rightArmPivot.rotation.x = -swing;
          npc.leftLegPivot.rotation.x = -swing;
          npc.rightLegPivot.rotation.x = swing;
        }
      }

      // --- 相機在主角後上方平滑跟隨 ---
      const camOffset = new THREE.Vector3(
        Math.sin(player.rotation.y) * 6.5,
        4.2,
        Math.cos(player.rotation.y) * 6.5
      );
      const targetCamPos = new THREE.Vector3().copy(player.position).add(camOffset);
      camera.position.lerp(targetCamPos, 0.08);

      const lookAtPos = new THREE.Vector3(
        player.position.x,
        player.position.y + 1.4,
        player.position.z
      );
      camera.lookAt(lookAtPos);

      renderer.render(scene, camera);
    }

    animate();

    // 視窗縮放時自適應
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
```

</details>


[提交紀錄](https://github.com/yoyojj0011-oss/20261217/commit/50eda8c74d28d25170aa3aad2207f15bc5a16210)

截圖：待補實際 3D 遊戲畫面。

---

## 詢問AI_7｜修正書店入口並驗證檔案

> 結果：GitHub 原始碼修正及比對成功；公開網站操作待驗收｜2026/12/17

實際需求：檢查書店引用並修正 math/index.html 缺檔問題，保留其他功能。

修正方式：檢查兩份 3D HTML、數學問答、遊戲檔案與課程說明。兩份首頁都指定相同入口，因此新增 math/index.html，內容與原數學問答完全相同；不改遊戲邏輯、不刪原檔。

- 修正前：首頁引用 math/index.html，但該檔不存在。
- 修正後：math/index.html 與原數學 HTML 均存在，GitHub blob SHA 完全一致。
- [修正提交](https://github.com/yoyojj0011-oss/20261217/commit/f93099d6683e7e97db924d0f0f0aad5a61e79fc8)
- [修正後完整數學程式碼](https://github.com/yoyojj0011-oss/20261217/blob/f93099d6683e7e97db924d0f0f0aad5a61e79fc8/math/index.html)（完整內容亦見 Step 5）

公開網址、電玩店入口、數學問答入口及 Three.js 函式庫曾嘗試透過外部網頁工具讀取，但工具無法取得頁面，未取得 HTTP 狀態或實際畫面。此結果不是網站故障的證明；仍須使用瀏覽器實測。沒有當次遊戲截圖，不以其他畫面替代。

---

## 驗收紀錄

以下為老師指定驗收條件與目前的原始碼檢查結果；未進行實際操作的項目不標示通過。

| 驗收條件 | 原始碼檢查 | 實際操作 |
|---|---|---|
| 開啟網頁看到小鎮、招牌及主角 | 有場景建構程式 | 待驗收 |
| 按方向鍵移動、手腳擺動、碰撞停止 | 有移動、動畫及碰撞邏輯 | 待驗收 |
| 靠近電玩店按 E，門打開並載入遊戲 | 有開門及 iframe 邏輯 | 待驗收 |
| 答完題目走到出口，返回小鎮並顯示得分 | 有完成訊息接收及退出邏輯 | 待驗收 |
| 手機模式顯示方向及 E 按鈕 | 有觸控按鈕程式 | 待驗收 |
| 延伸：書店數學問答 | 已新增正確入口，原始碼比對一致 | 待公開部署及實際操作驗收 |

## 作業檢核清單

- [x] 原始四筆 AI 紀錄保留，補充兩次可核對的 GitHub 修改紀錄
- [x] 附上各實作步驟的程式片段及最終完整 HTML
- [x] 書店數學問答路徑已修正並比對原始碼
- [ ] 依老師五項驗收條件實際操作
- [ ] 補齊實際遊戲截圖
- [ ] 核對完整中文註解
- [ ] 於提示教練填寫三題反思（僅供老師閱讀，不放入公開筆記）
- [ ] 確認 GitHub Pages 最新版可正常操作
- [ ] 發布 HackMD 並補入網址
- [x] 已更新 GitHub 繳交資料夾的最新版 README 與程式碼 ZIP
- [ ] 學生自行下載、補實測與截圖後上傳學校平台

## 繳交檔案版本紀錄

- 程式基準：首頁提交 50eda8c74d28d25170aa3aad2207f15bc5a16210；書店入口修正 f93099d6683e7e97db924d0f0f0aad5a61e79fc8。
- [新版程式碼 ZIP](https://github.com/yoyojj0011-oss/20261217/blob/main/繳交/小鎮電玩店_20261217/小鎮電玩店_20261217_程式碼.zip) 已重建並提交 c1c6962b568f7885b1c7121e49a001f4df408756。共 22 個檔案，611,592 bytes；重新讀取確認 GitHub blob SHA aa14ef20dc32dcd7d1d36aac78b892e773890ef9。
- 沿用首次繳交 ZIP 的未修改資源，將 index.html 與 math/index.html 更新為現行 GitHub 原始位元組；所有專案檔案大小與該版儲存庫清單一致，重建後 ZIP 中央目錄已檢查。未進行實際解壓執行驗收。
- 依提示教練規則不包含根目錄 lib/；需從老師範例複製 lib/three.module.js 回去才能本機執行。公開 GitHub 儲存庫仍有函式庫。
- 不包含私人反思、學習歷程、筆記及繳交資料夾本身；README.md 另外繳交。
- HackMD 完整發布稿：[HackMD.md](https://github.com/yoyojj0011-oss/20261217/blob/main/繳交/小鎮電玩店_20261217/HackMD.md)。尚未登入 HackMD 發布，發布網址待學生補入。
- 公開部署查詢未取得該次提交的工作流程紀錄；不代表部署失敗，也不能據此確認成功。

## 檔案連結

- [最終首頁原始碼](https://github.com/yoyojj0011-oss/20261217/blob/main/index.html)
- [電玩店遊戲資料夾（老師提供）](https://github.com/yoyojj0011-oss/20261217/tree/main/game)
- [數學問答正式入口](https://github.com/yoyojj0011-oss/20261217/blob/main/math/index.html)
- [Three.js 函式庫](https://github.com/yoyojj0011-oss/20261217/tree/main/lib)

本筆記只整理 2026/12/17 小鎮電玩店作業，不包含其他課程或遊戲。程式片段與完整檔案取自 GitHub 現存及歷史提交；未保存的歷史程式、截圖及驗收結果不補造。

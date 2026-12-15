---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/15 10:36:41

:::success
```tex!
加入一個書店，進入之後可以顯示簡單的加減乘除數學題目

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
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 小鎮、GAME 電玩店與 BOOK 書店</title>

  <!-- 避免瀏覽器自動請求不存在的 favicon.ico 產生 404 錯誤 -->
  <link rel="icon" href="data:image/svg+xml," />

  <!-- 設定 importmap 將 "three" 指向本地 lib/three.module.js（不使用 CDN） -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 全螢幕與防捲動基礎設定 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    html,
    body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #141824;
      font-family: "Microsoft JhengHei", "PingFang TC", "Noto Sans TC", sans-serif;
    }

    /* 3D 場景容器佔滿整個螢幕 */
    #scene-container {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
    }

    /* 進出店鋪黑幕漸變遮罩 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.45s ease;
      z-index: 20;
    }

    #fade-overlay.active {
      opacity: 1;
    }

    /* 畫面上方中央：闖關完成橫幅 */
    #clear-banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translate(-50%, -140%);
      background: linear-gradient(135deg, #ff2a85, #7b2cbf);
      color: #ffffff;
      font-size: clamp(18px, 2.6vw, 28px);
      font-weight: 800;
      padding: 12px 28px;
      border-radius: 999px;
      border: 2px solid #ffd6ea;
      box-shadow: 0 10px 30px rgba(255, 42, 133, 0.45);
      z-index: 35;
      opacity: 0;
      pointer-events: none;
      transition: transform 0.4s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.35s ease;
      white-space: nowrap;
    }

    #clear-banner.show {
      transform: translate(-50%, 0);
      opacity: 1;
    }

    /* 提示文字：桌機在下方中央 */
    #prompt-text {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(15, 20, 32, 0.78);
      color: #f8fafc;
      font-size: clamp(14px, 1.8vw, 18px);
      font-weight: 600;
      padding: 10px 22px;
      border-radius: 14px;
      border: 1px solid rgba(255, 255, 255, 0.18);
      backdrop-filter: blur(6px);
      z-index: 15;
      pointer-events: none;
      text-align: center;
      max-width: 92vw;
    }

    /* 手機 / 觸控操作按鈕區（預設隱藏） */
    #mobile-controls {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 18;
      pointer-events: none;
    }

    #dpad {
      position: absolute;
      left: 22px;
      bottom: 22px;
      width: 156px;
      height: 156px;
      pointer-events: auto;
    }

    .pad-btn {
      position: absolute;
      width: 52px;
      height: 52px;
      border-radius: 14px;
      border: 2px solid rgba(255, 255, 255, 0.35);
      background: rgba(20, 26, 42, 0.75);
      color: #ffffff;
      font-size: 22px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.35);
    }

    .pad-btn:active,
    .pad-btn.pressed {
      background: rgba(255, 42, 133, 0.85);
      transform: scale(0.95);
    }

    .pad-btn[data-dir="up"] {
      top: 0;
      left: 52px;
    }

    .pad-btn[data-dir="down"] {
      bottom: 0;
      left: 52px;
    }

    .pad-btn[data-dir="left"] {
      left: 0;
      top: 52px;
    }

    .pad-btn[data-dir="right"] {
      right: 0;
      top: 52px;
    }

    /* 右下角圓形「E」按鈕 */
    #btn-e {
      position: absolute;
      right: 26px;
      bottom: 36px;
      width: 76px;
      height: 76px;
      border-radius: 50%;
      border: 2px solid #ff9ed2;
      background: rgba(123, 44, 191, 0.88);
      color: #ffffff;
      font-size: 26px;
      font-weight: 900;
      pointer-events: auto;
      box-shadow: 0 8px 24px rgba(123, 44, 191, 0.5);
    }

    #btn-e:active,
    #btn-e.pressed {
      background: #ff2a85;
      transform: scale(0.94);
    }

    /* 手機模式（含 F12 切換手機視窗）：顯示方向鍵與 E 鍵，提示文字改放畫面上方 */
    body.mobile-mode #mobile-controls {
      display: block;
    }

    body.mobile-mode #prompt-text {
      top: 18px;
      bottom: auto;
    }

    body.mobile-mode #clear-banner.show {
      top: 68px;
    }

    /* 全螢幕 iframe 蓋在 3D 畫面上（電玩店 p5.js 遊戲） */
    #game-frame {
      display: none;
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      z-index: 30;
      background: #000000;
    }

    #game-frame.active {
      display: block;
    }

    /* 書店數學小測驗面板 */
    #bookstore-modal {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(10, 14, 26, 0.78);
      backdrop-filter: blur(5px);
      z-index: 32;
      align-items: center;
      justify-content: center;
      padding: 18px;
    }

    #bookstore-modal.active {
      display: flex;
    }

    .book-card {
      width: 100%;
      max-width: 440px;
      background: #fffdf7;
      color: #1e293b;
      border-radius: 22px;
      border: 4px solid #d97706;
      box-shadow: 0 18px 45px rgba(0, 0, 0, 0.45);
      padding: 24px 22px;
      text-align: center;
    }

    .book-tag {
      display: inline-block;
      background: #fef3c7;
      color: #b45309;
      font-weight: 800;
      font-size: 13px;
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    .book-title {
      font-size: 22px;
      font-weight: 900;
      color: #78350f;
      margin-bottom: 14px;
    }

    .math-question {
      background: #fffbeb;
      border: 2px dashed #f59e0b;
      border-radius: 16px;
      padding: 18px 12px;
      font-size: 32px;
      font-weight: 900;
      color: #0f172a;
      margin-bottom: 16px;
      letter-spacing: 2px;
    }

    .math-input-row {
      display: flex;
      gap: 10px;
      justify-content: center;
      margin-bottom: 12px;
    }

    #math-answer-input {
      width: 150px;
      padding: 10px 14px;
      font-size: 20px;
      font-weight: 700;
      text-align: center;
      border-radius: 12px;
      border: 2px solid #cbd5e1;
      outline: none;
      user-select: text;
      -webkit-user-select: text;
    }

    #math-answer-input:focus {
      border-color: #d97706;
    }

    .book-btn {
      padding: 10px 18px;
      font-size: 16px;
      font-weight: 800;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      transition: transform 0.12s ease, opacity 0.15s ease;
    }

    .book-btn:active {
      transform: scale(0.96);
    }

    #math-submit-btn {
      background: #d97706;
      color: #ffffff;
    }

    #math-feedback {
      min-height: 26px;
      font-size: 16px;
      font-weight: 800;
      margin-bottom: 14px;
    }

    .book-actions {
      display: flex;
      gap: 10px;
      justify-content: center;
      flex-wrap: wrap;
    }

    #math-next-btn {
      background: #0284c7;
      color: #ffffff;
    }

    #math-exit-btn {
      background: #475569;
      color: #ffffff;
    }
  </style>
</head>
<body>
  <!-- 3D 畫布容器 -->
  <div id="scene-container"></div>

  <!-- 黑幕過場遮罩 -->
  <div id="fade-overlay" aria-hidden="true"></div>

  <!-- 畫面上方中央過關橫幅 -->
  <div id="clear-banner" role="status" aria-live="polite"></div>

  <!-- 提示文字 -->
  <div id="prompt-text">使用 WASD 或方向鍵移動，靠近電玩店或書店按 E 開門</div>

  <!-- 手機操作按鈕（左下方向鍵、右下圓形 E 按鈕） -->
  <div id="mobile-controls" aria-label="手機操作控制">
    <div id="dpad">
      <button type="button" class="pad-btn" data-dir="up" aria-label="向上">↑</button>
      <button type="button" class="pad-btn" data-dir="left" aria-label="向左">←</button>
      <button type="button" class="pad-btn" data-dir="right" aria-label="向右">→</button>
      <button type="button" class="pad-btn" data-dir="down" aria-label="向下">↓</button>
    </div>
    <button type="button" id="btn-e" aria-label="開門">E</button>
  </div>

  <!-- 載入 game/index.html 的全螢幕 iframe -->
  <iframe id="game-frame" title="電玩店闖關遊戲" allow="autoplay"></iframe>

  <!-- 書店數學題目互動視窗 -->
  <div id="bookstore-modal" role="dialog" aria-modal="true" aria-labelledby="book-modal-title">
    <div class="book-card">
      <div class="book-tag">BOOK 書店・隨堂算算看</div>
      <h2 id="book-modal-title" class="book-title">加減乘除數學小測驗</h2>
      <div id="math-question" class="math-question">12 + 8 = ?</div>
      <div class="math-input-row">
        <input
          type="number"
          id="math-answer-input"
          inputmode="numeric"
          placeholder="輸入答案"
          aria-label="輸入數學答案"
        />
        <button type="button" id="math-submit-btn" class="book-btn">送出答案</button>
      </div>
      <div id="math-feedback"></div>
      <div class="book-actions">
        <button type="button" id="math-next-btn" class="book-btn">下一題</button>
        <button type="button" id="math-exit-btn" class="book-btn">走出書店</button>
      </div>
    </div>
  </div>

  <script type="module">
    /* ========================================================================
     * 0. 載入本地 three.module.js（優先使用 importmap，若受 Live Server 干擾則改用本地路徑）
     * ======================================================================== */
    async function loadThree() {
      try {
        return await import('three');
      } catch (_) {
        const fallbackUrl = new URL('./lib/three.module.js', import.meta.url).href;
        return await import(fallbackUrl);
      }
    }

    const THREE = await loadThree();

    /* ========================================================================
     * 1. DOM 元素與狀態變數初始化
     * ======================================================================== */
    const sceneContainer = document.getElementById('scene-container');
    const promptEl = document.getElementById('prompt-text');
    const fadeOverlay = document.getElementById('fade-overlay');
    const clearBanner = document.getElementById('clear-banner');
    const gameFrame = document.getElementById('game-frame');
    const btnE = document.getElementById('btn-e');
    const padButtons = document.querySelectorAll('.pad-btn');

    // 書店數學題目元件
    const bookstoreModal = document.getElementById('bookstore-modal');
    const mathQuestionEl = document.getElementById('math-question');
    const mathInputEl = document.getElementById('math-answer-input');
    const mathSubmitBtn = document.getElementById('math-submit-btn');
    const mathFeedbackEl = document.getElementById('math-feedback');
    const mathNextBtn = document.getElementById('math-next-btn');
    const mathExitBtn = document.getElementById('math-exit-btn');

    // 40x40 草地邊界 [-20, 20]、主角半徑與開門互動距離（2 公尺）
    const TOWN_HALF_SIZE = 20;
    const PLAYER_RADIUS = 0.55;
    const DOOR_INTERACT_DIST = 2.0;

    // 狀態機：
    // 'exploring'  -> 小鎮自由探索
    // 'entering'   -> 門轉開、主角走進門並黑幕過場
    // 'playing'    -> 電玩店 p5.js 遊戲進行中
    // 'reading'    -> 書店數學題目進行中
    // 'exiting'    -> 從店裡走出來（電玩店過關時跳躍舉手）
    let mode = 'exploring';
    let activeShopKey = null; // 'arcade' 或 'bookstore'
    let celebrateTimer = 0;
    let bannerTimer = null;
    let clickTarget = null;

    // 各店鋪的門軸、門角度與出入口座標
    const shopDoors = {
      arcade: {
        pivot: null,
        targetAngle: 0,
        doorPos: new THREE.Vector3(),
        frontPos: new THREE.Vector3(),
        insidePos: new THREE.Vector3(),
        closeTimer: null,
      },
      bookstore: {
        pivot: null,
        targetAngle: 0,
        doorPos: new THREE.Vector3(),
        frontPos: new THREE.Vector3(),
        insidePos: new THREE.Vector3(),
        closeTimer: null,
      },
    };

    const keysPressed = {
      up: false,
      down: false,
      left: false,
      right: false,
    };

    /* ========================================================================
     * 2. 建立場景、相機、渲染器與燈光
     * ======================================================================== */
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb);
    scene.fog = new THREE.Fog(0x87ceeb, 38, 85);

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    sceneContainer.appendChild(renderer.domElement);

    const ambientLight = new THREE.AmbientLight(0xffffff, 0.72);
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xfff8e7, 1.15);
    dirLight.position.set(16, 26, 18);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 2048;
    dirLight.shadow.mapSize.height = 2048;
    dirLight.shadow.camera.near = 2;
    dirLight.shadow.camera.far = 75;
    const shadowBound = 24;
    dirLight.shadow.camera.left = -shadowBound;
    dirLight.shadow.camera.right = shadowBound;
    dirLight.shadow.camera.top = shadowBound;
    dirLight.shadow.camera.bottom = -shadowBound;
    scene.add(dirLight);

    /* ========================================================================
     * 3. 建立 40x40 草地與十字道路
     * ======================================================================== */
    const groundMesh = new THREE.Mesh(
      new THREE.BoxGeometry(40, 1, 40),
      new THREE.MeshStandardMaterial({ color: 0x5cb85c, roughness: 0.9 })
    );
    groundMesh.position.set(0, -0.5, 0);
    groundMesh.receiveShadow = true;
    scene.add(groundMesh);

    const roadMat = new THREE.MeshStandardMaterial({ color: 0x3b4252, roughness: 0.85 });
    const roadNS = new THREE.Mesh(new THREE.BoxGeometry(5, 0.06, 40), roadMat);
    roadNS.position.set(0, 0.03, 0);
    roadNS.receiveShadow = true;

    const roadEW = new THREE.Mesh(new THREE.BoxGeometry(40, 0.06, 5), roadMat);
    roadEW.position.set(0, 0.03, 0.01);
    roadEW.receiveShadow = true;
    scene.add(roadNS, roadEW);

    // 十字道路中央分隔線
    const lineMat = new THREE.MeshStandardMaterial({ color: 0xfacc15, roughness: 0.6 });
    for (let i = -18; i <= 18; i += 3) {
      if (Math.abs(i) < 3) continue;
      const dashNS = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.08, 1.3), lineMat);
      dashNS.position.set(0, 0.04, i);

      const dashEW = new THREE.Mesh(new THREE.BoxGeometry(1.3, 0.08, 0.18), lineMat);
      dashEW.position.set(i, 0.04, 0);
      scene.add(dashNS, dashEW);
    }

    /* ========================================================================
     * 4. 建立房子（方塊 + 四角錐屋頂）、「GAME 電玩店」與「BOOK 書店」
     * ======================================================================== */
    const houseColliders = [];

    /**
     * 用 CanvasTexture 繪製店鋪招牌貼圖
     */
    function createSignTexture(options) {
      const { text, bgColor, borderColor, textColor, glowColor } = options;
      const canvas = document.createElement('canvas');
      canvas.width = 1024;
      canvas.height = 256;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = bgColor;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.strokeStyle = borderColor;
      ctx.lineWidth = 10;
      ctx.strokeRect(14, 14, canvas.width - 28, canvas.height - 28);

      ctx.font = 'bold 88px "Microsoft JhengHei", "Noto Sans TC", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      if (glowColor) {
        ctx.shadowColor = glowColor;
        ctx.shadowBlur = 28;
      }
      ctx.fillStyle = textColor;
      ctx.fillText(text, canvas.width / 2, canvas.height / 2 + 4);

      const tex = new THREE.CanvasTexture(canvas);
      tex.colorSpace = THREE.SRGBColorSpace;
      return tex;
    }

    /**
     * 建立一棟房子，若指定 shopType（'arcade' 或 'bookstore'）則加上可轉動門與屋頂招牌
     */
    function createHouse(cfg) {
      const { x, z, width, height, depth, wallColor, roofColor, shopType = null } = cfg;
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 方塊牆身
      const wall = new THREE.Mesh(
        new THREE.BoxGeometry(width, height, depth),
        new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.7 })
      );
      wall.position.y = height / 2;
      wall.castShadow = true;
      wall.receiveShadow = true;
      group.add(wall);

      // 四角錐屋頂
      const roofHeight = Math.min(width, depth) * 0.55;
      const roofRadius = Math.hypot(width, depth) * 0.54;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(roofRadius, roofHeight, 4),
        new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.65 })
      );
      roof.position.y = height + roofHeight / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      if (!shopType) {
        const winMat = new THREE.MeshStandardMaterial({ color: 0xfff3b0, roughness: 0.3 });
        const winGeo = new THREE.BoxGeometry(1.1, 1.1, 0.16);
        const winL = new THREE.Mesh(winGeo, winMat);
        winL.position.set(-width * 0.24, height * 0.55, depth / 2 + 0.05);
        const winR = new THREE.Mesh(winGeo, winMat);
        winR.position.set(width * 0.24, height * 0.55, depth / 2 + 0.05);
        group.add(winL, winR);
      } else {
        const isArcade = shopType === 'arcade';
        const doorWidth = 1.5;
        const doorHeight = 2.5;
        const doorDepth = 0.16;

        // 門框上方飾條
        const topFrame = new THREE.Mesh(
          new THREE.BoxGeometry(doorWidth + 0.3, 0.2, 0.24),
          new THREE.MeshStandardMaterial({
            color: isArcade ? 0xff2a85 : 0xf59e0b,
            roughness: 0.4,
          })
        );
        topFrame.position.set(0, doorHeight + 0.1, depth / 2 + 0.06);
        group.add(topFrame);

        // 門軸設在左側門邊，旋轉時會繞著門邊轉開
        const doorPivot = new THREE.Group();
        doorPivot.position.set(-doorWidth / 2, 0, depth / 2 + 0.04);

        const doorMesh = new THREE.Mesh(
          new THREE.BoxGeometry(doorWidth, doorHeight, doorDepth),
          new THREE.MeshStandardMaterial({
            color: isArcade ? 0x3a0ca3 : 0x92400e,
            emissive: isArcade ? 0x1b064d : 0x291104,
            roughness: 0.35,
          })
        );
        doorMesh.position.set(doorWidth / 2, doorHeight / 2, 0);
        doorMesh.castShadow = true;

        const handle = new THREE.Mesh(
          new THREE.BoxGeometry(0.14, 0.14, 0.3),
          new THREE.MeshStandardMaterial({ color: 0xffd166, metalness: 0.5, roughness: 0.3 })
        );
        handle.position.set(doorWidth - 0.25, doorHeight * 0.48, 0.12);

        doorPivot.add(doorMesh, handle);
        group.add(doorPivot);

        // 屋頂前方招牌
        const signTex = isArcade
          ? createSignTexture({
              text: 'GAME 電玩店',
              bgColor: '#180828',
              borderColor: '#ff2a85',
              textColor: '#ff66b2',
              glowColor: '#ff2a85',
            })
          : createSignTexture({
              text: 'BOOK 書店',
              bgColor: '#3b1f0e',
              borderColor: '#fbbf24',
              textColor: '#fef08a',
              glowColor: null,
            });

        const signW = width * 0.9;
        const signH = signW * 0.25;
        const signMesh = new THREE.Mesh(
          new THREE.BoxGeometry(signW, signH, 0.28),
          new THREE.MeshBasicMaterial({ map: signTex })
        );
        signMesh.position.set(0, height + signH * 0.52, depth / 2 - 0.2);
        group.add(signMesh);

        const shopInfo = shopDoors[shopType];
        shopInfo.pivot = doorPivot;
        shopInfo.doorPos.set(x, 0, z + depth / 2);
        shopInfo.frontPos.set(x, 0, z + depth / 2 + 1.45);
        shopInfo.insidePos.set(x, 0, z + depth / 2 - 0.8);
      }

      scene.add(group);
      houseColliders.push({
        minX: x - width / 2,
        maxX: x + width / 2,
        minZ: z - depth / 2,
        maxZ: z + depth / 2,
      });
    }

    // 1. 深紫色大房子：GAME 電玩店（西北區）
    createHouse({
      x: -11,
      z: -11,
      width: 9.2,
      height: 5.4,
      depth: 8.2,
      wallColor: 0x3b155e,
      roofColor: 0x240b3b,
      shopType: 'arcade',
    });

    // 2. 暖木色大房子：BOOK 書店（東北區）
    createHouse({
      x: 11,
      z: -11,
      width: 8.4,
      height: 4.8,
      depth: 7.6,
      wallColor: 0xb45309,
      roofColor: 0x78350f,
      shopType: 'bookstore',
    });

    // 3. 天空藍房子（西南區）
    createHouse({
      x: -11,
      z: 11,
      width: 6.2,
      height: 3.8,
      depth: 6.2,
      wallColor: 0x4ea8de,
      roofColor: 0x2b6cb0,
    });

    // 4. 珊瑚紅房子（東南區）
    createHouse({
      x: 11,
      z: 11,
      width: 6.8,
      height: 4.2,
      depth: 6.0,
      wallColor: 0xe76f51,
      roofColor: 0x8d5b4c,
    });

    /* ========================================================================
     * 5. 建立 8 棵不同顏色的樹
     * ======================================================================== */
    function createTree(x, z, foliageColor, scale = 1) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);
      tree.scale.setScalar(scale);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.38, 1.8, 10),
        new THREE.MeshStandardMaterial({ color: 0x7f4f24, roughness: 0.9 })
      );
      trunk.position.y = 0.9;
      trunk.castShadow = true;
      trunk.receiveShadow = true;

      const crownMat = new THREE.MeshStandardMaterial({ color: foliageColor, roughness: 0.75 });
      const crown1 = new THREE.Mesh(new THREE.ConeGeometry(1.45, 2.3, 10), crownMat);
      crown1.position.y = 2.6;
      crown1.castShadow = true;

      const crown2 = new THREE.Mesh(new THREE.ConeGeometry(1.1, 1.9, 10), crownMat);
      crown2.position.y = 3.8;
      crown2.castShadow = true;

      tree.add(trunk, crown1, crown2);
      scene.add(tree);
    }

    [
      { x: -5.5, z: -6.5, color: 0x2d936c, scale: 1.0 },
      { x: 5.5, z: -6.5, color: 0x52b788, scale: 1.1 },
      { x: -5.5, z: 6.5, color: 0x74c69d, scale: 0.95 },
      { x: 5.5, z: 6.5, color: 0x40916c, scale: 1.05 },
      { x: -16.5, z: -5.5, color: 0x8ac926, scale: 0.9 },
      { x: 16.5, z: -5.5, color: 0x2ec4b6, scale: 1.05 },
      { x: -16.5, z: 5.5, color: 0x99d98c, scale: 1.0 },
      { x: 16.5, z: 5.5, color: 0x55a630, scale: 0.95 },
    ].forEach((t) => createTree(t.x, t.z, t.color, t.scale));

    /* ========================================================================
     * 6. 建立主角（方塊身體、球形頭、圓柱手腳、紅色帽子）
     * ======================================================================== */
    const playerRoot = new THREE.Group();
    playerRoot.position.set(0, 0, 7.5);
    scene.add(playerRoot);

    const playerBodyGroup = new THREE.Group();
    playerRoot.add(playerBodyGroup);

    const skinMat = new THREE.MeshStandardMaterial({ color: 0xffdbac, roughness: 0.6 });
    const shirtMat = new THREE.MeshStandardMaterial({ color: 0x2563eb, roughness: 0.6 });
    const pantsMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.7 });
    const hatMat = new THREE.MeshStandardMaterial({ color: 0xef4444, roughness: 0.5 });

    const torso = new THREE.Mesh(new THREE.BoxGeometry(0.76, 0.9, 0.46), shirtMat);
    torso.position.y = 1.25;
    torso.castShadow = true;

    const head = new THREE.Mesh(new THREE.SphereGeometry(0.38, 18, 18), skinMat);
    head.position.y = 2.08;
    head.castShadow = true;

    const hatTop = new THREE.Mesh(
      new THREE.SphereGeometry(0.4, 18, 14, 0, Math.PI * 2, 0, Math.PI * 0.55),
      hatMat
    );
    hatTop.position.y = 2.13;
    hatTop.castShadow = true;

    const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.46, 0.46, 0.06, 18), hatMat);
    hatBrim.position.set(0, 2.15, 0.1);
    hatBrim.rotation.x = 0.12;
    hatBrim.castShadow = true;

    playerBodyGroup.add(torso, head, hatTop, hatBrim);

    function createLimbPivot(x, y, radius, length, mat, pivotOffsetY) {
      const pivot = new THREE.Group();
      pivot.position.set(x, y, 0);
      const mesh = new THREE.Mesh(new THREE.CylinderGeometry(radius, radius * 0.9, length, 12), mat);
      mesh.position.y = pivotOffsetY;
      mesh.castShadow = true;
      pivot.add(mesh);
      return pivot;
    }

    const leftArmPivot = createLimbPivot(-0.52, 1.62, 0.12, 0.72, skinMat, -0.34);
    const rightArmPivot = createLimbPivot(0.52, 1.62, 0.12, 0.72, skinMat, -0.34);
    const leftLegPivot = createLimbPivot(-0.2, 0.8, 0.14, 0.8, pantsMat, -0.4);
    const rightLegPivot = createLimbPivot(0.2, 0.8, 0.14, 0.8, pantsMat, -0.4);
    playerBodyGroup.add(leftArmPivot, rightArmPivot, leftLegPivot, rightLegPivot);

    let walkCycle = 0;

    /* ========================================================================
     * 7. 書店簡單的加減乘除數學題目產生與判題邏輯
     * ======================================================================== */
    let currentMathAnswer = 0;

    function generateMathProblem() {
      const operators = ['+', '-', '×', '÷'];
      const op = operators[Math.floor(Math.random() * operators.length)];
      let a = 0;
      let b = 0;
      let ans = 0;

      if (op === '+') {
        a = Math.floor(Math.random() * 25) + 5;
        b = Math.floor(Math.random() * 25) + 5;
        ans = a + b;
      } else if (op === '-') {
        a = Math.floor(Math.random() * 25) + 15;
        b = Math.floor(Math.random() * 14) + 1;
        ans = a - b;
      } else if (op === '×') {
        a = Math.floor(Math.random() * 9) + 2;
        b = Math.floor(Math.random() * 9) + 2;
        ans = a * b;
      } else {
        // 除法確保整除，題目簡單好算
        b = Math.floor(Math.random() * 8) + 2;
        ans = Math.floor(Math.random() * 9) + 2;
        a = b * ans;
      }

      currentMathAnswer = ans;
      mathQuestionEl.textContent = `${a} ${op} ${b} = ?`;
      mathInputEl.value = '';
      mathFeedbackEl.textContent = '';
      mathFeedbackEl.style.color = '#1e293b';
      setTimeout(() => mathInputEl.focus(), 50);
    }

    function checkMathAnswer() {
      const raw = mathInputEl.value.trim();
      if (raw === '') {
        mathFeedbackEl.textContent = '請先輸入答案喔！';
        mathFeedbackEl.style.color = '#b45309';
        return;
      }
      const userNum = Number(raw);
      if (userNum === currentMathAnswer) {
        mathFeedbackEl.textContent = '答對了！好厲害！';
        mathFeedbackEl.style.color = '#15803d';
      } else {
        mathFeedbackEl.textContent = `再試一次！正確答案是 ${currentMathAnswer}`;
        mathFeedbackEl.style.color = '#dc2626';
      }
    }

    mathSubmitBtn.addEventListener('click', checkMathAnswer);
    mathInputEl.addEventListener('keydown', (e) => {
      if (e.key === 'Enter') {
        e.preventDefault();
        checkMathAnswer();
      }
    });
    mathNextBtn.addEventListener('click', generateMathProblem);

    // 離開書店：關閉題目視窗、主角走回門外並關門
    mathExitBtn.addEventListener('click', () => {
      bookstoreModal.classList.remove('active');
      playerRoot.position.set(shopDoors.bookstore.frontPos.x, 0, shopDoors.bookstore.frontPos.z);
      playerRoot.rotation.y = 0;
      shopDoors.bookstore.targetAngle = 0;
      activeShopKey = null;
      mode = 'exploring';
      window.focus();
    });

    /* ========================================================================
     * 8. 手機模式切換與操作事件（鍵盤、虛擬按鈕、點擊地面）
     * ======================================================================== */
    function updateMobileMode() {
      const mobile = window.innerWidth <= 820 || navigator.maxTouchPoints > 0;
      document.body.classList.toggle('mobile-mode', mobile);
    }
    updateMobileMode();

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
      updateMobileMode();
    });

    window.addEventListener('keydown', (e) => {
      if (mode === 'playing' || mode === 'reading') return;
      if (e.code === 'ArrowUp' || e.code === 'KeyW') {
        keysPressed.up = true;
        clickTarget = null;
      } else if (e.code === 'ArrowDown' || e.code === 'KeyS') {
        keysPressed.down = true;
        clickTarget = null;
      } else if (e.code === 'ArrowLeft' || e.code === 'KeyA') {
        keysPressed.left = true;
        clickTarget = null;
      } else if (e.code === 'ArrowRight' || e.code === 'KeyD') {
        keysPressed.right = true;
        clickTarget = null;
      } else if (e.code === 'KeyE') {
        triggerDoorInteraction();
      }
    });

    window.addEventListener('keyup', (e) => {
      if (e.code === 'ArrowUp' || e.code === 'KeyW') keysPressed.up = false;
      else if (e.code === 'ArrowDown' || e.code === 'KeyS') keysPressed.down = false;
      else if (e.code === 'ArrowLeft' || e.code === 'KeyA') keysPressed.left = false;
      else if (e.code === 'ArrowRight' || e.code === 'KeyD') keysPressed.right = false;
    });

    padButtons.forEach((btn) => {
      const dir = btn.dataset.dir;
      const down = (ev) => {
        ev.preventDefault();
        if (mode !== 'exploring') return;
        keysPressed[dir] = true;
        clickTarget = null;
        btn.classList.add('pressed');
      };
      const up = (ev) => {
        ev.preventDefault();
        keysPressed[dir] = false;
        btn.classList.remove('pressed');
      };
      btn.addEventListener('pointerdown', down);
      btn.addEventListener('pointerup', up);
      btn.addEventListener('pointerleave', up);
      btn.addEventListener('pointercancel', up);
    });

    btnE.addEventListener('pointerdown', (ev) => {
      ev.preventDefault();
      btnE.classList.add('pressed');
      triggerDoorInteraction();
    });
    btnE.addEventListener('pointerup', () => btnE.classList.remove('pressed'));
    btnE.addEventListener('pointerleave', () => btnE.classList.remove('pressed'));

    const raycaster = new THREE.Raycaster();
    const pointerNDC = new THREE.Vector2();

    renderer.domElement.addEventListener('pointerdown', (e) => {
      if (mode !== 'exploring') return;
      if (e.button !== undefined && e.button !== 0 && e.pointerType === 'mouse') return;

      const rect = renderer.domElement.getBoundingClientRect();
      pointerNDC.x = ((e.clientX - rect.left) / rect.width) * 2 - 1;
      pointerNDC.y = -((e.clientY - rect.top) / rect.height) * 2 + 1;

      raycaster.setFromCamera(pointerNDC, camera);
      const hit = new THREE.Vector3();
      if (raycaster.ray.intersectMesh(groundMesh, hit)) {
        const limit = TOWN_HALF_SIZE - PLAYER_RADIUS;
        clickTarget = {
          x: THREE.MathUtils.clamp(hit.x, -limit, limit),
          z: THREE.MathUtils.clamp(hit.z, -limit, limit),
        };
      }
    });

    /* ========================================================================
     * 9. 碰撞檢查、開門進店（電玩店 / 書店）與接收 p5.js 過關訊息
     * ======================================================================== */
    function getDistanceToShopDoor(shopKey) {
      const doorPos = shopDoors[shopKey].doorPos;
      return Math.hypot(
        playerRoot.position.x - doorPos.x,
        playerRoot.position.z - doorPos.z
      );
    }

    function findNearbyShop() {
      const arcadeDist = getDistanceToShopDoor('arcade');
      const bookDist = getDistanceToShopDoor('bookstore');
      if (arcadeDist <= DOOR_INTERACT_DIST && arcadeDist <= bookDist) {
        return { key: 'arcade', label: '電玩店' };
      }
      if (bookDist <= DOOR_INTERACT_DIST) {
        return { key: 'bookstore', label: '書店' };
      }
      return null;
    }

    function canMoveTo(x, z) {
      const limit = TOWN_HALF_SIZE - PLAYER_RADIUS;
      if (x < -limit || x > limit || z < -limit || z > limit) return false;

      for (const box of houseColliders) {
        const cx = THREE.MathUtils.clamp(x, box.minX, box.maxX);
        const cz = THREE.MathUtils.clamp(z, box.minZ, box.maxZ);
        const dx = x - cx;
        const dz = z - cz;
        if (dx * dx + dz * dz < PLAYER_RADIUS * PLAYER_RADIUS) return false;
      }
      return true;
    }

    function triggerDoorInteraction() {
      if (mode !== 'exploring') return;
      const nearby = findNearbyShop();
      if (!nearby) return;

      const shopKey = nearby.key;
      const shopInfo = shopDoors[shopKey];
      activeShopKey = shopKey;
      mode = 'entering';
      clickTarget = null;
      promptEl.textContent = `正在推開${nearby.label}的門...`;

      // 門繞著門邊轉開
      shopInfo.targetAngle = -Math.PI * 0.55;

      // 主角走進門裡並黑幕漸入
      setTimeout(() => {
        playerRoot.position.set(shopInfo.insidePos.x, 0, shopInfo.insidePos.z);
        playerRoot.rotation.y = Math.PI;
        fadeOverlay.classList.add('active');
      }, 450);

      // 依進入的是電玩店或書店顯示對應內容
      setTimeout(() => {
        fadeOverlay.classList.remove('active');
        if (shopKey === 'arcade') {
          mode = 'playing';
          gameFrame.src = './game/index.html';
          gameFrame.classList.add('active');
          gameFrame.onload = () => {
            try {
              gameFrame.contentWindow.focus();
            } catch (_) {}
          };
        } else {
          mode = 'reading';
          generateMathProblem();
          bookstoreModal.classList.add('active');
        }
      }, 950);
    }

    // 接收 p5.js 遊戲過關 postMessage { type: "game-cleared", score }
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || data.type !== 'game-cleared') return;

      const score = typeof data.score === 'number' ? data.score : 3;
      const arcadeShop = shopDoors.arcade;

      gameFrame.classList.remove('active');
      gameFrame.src = 'about:blank';
      window.focus();

      mode = 'exiting';
      activeShopKey = 'arcade';
      arcadeShop.targetAngle = -Math.PI * 0.55;
      celebrateTimer = 1.35;

      playerRoot.position.set(arcadeShop.insidePos.x, 0, arcadeShop.insidePos.z);
      playerRoot.rotation.y = 0;

      clearBanner.textContent = `闖關完成！得分 ${score} / 3`;
      clearBanner.classList.add('show');
      promptEl.textContent = '太棒了！闖關完成，準備走出電玩店！';

      if (bannerTimer) clearTimeout(bannerTimer);
      bannerTimer = setTimeout(() => clearBanner.classList.remove('show'), 3600);

      if (arcadeShop.closeTimer) clearTimeout(arcadeShop.closeTimer);
      arcadeShop.closeTimer = setTimeout(() => {
        arcadeShop.targetAngle = 0;
        activeShopKey = null;
        mode = 'exploring';
      }, 1600);
    });

    /* ========================================================================
     * 10. 每幀更新與渲染迴圈
     * ======================================================================== */
    const clock = new THREE.Clock();

    function updateWorld(dt) {
      // 平滑更新電玩店與書店的門角度
      ['arcade', 'bookstore'].forEach((key) => {
        const pivot = shopDoors[key].pivot;
        if (pivot) {
          pivot.rotation.y = THREE.MathUtils.lerp(
            pivot.rotation.y,
            shopDoors[key].targetAngle,
            Math.min(1, dt * 8)
          );
        }
      });

      let moveX = 0;
      let moveZ = 0;
      let isMoving = false;
      const moveSpeed = 6.2;

      if (mode === 'exploring') {
        if (keysPressed.up) moveZ -= 1;
        if (keysPressed.down) moveZ += 1;
        if (keysPressed.left) moveX -= 1;
        if (keysPressed.right) moveX += 1;

        if (moveX === 0 && moveZ === 0 && clickTarget) {
          const dx = clickTarget.x - playerRoot.position.x;
          const dz = clickTarget.z - playerRoot.position.z;
          const dist = Math.hypot(dx, dz);
          if (dist > 0.25) {
            moveX = dx / dist;
            moveZ = dz / dist;
          } else {
            clickTarget = null;
          }
        }

        if (moveX !== 0 || moveZ !== 0) {
          const len = Math.hypot(moveX, moveZ);
          moveX /= len;
          moveZ /= len;

          const nextX = playerRoot.position.x + moveX * moveSpeed * dt;
          const nextZ = playerRoot.position.z + moveZ * moveSpeed * dt;

          if (canMoveTo(nextX, playerRoot.position.z)) {
            playerRoot.position.x = nextX;
            isMoving = true;
          }
          if (canMoveTo(playerRoot.position.x, nextZ)) {
            playerRoot.position.z = nextZ;
            isMoving = true;
          }
          playerRoot.rotation.y = Math.atan2(moveX, moveZ);
        }

        const nearby = findNearbyShop();
        promptEl.textContent = nearby
          ? `按 E 開門（${nearby.label}）`
          : '使用 WASD / 方向鍵 / 點擊地面移動，靠近電玩店或書店按 E 開門';
      } else if (mode === 'exiting' && activeShopKey) {
        const exitZ = shopDoors[activeShopKey].frontPos.z;
        if (playerRoot.position.z < exitZ) {
          playerRoot.position.z = Math.min(exitZ, playerRoot.position.z + moveSpeed * 1.15 * dt);
          isMoving = true;
        }
      }

      if (celebrateTimer > 0) {
        celebrateTimer = Math.max(0, celebrateTimer - dt);
        const progress = 1 - celebrateTimer / 1.35;
        playerBodyGroup.position.y = Math.sin(Math.min(1, progress * 1.4) * Math.PI) * 1.15;
        leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, -Math.PI * 0.85, dt * 12);
        rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, -Math.PI * 0.85, dt * 12);
        leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, dt * 10);
        rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, dt * 10);
      } else {
        playerBodyGroup.position.y = THREE.MathUtils.lerp(playerBodyGroup.position.y, 0, dt * 12);
        const swing = isMoving ? Math.sin((walkCycle += dt * 11)) * 0.72 : 0;
        const rate = isMoving ? 1 : Math.min(1, dt * 10);
        leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, swing, rate);
        rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, -swing, rate);
        leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, -swing, rate);
        rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, swing, rate);
      }

      camera.position.lerp(
        new THREE.Vector3(playerRoot.position.x, 5.4, playerRoot.position.z + 8.2),
        Math.min(1, dt * 7)
      );
      camera.lookAt(playerRoot.position.x, 1.5, playerRoot.position.z - 1.2);
    }

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      updateWorld(dt);
      renderer.render(scene, camera);
    }

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 7 / 8 項（打包時間：2026/12/15 11:34:09）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [x] 反思三題都寫了（3 / 3）
- [x] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [x] 程式每一段都有中文註解　*自行勾選*
- [x] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [x] 繳交資料夾已上傳到學校作業區　*自行勾選*

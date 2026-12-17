---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 15:57:35

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來
【使用對象】大一同參與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40x40 草地、十字道路、多棟顏色不同的房子（方塊加四角錐屋項，多邊形方塊樂回形屋頂）、多棵不同顯色的樹，笔玩店是深紫色大房子，星頂招牌用 CanvasTexture 寫「GAME 带玩店」（寬虹粉紅守）、三角用方塊身發、球形頭、柱手腳組成，紅色帽子，帶著一隻鳥：遊殼在
game/index.html
【版面】網頁全瑩幕；相機在主角後上方跟随；提示文字在基面下方中央；遊戲用全螢幕 irame 蓋在3D 基面上；過關橫幅在素面上方中央；手機時左下角放1L-— 按鈕、右下角放圓形「E」按鈕，提示文字
政放番国上方
【互動】方向建或 WASD 走路和轉需，碰到房子停住，走到電玩店門口 2公尺內顯示「按E開門」
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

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
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>3D 小鎮冒險 - 電玩店闖關</title>
  <style>
    /* 網頁全螢幕並隱藏捲軸 */
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #87ceeb;
      font-family: sans-serif;
      user-select: none;
      -webkit-user-select: none;
    }

    /* 3D 畫布全螢幕容器 */
    #scene-container {
      width: 100%;
      height: 100%;
      display: block;
    }

    /* 闖關完成橫幅：固定在畫面最上方中央 */
    #clear-banner {
      display: none;
      position: fixed;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(20, 16, 42, 0.92);
      color: #ffea00;
      border: 3px solid #ff4fd8;
      border-radius: 16px;
      padding: 12px 26px;
      font-size: 22px;
      font-weight: bold;
      text-align: center;
      box-shadow: 0 0 20px rgba(255, 79, 216, 0.65);
      z-index: 30;
      white-space: nowrap;
    }

    /* 互動提示文字：固定在畫面下方中央 */
    #prompt-text {
      display: none;
      position: fixed;
      bottom: 32px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(0, 0, 0, 0.8);
      color: #ffffff;
      padding: 10px 22px;
      border-radius: 25px;
      font-size: 20px;
      font-weight: bold;
      border: 2px solid #ff4fd8;
      z-index: 20;
      pointer-events: none;
      white-space: nowrap;
    }

    /* p5.js 遊戲全螢幕 iframe，平時隱藏並蓋在 3D 畫面上 */
    #game-frame {
      display: none;
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      z-index: 100;
      background: #140f2d;
    }

    /* 觸控操作按鈕圖層 */
    #mobile-controls {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 25;
    }

    /* 左下角方向按鈕群組 */
    #dpad {
      position: fixed;
      bottom: 24px;
      left: 24px;
      width: 150px;
      height: 150px;
      pointer-events: auto;
    }

    .dpad-btn {
      position: absolute;
      width: 48px;
      height: 48px;
      background: rgba(255, 255, 255, 0.72);
      border: 2px solid #222;
      border-radius: 10px;
      font-size: 20px;
      font-weight: bold;
      color: #111;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      touch-action: none;
    }
    .dpad-btn:active {
      background: rgba(255, 255, 255, 0.98);
      transform: scale(0.95);
    }
    #btn-up    { top: 0;    left: 51px; }
    #btn-down  { bottom: 0; left: 51px; }
    #btn-left  { top: 51px; left: 0; }
    #btn-right { top: 51px; right: 0; }

    /* 右下角圓形 E 開門按鈕 */
    #btn-e {
      position: fixed;
      bottom: 42px;
      right: 28px;
      width: 78px;
      height: 78px;
      border-radius: 50%;
      background: rgba(255, 79, 216, 0.88);
      border: 3px solid #ffffff;
      color: #ffffff;
      font-size: 28px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      pointer-events: auto;
      touch-action: none;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.35);
    }
    #btn-e:active {
      background: #ff1ec8;
      transform: scale(0.94);
    }

    /* 手機窄螢幕時將提示文字往上移，避免被左下方向鍵擋住 */
    @media (max-width: 768px) {
      #prompt-text {
        bottom: 188px;
        font-size: 18px;
      }
      #clear-banner {
        font-size: 17px;
        padding: 10px 18px;
      }
    }
  </style>

  <!-- 使用 importmap 指定本地 lib/three.module.js，不透過 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
</head>
<body>
  <!-- 3D 小鎮場景容器 -->
  <div id="scene-container"></div>

  <!-- 過關橫幅（畫面最上方中央） -->
  <div id="clear-banner"></div>

  <!-- 開門提示文字（畫面下方中央；手機模式上移） -->
  <div id="prompt-text">按 E 開門</div>

  <!-- 手機／觸控操作按鈕 -->
  <div id="mobile-controls">
    <div id="dpad">
      <button class="dpad-btn" id="btn-up" aria-label="前進">▲</button>
      <button class="dpad-btn" id="btn-down" aria-label="後退">▼</button>
      <button class="dpad-btn" id="btn-left" aria-label="左轉">◀</button>
      <button class="dpad-btn" id="btn-right" aria-label="右轉">▶</button>
    </div>
    <button id="btn-e" aria-label="開門">E</button>
  </div>

  <!-- 嵌入 game/index.html 的全螢幕 iframe -->
  <iframe id="game-frame" src="" title="電玩店 p5.js 闖關遊戲"></iframe>

  <script type="module">
    import * as THREE from "three";

    // ==========================================
    // 1. 初始化 3D 場景、相機、渲染器與燈光
    // ==========================================
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb);

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      200
    );

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.shadowMap.enabled = true;
    document.getElementById("scene-container").appendChild(renderer.domElement);

    // 環境光與方向光（提供立體明暗與陰影）
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.72);
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xffffff, 0.95);
    dirLight.position.set(16, 28, 14);
    dirLight.castShadow = true;
    scene.add(dirLight);

    // ==========================================
    // 2. 建立 40x40 草地、十字道路與碰撞箱陣列
    // ==========================================
    const TOWN_HALF = 20; // 40x40 範圍為 -20 到 +20
    const ground = new THREE.Mesh(
      new THREE.PlaneGeometry(40, 40),
      new THREE.MeshStandardMaterial({ color: 0x56b847 })
    );
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    scene.add(ground);

    // 十字道路（南北向與東西向）
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x555555 });
    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(4, 40), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.y = 0.02;
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(40, 4), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.y = 0.02;
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 儲存每棟房子的 XZ 碰撞範圍，避免主角穿牆
    const houseBoxes = [];

    function registerBox(x, z, w, d) {
      houseBoxes.push({
        minX: x - w / 2 - 0.65,
        maxX: x + w / 2 + 0.65,
        minZ: z - d / 2 - 0.65,
        maxZ: z + d / 2 + 0.65,
      });
    }

    // ==========================================
    // 3. 建立一般房子（方塊＋四角錐屋頂 / 方塊＋回形屋頂）與樹木
    // ==========================================
    function createPyramidHouse(x, z, wallColor, roofColor, w = 5, h = 3.5, d = 5) {
      const group = new THREE.Group();

      // 房子本體（方塊）
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: wallColor })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 四角錐屋頂（4 邊圓錐）
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(Math.max(w, d) * 0.78, 2.5, 4),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = h + 1.25;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      group.position.set(x, 0, z);
      scene.add(group);
      registerBox(x, z, w, d);
    }

    function createRingRoofHouse(x, z, wallColor, roofColor, w = 5.4, h = 3.4, d = 5) {
      const group = new THREE.Group();

      // 房子本體（方塊）
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: wallColor })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 用四根方塊圍成「回」字形屋頂邊框，中央留出天井凹槽
      const roofMat = new THREE.MeshStandardMaterial({ color: roofColor });
      const barThick = 0.75;
      const barHeight = 0.85;
      const roofY = h + barHeight / 2;

      const frontBar = new THREE.Mesh(new THREE.BoxGeometry(w + 0.3, barHeight, barThick), roofMat);
      frontBar.position.set(0, roofY, d / 2 - barThick / 2 + 0.15);
      frontBar.castShadow = true;

      const backBar = new THREE.Mesh(new THREE.BoxGeometry(w + 0.3, barHeight, barThick), roofMat);
      backBar.position.set(0, roofY, -d / 2 + barThick / 2 - 0.15);
      backBar.castShadow = true;

      const leftBar = new THREE.Mesh(new THREE.BoxGeometry(barThick, barHeight, d - barThick * 1.4), roofMat);
      leftBar.position.set(-w / 2 + barThick / 2 - 0.15, roofY, 0);
      leftBar.castShadow = true;

      const rightBar = new THREE.Mesh(new THREE.BoxGeometry(barThick, barHeight, d - barThick * 1.4), roofMat);
      rightBar.position.set(w / 2 - barThick / 2 + 0.15, roofY, 0);
      rightBar.castShadow = true;

      group.add(frontBar, backBar, leftBar, rightBar);
      group.position.set(x, 0, z);
      scene.add(group);
      registerBox(x, z, w, d);
    }

    function createTree(x, z, leafColor, crownType = "cone") {
      const group = new THREE.Group();

      // 樹幹（圓柱）
      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.26, 0.36, 2.1, 8),
        new THREE.MeshStandardMaterial({ color: 0x6e4726 })
      );
      trunk.position.y = 1.05;
      trunk.castShadow = true;
      group.add(trunk);

      // 樹冠（圓錐或球體，搭配不同顏色）
      const crownGeo =
        crownType === "sphere"
          ? new THREE.SphereGeometry(1.35, 12, 12)
          : new THREE.ConeGeometry(1.45, 3.0, 8);
      const crown = new THREE.Mesh(
        crownGeo,
        new THREE.MeshStandardMaterial({ color: leafColor })
      );
      crown.position.y = crownType === "sphere" ? 2.9 : 3.2;
      crown.castShadow = true;
      group.add(crown);

      group.position.set(x, 0, z);
      scene.add(group);
    }

    // 擺放多棟不同顏色的房子（包含四角錐屋頂與回形屋頂）
    createPyramidHouse(-10, 9.5, 0xf2a65a, 0xb8332a, 5.2, 3.5, 4.8);
    createRingRoofHouse(10, 10, 0x64b5f6, 0x2c3e50, 5.4, 3.4, 5.0);
    createPyramidHouse(10, -10, 0xf7dc6f, 0xd35400, 5.4, 3.6, 5.0);

    // 擺放多棵不同顏色的樹
    const trees = [
      [-16, -4, 0x2e7d32, "cone"],
      [-15, 15, 0x66bb6a, "sphere"],
      [-5, 15, 0x1b5e20, "cone"],
      [15, 4, 0x43a047, "sphere"],
      [16, -4, 0x81c784, "cone"],
      [5, -16, 0x2e7d32, "sphere"],
      [-16, -15, 0x9ccc65, "sphere"],
      [15, 16, 0x388e3c, "cone"],
    ];
    trees.forEach(([x, z, color, type]) => createTree(x, z, color, type));

    // ==========================================
    // 4. 建立「電玩店」（深紫色大房子 + 霓虹粉紅字招牌 + 可旋轉開門）
    // ==========================================
    const arcadePos = { x: -10, z: -10 };
    const arcadeW = 7.2;
    const arcadeH = 4.6;
    const arcadeD = 6.2;

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.set(arcadePos.x, 0, arcadePos.z);
    scene.add(arcadeGroup);

    // 深紫色大房子本體
    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(arcadeW, arcadeH, arcadeD),
      new THREE.MeshStandardMaterial({ color: 0x3b125e })
    );
    arcadeBody.position.y = arcadeH / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    // 屋頂邊框裝飾
    const arcadeRoofBase = new THREE.Mesh(
      new THREE.BoxGeometry(arcadeW + 0.5, 0.45, arcadeD + 0.5),
      new THREE.MeshStandardMaterial({ color: 0x24093b })
    );
    arcadeRoofBase.position.y = arcadeH + 0.225;
    arcadeGroup.add(arcadeRoofBase);

    // 使用 CanvasTexture 繪製屋頂招牌「GAME 電玩店」（霓虹粉紅字）
    const signCanvas = document.createElement("canvas");
    signCanvas.width = 512;
    signCanvas.height = 160;
    const sctx = signCanvas.getContext("2d");
    sctx.fillStyle = "#160526";
    sctx.fillRect(0, 0, signCanvas.width, signCanvas.height);
    sctx.strokeStyle = "#ff4fd8";
    sctx.lineWidth = 10;
    sctx.strokeRect(8, 8, signCanvas.width - 16, signCanvas.height - 16);
    sctx.font = "bold 68px sans-serif";
    sctx.textAlign = "center";
    sctx.textBaseline = "middle";
    sctx.shadowColor = "#ff4fd8";
    sctx.shadowBlur = 20;
    sctx.fillStyle = "#ff66e0";
    sctx.fillText("GAME 電玩店", signCanvas.width / 2, signCanvas.height / 2);

    const signTexture = new THREE.CanvasTexture(signCanvas);
    const signBoard = new THREE.Mesh(
      new THREE.BoxGeometry(5.8, 1.8, 0.35),
      new THREE.MeshBasicMaterial({ map: signTexture })
    );
    signBoard.position.set(0, arcadeH + 1.45, arcadeD / 2 - 0.6);
    arcadeGroup.add(signBoard);

    // 門框深色入口底板
    const doorwayInside = new THREE.Mesh(
      new THREE.PlaneGeometry(1.8, 2.7),
      new THREE.MeshBasicMaterial({ color: 0x0a0014 })
    );
    doorwayInside.position.set(0, 1.35, arcadeD / 2 + 0.02);
    arcadeGroup.add(doorwayInside);

    // 以左門框為轉軸（pivot）建立會真的轉開的門
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-0.9, 0, arcadeD / 2 + 0.08);
    arcadeGroup.add(doorPivot);

    const doorMesh = new THREE.Mesh(
      new THREE.BoxGeometry(1.8, 2.7, 0.14),
      new THREE.MeshStandardMaterial({ color: 0xff4fd8 })
    );
    doorMesh.position.set(0.9, 1.35, 0);
    doorMesh.castShadow = true;
    doorPivot.add(doorMesh);

    // 註冊電玩店碰撞箱，並記錄門口世界座標
    registerBox(arcadePos.x, arcadePos.z, arcadeW, arcadeD);
    const doorFrontPos = new THREE.Vector3(arcadePos.x, 0, arcadePos.z + arcadeD / 2 + 0.45);

    // ==========================================
    // 5. 建立主角（方塊身體、球形頭、圓柱手腳、紅帽、一隻小鳥）
    // ==========================================
    const player = new THREE.Group();
    player.position.set(0, 0, 7);
    player.rotation.y = Math.PI; // 面向北方（-Z 方向，朝向電玩店區）
    scene.add(player);

    // 方塊身體
    const bodyMesh = new THREE.Mesh(
      new THREE.BoxGeometry(0.9, 1.1, 0.55),
      new THREE.MeshStandardMaterial({ color: 0x2979ff })
    );
    bodyMesh.position.y = 1.25;
    bodyMesh.castShadow = true;
    player.add(bodyMesh);

    // 球形頭部
    const headMesh = new THREE.Mesh(
      new THREE.SphereGeometry(0.42, 16, 16),
      new THREE.MeshStandardMaterial({ color: 0xffdfc4 })
    );
    headMesh.position.y = 2.2;
    headMesh.castShadow = true;
    player.add(headMesh);

    // 紅色帽子（帽身 + 帽簷）
    const hatMat = new THREE.MeshStandardMaterial({ color: 0xe53935 });
    const hatCrown = new THREE.Mesh(
      new THREE.CylinderGeometry(0.42, 0.45, 0.28, 16),
      hatMat
    );
    hatCrown.position.y = 2.55;
    player.add(hatCrown);

    const hatBrim = new THREE.Mesh(
      new THREE.CylinderGeometry(0.58, 0.58, 0.06, 16),
      hatMat
    );
    hatBrim.position.y = 2.43;
    player.add(hatBrim);

    // 圓柱手腳關節群組，方便走路時前後擺動
    function createLimbPivot(x, y, radius, height, colorHex) {
      const pivot = new THREE.Group();
      pivot.position.set(x, y, 0);
      const mesh = new THREE.Mesh(
        new THREE.CylinderGeometry(radius, radius, height, 10),
        new THREE.MeshStandardMaterial({ color: colorHex })
      );
      mesh.position.y = -height / 2;
      mesh.castShadow = true;
      pivot.add(mesh);
      player.add(pivot);
      return pivot;
    }

    const leftArm = createLimbPivot(-0.62, 1.75, 0.14, 0.85, 0xffdfc4);
    const rightArm = createLimbPivot(0.62, 1.75, 0.14, 0.85, 0xffdfc4);
    const leftLeg = createLimbPivot(-0.24, 0.72, 0.16, 0.72, 0x1e3a8a);
    const rightLeg = createLimbPivot(0.24, 0.72, 0.16, 0.72, 0x1e3a8a);

    // 跟著主角的一隻小鳥（球體身體 + 圓錐鳥嘴）
    const bird = new THREE.Group();
    const birdBody = new THREE.Mesh(
      new THREE.SphereGeometry(0.22, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffeb3b })
    );
    const birdBeak = new THREE.Mesh(
      new THREE.ConeGeometry(0.08, 0.22, 8),
      new THREE.MeshStandardMaterial({ color: 0xff9800 })
    );
    birdBeak.rotation.x = Math.PI / 2;
    birdBeak.position.z = 0.24;
    bird.add(birdBody, birdBeak);
    bird.position.set(0.95, 2.75, 0.1);
    player.add(bird);

    // ==========================================
    // 6. 輸入控制（方向鍵 / WASD / E 鍵 + 手機觸控按鈕）
    // ==========================================
    const input = { up: false, down: false, left: false, right: false };
    const promptEl = document.getElementById("prompt-text");
    const clearBannerEl = document.getElementById("clear-banner");
    const gameFrameEl = document.getElementById("game-frame");

    // 狀態機：normal（自由走動）、entering（開門並走進店內）、playing（p5.js 遊戲中）、exiting（過關跑出門口）
    let mode = "normal";
    let doorAngle = 0;
    let modeTimer = 0;
    let walkCycle = 0;

    // 進入 iframe 遊戲時，把焦點交給 iframe，讓方向鍵能直接被遊戲接收
    function focusGameFrame() {
      try {
        gameFrameEl.focus();
        if (gameFrameEl.contentWindow) {
          gameFrameEl.contentWindow.focus();
        }
      } catch (_) {
        // 忽略跨框架焦點限制
      }
    }

    // 讓 iframe 內的畫布也能透過點擊取得鍵盤焦點
    gameFrameEl.addEventListener("load", () => {
      if (mode === "playing") {
        focusGameFrame();
      }
    });

    window.addEventListener("keydown", (e) => {
      // 避免方向鍵觸發預設捲動或按鈕焦點移動
      if (
        e.code === "ArrowUp" ||
        e.code === "ArrowDown" ||
        e.code === "ArrowLeft" ||
        e.code === "ArrowRight"
      ) {
        e.preventDefault();
      }

      if (e.code === "ArrowUp" || e.code === "KeyW") input.up = true;
      if (e.code === "ArrowDown" || e.code === "KeyS") input.down = true;
      if (e.code === "ArrowLeft" || e.code === "KeyA") input.left = true;
      if (e.code === "ArrowRight" || e.code === "KeyD") input.right = true;
      if (e.code === "KeyE") triggerOpenDoor();
    });

    window.addEventListener("keyup", (e) => {
      if (e.code === "ArrowUp" || e.code === "KeyW") input.up = false;
      if (e.code === "ArrowDown" || e.code === "KeyS") input.down = false;
      if (e.code === "ArrowLeft" || e.code === "KeyA") input.left = false;
      if (e.code === "ArrowRight" || e.code === "KeyD") input.right = false;
    });

    function bindHoldControl(btnId, key) {
      const btn = document.getElementById(btnId);
      const press = (e) => {
        e.preventDefault();
        btn.blur();
        input[key] = true;
      };
      const release = (e) => {
        e.preventDefault();
        input[key] = false;
      };
      btn.addEventListener("pointerdown", press);
      btn.addEventListener("pointerup", release);
      btn.addEventListener("pointerleave", release);
      btn.addEventListener("pointercancel", release);
    }

    bindHoldControl("btn-up", "up");
    bindHoldControl("btn-down", "down");
    bindHoldControl("btn-left", "left");
    bindHoldControl("btn-right", "right");

    document.getElementById("btn-e").addEventListener("pointerdown", (e) => {
      e.preventDefault();
      e.currentTarget.blur();
      triggerOpenDoor();
    });

    // 靠近電玩店門口 2 公尺內按 E，觸發開門與進店
    function triggerOpenDoor() {
      if (mode !== "normal") return;
      const distToDoor = player.position.distanceTo(doorFrontPos);
      if (distToDoor <= 2.0) {
        input.up = false;
        input.down = false;
        input.left = false;
        input.right = false;
        mode = "entering";
        modeTimer = 0;
        promptEl.style.display = "none";
      }
    }

    // 檢查位置是否超出 40x40 小鎮邊界或撞到房子
    function isBlocked(x, z) {
      const limit = TOWN_HALF - 0.8;
      if (x < -limit || x > limit || z < -limit || z > limit) {
        return true;
      }
      for (const box of houseBoxes) {
        if (x > box.minX && x < box.maxX && z > box.minZ && z < box.maxZ) {
          return true;
        }
      }
      return false;
    }

    // ==========================================
    // 7. 接收 game/index.html 過關訊息並回到小鎮
    // ==========================================
    function exitGameToTown(score) {
      if (mode !== "playing" && gameFrameEl.style.display === "none") return;

      // 關閉全螢幕 iframe，回到 3D 小鎮
      gameFrameEl.style.display = "none";
      gameFrameEl.src = "";
      window.focus();

      // 在畫面上方中央顯示闖關完成與得分
      const safeScore = typeof score === "number" ? score : 0;
      clearBannerEl.textContent = `闖關完成！得分：${safeScore}`;
      clearBannerEl.style.display = "block";

      // 將主角放在電玩店門口內側，面向南方（門外）跑出來
      player.position.set(doorFrontPos.x, 0, doorFrontPos.z - 0.4);
      player.rotation.y = 0;
      doorAngle = -Math.PI * 0.62;
      mode = "exiting";
      modeTimer = 0;
    }

    window.addEventListener("message", (event) => {
      const data = event.data;
      if (!data) return;

      // 支援物件或字串形式的過關通知，確保答完題走到出口都能順利回到小鎮
      if (typeof data === "object") {
        if (
          data.type === "GAME_COMPLETE" ||
          data.type === "game_complete" ||
          data.type === "STAGE_CLEAR" ||
          data.type === "EXIT_GAME" ||
          data.complete === true ||
          data.cleared === true
        ) {
          exitGameToTown(data.score ?? data.points ?? 0);
        }
      } else if (
        data === "GAME_COMPLETE" ||
        data === "game_complete" ||
        data === "EXIT_GAME"
      ) {
        exitGameToTown(0);
      }
    });

    // ==========================================
    // 8. 動畫主迴圈：移動、碰撞、開門、相機跟隨
    // ==========================================
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      let isWalking = false;

      if (mode === "normal") {
        // 左右轉向
        const turnSpeed = 2.6;
        if (input.left) player.rotation.y += turnSpeed * dt;
        if (input.right) player.rotation.y -= turnSpeed * dt;

        // 前進與後退
        const moveSpeed = 6.5;
        let forwardDir = 0;
        if (input.up) forwardDir += 1;
        if (input.down) forwardDir -= 1;

        if (forwardDir !== 0) {
          isWalking = true;
          const nextX = player.position.x + Math.sin(player.rotation.y) * moveSpeed * forwardDir * dt;
          const nextZ = player.position.z + Math.cos(player.rotation.y) * moveSpeed * forwardDir * dt;
          if (!isBlocked(nextX, nextZ)) {
            player.position.x = nextX;
            player.position.z = nextZ;
          }
        }

        // 走到電玩店門口 2 公尺內顯示「按 E 開門」
        const distToDoor = player.position.distanceTo(doorFrontPos);
        promptEl.style.display = distToDoor <= 2.0 ? "block" : "none";

        // 門慢慢關合
        doorAngle += (0 - doorAngle) * 5 * dt;
      } else if (mode === "entering") {
        // 門旋轉打開，主角向前走進電玩店
        modeTimer += dt;
        doorAngle += (-Math.PI * 0.62 - doorAngle) * 8 * dt;
        isWalking = true;
        player.position.z -= 2.4 * dt;

        if (modeTimer >= 0.85) {
          mode = "playing";
          gameFrameEl.src = "game/index.html";
          gameFrameEl.style.display = "block";
          focusGameFrame();
        }
      } else if (mode === "exiting") {
        // 闖關完成後，主角從電玩店門跑出來
        modeTimer += dt;
        isWalking = true;
        player.position.z += 4.6 * dt;

        if (modeTimer >= 0.9) {
          mode = "normal";
        }
      }

      // 更新門的旋轉角度
      doorPivot.rotation.y = doorAngle;

      // 走路時手腳擺動；停下時慢慢回到站立姿勢
      if (isWalking) {
        walkCycle += dt * 10;
        const swing = Math.sin(walkCycle) * 0.65;
        leftArm.rotation.x = swing;
        rightArm.rotation.x = -swing;
        leftLeg.rotation.x = -swing;
        rightLeg.rotation.x = swing;
      } else {
        leftArm.rotation.x *= 0.8;
        rightArm.rotation.x *= 0.8;
        leftLeg.rotation.x *= 0.8;
        rightLeg.rotation.x *= 0.8;
      }

      // 小鳥輕微上下飛動
      bird.position.y = 2.75 + Math.sin(performance.now() * 0.005) * 0.18;

      // 相機跟隨在主角後上方
      const backX = -Math.sin(player.rotation.y) * 7.5;
      const backZ = -Math.cos(player.rotation.y) * 7.5;
      const targetCamPos = new THREE.Vector3(
        player.position.x + backX,
        player.position.y + 4.8,
        player.position.z + backZ
      );
      camera.position.lerp(targetCamPos, 0.12);
      camera.lookAt(player.position.x, player.position.y + 1.8, player.position.z);

      renderer.render(scene, camera);
    }

    // 視窗大小改變時更新相機比例與渲染器尺寸
    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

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

> 完成 1 / 8 項（打包時間：2026/12/17 16:07:06）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [ ] 驗收條件全部通過（0 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*

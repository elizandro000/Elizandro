<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Runner 3D - No Coin</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
    }

    body {
      overflow: hidden;
      background: #0d1117;
      font-family: system-ui, -apple-system, sans-serif;
      touch-action: none;
    }

    canvas {
      display: block;
      width: 100vw;
      height: 100vh;
    }

    #hud {
      position: fixed;
      top: 12px;
      left: 0;
      right: 0;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      padding: 0 16px;
      pointer-events: none;
      z-index: 10;
    }

    .panel {
      background: rgba(10, 14, 23, 0.78);
      border: 2px solid rgba(255, 255, 255, 0.18);
      border-radius: 14px;
      padding: 8px 14px;
      color: #fff;
      text-align: center;
      backdrop-filter: blur(6px);
    }

    .label {
      font-size: 11px;
      letter-spacing: 1px;
      text-transform: uppercase;
      color: #9fb3c8;
      font-weight: 700;
    }

    #timer {
      font-size: 26px;
      font-weight: 800;
      font-variant-numeric: tabular-nums;
      color: #00e5ff;
    }

    #timer.paused {
      color: #ffd000;
    }

    #pauseBadge {
      font-size: 11px;
      font-weight: 700;
      color: #ffd000;
      min-height: 14px;
    }

    #coins {
      font-size: 22px;
      font-weight: 800;
      color: #ffd000;
    }

    #overlay {
      position: fixed;
      inset: 0;
      background: rgba(8, 12, 20, 0.85);
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      color: #fff;
      text-align: center;
      padding: 24px;
      z-index: 20;
    }

    #overlay h1 {
      font-size: 32px;
      margin-bottom: 10px;
      color: #00e5ff;
    }

    #overlay p {
      font-size: 15px;
      color: #d0d7de;
      max-width: 320px;
      margin-bottom: 20px;
      line-height: 1.4;
    }

    #finalStats {
      margin-bottom: 18px;
      font-size: 18px;
      font-weight: 700;
      color: #ffd000;
    }

    #startBtn {
      background: #00e5ff;
      color: #08121a;
      border: none;
      border-radius: 12px;
      padding: 14px 32px;
      font-size: 18px;
      font-weight: 800;
      cursor: pointer;
    }

    #controls {
      position: fixed;
      bottom: 18px;
      left: 0;
      right: 0;
      display: flex;
      justify-content: center;
      gap: 10px;
      padding: 0 12px;
      z-index: 15;
    }

    .ctrl-btn {
      width: 58px;
      height: 58px;
      border-radius: 14px;
      border: 2px solid rgba(255, 255, 255, 0.25);
      background: rgba(15, 23, 42, 0.65);
      color: #fff;
      font-size: 22px;
      font-weight: 700;
      cursor: pointer;
      backdrop-filter: blur(4px);
    }

    .ctrl-btn:active {
      background: rgba(0, 229, 255, 0.45);
    }
  </style>
</head>
<body>
  <div id="hud">
    <div class="panel">
      <div class="label">NO COIN</div>
      <div id="timer">00:00.0</div>
      <div id="pauseBadge"></div>
    </div>
    <div class="panel">
      <div class="label">Moedas</div>
      <div id="coins">0</div>
    </div>
  </div>

  <div id="overlay">
    <h1 id="overlayTitle">Runner 3D</h1>
    <p id="overlayDesc">Desliza o dedo ou usa os botões para desviar dos obstáculos. Cada moeda congela o cronómetro <b>NO COIN</b> durante 2 segundos!</p>
    <div id="finalStats"></div>
    <button id="startBtn">JOGAR</button>
  </div>

  <div id="controls">
    <button class="ctrl-btn" id="btnLeft" aria-label="Esquerda">◀</button>
    <button class="ctrl-btn" id="btnJump" aria-label="Saltar">▲</button>
    <button class="ctrl-btn" id="btnSlide" aria-label="Deslizar">▼</button>
    <button class="ctrl-btn" id="btnRight" aria-label="Direita">▶</button>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>
  <script>
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x101828);
    scene.fog = new THREE.Fog(0x101828, 18, 70);

    const camera = new THREE.PerspectiveCamera(65, window.innerWidth / window.innerHeight, 0.1, 100);
    camera.position.set(0, 4.8, 7.5);
    camera.lookAt(0, 1.2, -5);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    document.body.appendChild(renderer.domElement);

    const hemiLight = new THREE.HemisphereLight(0xffffff, 0x223355, 1.1);
    scene.add(hemiLight);
    const dirLight = new THREE.DirectionalLight(0xffffff, 0.9);
    dirLight.position.set(5, 12, 8);
    scene.add(dirLight);

    const lanes = [-2.4, 0, 2.4];
    const roadGeo = new THREE.PlaneGeometry(8.5, 120);
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x1e293b });
    const road = new THREE.Mesh(roadGeo, roadMat);
    road.rotation.x = -Math.PI / 2;
    road.position.z = -45;
    scene.add(road);

    const lineMat = new THREE.MeshBasicMaterial({ color: 0x38bdf8 });
    [-1.2, 1.2].forEach((x) => {
      const line = new THREE.Mesh(new THREE.PlaneGeometry(0.12, 120), lineMat);
      line.rotation.x = -Math.PI / 2;
      line.position.set(x, 0.02, -45);
      scene.add(line);
    });

    const playerGeo = new THREE.BoxGeometry(1.0, 1.8, 1.0);
    const playerMat = new THREE.MeshStandardMaterial({ color: 0x00e5ff });
    const player = new THREE.Mesh(playerGeo, playerMat);
    player.position.set(0, 0.9, 0);
    scene.add(player);

    let running = false;
    let laneIndex = 1;
    let targetX = lanes[laneIndex];
    let velY = 0;
    let isJumping = false;
    let slideTimer = 0;
    let speed = 18;
    let spawnTimer = 0;
    let coinSpawnTimer = 0;

    let noCoinTime = 0;
    let pauseUntil = 0;
    let coinsCollected = 0;
    let lastTime = performance.now();

    const obstacles = [];
    const coins = [];

    const timerEl = document.getElementById('timer');
    const pauseBadgeEl = document.getElementById('pauseBadge');
    const coinsEl = document.getElementById('coins');
    const overlay = document.getElementById('overlay');
    const overlayTitle = document.getElementById('overlayTitle');
    const overlayDesc = document.getElementById('overlayDesc');
    const finalStats = document.getElementById('finalStats');
    const startBtn = document.getElementById('startBtn');

    function formatTime(sec) {
      const m = Math.floor(sec / 60).toString().padStart(2, '0');
      const s = (sec % 60).toFixed(1).padStart(4, '0');
      return `${m}:${s}`;
    }

    function moveLeft() {
      if (!running) return;
      laneIndex = Math.max(0, laneIndex - 1);
      targetX = lanes[laneIndex];
    }

    function moveRight() {
      if (!running) return;
      laneIndex = Math.min(2, laneIndex + 1);
      targetX = lanes[laneIndex];
    }

    function jump() {
      if (!running || isJumping) return;
      slideTimer = 0;
      isJumping = true;
      velY = 12.5;
    }

    function slide() {
      if (!running) return;
      if (isJumping) velY = -14;
      slideTimer = 0.55;
    }

    function spawnObstacle() {
      const lane = Math.floor(Math.random() * 3);
      const isHigh = Math.random() < 0.35;

      let mesh;
      if (isHigh) {
        mesh = new THREE.Mesh(
          new THREE.BoxGeometry(1.8, 1.1, 0.7),
          new THREE.MeshStandardMaterial({ color: 0xf97316 })
        );
        mesh.position.set(lanes[lane], 1.75, -58);
      } else {
        mesh = new THREE.Mesh(
          new THREE.BoxGeometry(1.7, 1.1, 0.9),
          new THREE.MeshStandardMaterial({ color: 0xef4444 })
        );
        mesh.position.set(lanes[lane], 0.55, -58);
      }

      scene.add(mesh);
      obstacles.push(mesh);
    }

    function spawnCoin() {
      const lane = Math.floor(Math.random() * 3);
      const coin = new THREE.Mesh(
        new THREE.CylinderGeometry(0.42, 0.42, 0.14, 16),
        new THREE.MeshStandardMaterial({ color: 0xffd000, emissive: 0x664d00 })
      );
      coin.rotation.x = Math.PI / 2;
      coin.position.set(lanes[lane], 1.0, -58);
      scene.add(coin);
      coins.push(coin);
    }

    function clearEntities() {
      obstacles.forEach((o) => scene.remove(o));
      coins.forEach((c) => scene.remove(c));
      obstacles.length = 0;
      coins.length = 0;
    }

    function startGame() {
      clearEntities();
      running = true;
      laneIndex = 1;
      targetX = lanes[laneIndex];
      player.position.set(0, 0.9, 0);
      player.scale.set(1, 1, 1);
      velY = 0;
      isJumping = false;
      slideTimer = 0;
      speed = 18;
      spawnTimer = 0.8;
      coinSpawnTimer = 0.5;
      noCoinTime = 0;
      pauseUntil = 0;
      coinsCollected = 0;
      coinsEl.textContent = '0';
      timerEl.textContent = '00:00.0';
      timerEl.classList.remove('paused');
      pauseBadgeEl.textContent = '';
      overlay.style.display = 'none';
      lastTime = performance.now();
    }

    function gameOver() {
      running = false;
      overlayTitle.textContent = 'Fim do Jogo!';
      overlayDesc.textContent = 'Bateste num obstáculo. Queres tentar novamente?';
      finalStats.textContent = `Tempo NO COIN: ${formatTime(noCoinTime)} | Moedas: ${coinsCollected}`;
      startBtn.textContent = 'JOGAR NOVAMENTE';
      overlay.style.display = 'flex';
    }

    startBtn.addEventListener('click', startGame);
    document.getElementById('btnLeft').addEventListener('click', moveLeft);
    document.getElementById('btnRight').addEventListener('click', moveRight);
    document.getElementById('btnJump').addEventListener('click', jump);
    document.getElementById('btnSlide').addEventListener('click', slide);

    window.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') moveLeft();
      if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') moveRight();
      if (e.key === 'ArrowUp' || e.key === 'w' || e.key === 'W' || e.key === ' ') jump();
      if (e.key === 'ArrowDown' || e.key === 's' || e.key === 'S') slide();
    });

    let touchStartX = 0;
    let touchStartY = 0;
    window.addEventListener('touchstart', (e) => {
      if (e.target.closest('button')) return;
      touchStartX = e.changedTouches[0].clientX;
      touchStartY = e.changedTouches[0].clientY;
    }, { passive: true });

    window.addEventListener('touchend', (e) => {
      if (e.target.closest('button')) return;
      const dx = e.changedTouches[0].clientX - touchStartX;
      const dy = e.changedTouches[0].clientY - touchStartY;
      if (Math.abs(dx) < 25 && Math.abs(dy) < 25) return;
      if (Math.abs(dx) > Math.abs(dy)) {
        if (dx > 0) moveRight(); else moveLeft();
      } else {
        if (dy < 0) jump(); else slide();
      }
    }, { passive: true });

    function loop(now) {
      requestAnimationFrame(loop);
      const dt = Math.min((now - lastTime) / 1000, 0.05);
      lastTime = now;

      if (running) {
        speed = Math.min(34, speed + dt * 0.35);

        if (now < pauseUntil) {
          timerEl.classList.add('paused');
          pauseBadgeEl.textContent = 'PAUSADO (2s)';
        } else {
          timerEl.classList.remove('paused');
          pauseBadgeEl.textContent = '';
          noCoinTime += dt;
        }
        timerEl.textContent = formatTime(noCoinTime);

        player.position.x += (targetX - player.position.x) * Math.min(1, dt * 14);

        if (isJumping) {
          player.position.y += velY * dt;
          velY -= 32 * dt;
          if (player.position.y <= 0.9) {
            player.position.y = 0.9;
            velY = 0;
            isJumping = false;
          }
        }

        if (slideTimer > 0) {
          slideTimer -= dt;
          player.scale.y = 0.45;
          if (!isJumping) player.position.y = 0.45;
        } else {
          player.scale.y = 1.0;
          if (!isJumping) player.position.y = 0.9;
        }

        spawnTimer -= dt;
        if (spawnTimer <= 0) {
          spawnObstacle();
          spawnTimer = Math.max(0.55, 1.35 - speed * 0.02);
        }

        coinSpawnTimer -= dt;
        if (coinSpawnTimer <= 0) {
          spawnCoin();
          coinSpawnTimer = 0.75 + Math.random() * 0.6;
        }

        const pBox = new THREE.Box3().setFromObject(player);
        for (let i = obstacles.length - 1; i >= 0; i--) {
          const obs = obstacles[i];
          obs.position.z += speed * dt;
          const oBox = new THREE.Box3().setFromObject(obs);
          if (pBox.intersectsBox(oBox)) {
            gameOver();
            break;
          }
          if (obs.position.z > 10) {
            scene.remove(obs);
            obstacles.splice(i, 1);
          }
        }

        for (let i = coins.length - 1; i >= 0; i--) {
          const coin = coins[i];
          coin.position.z += speed * dt;
          coin.rotation.z += dt * 4;
          const cBox = new THREE.Box3().setFromObject(coin);
          if (pBox.intersectsBox(cBox)) {
            coinsCollected += 1;
            coinsEl.textContent = coinsCollected;
            pauseUntil = performance.now() + 2000;
            scene.remove(coin);
            coins.splice(i, 1);
            continue;
          }
          if (coin.position.z > 10) {
            scene.remove(coin);
            coins.splice(i, 1);
          }
        }
      }

      renderer.render(scene, camera);
    }

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    requestAnimationFrame(loop);
  </script>
</body>
</html>

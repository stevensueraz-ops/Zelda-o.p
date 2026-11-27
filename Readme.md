<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  
  <!-- TÍTULO DE LA PÁGINA Y CONFIGURACIÓN DE APP -->
  <title>Zelda Legends of universer</title>
  <meta name="application-name" content="Zelda Legends of universer">
  <meta name="apple-mobile-web-app-title" content="Zelda Legends of universer">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="mobile-web-app-capable" content="yes">
  <meta name="theme-color" content="#1b5e20">

  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://w3.org' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🛡️</text></svg>">
  <link rel="manifest" id="app-manifest">

  <!-- MOTOR 3D THREE.JS -->
  <script src="https://cloudflare.com"></script>

  <style>
    body {
      margin: 0;
      overflow: hidden;
      background-color: #0d1117;
      font-family: 'Courier New', Courier, monospace;
      color: white;
      user-select: none;
    }
    #hud {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      padding: 12px 20px;
      box-sizing: border-box;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: linear-gradient(to bottom, rgba(0,0,0,0.85), transparent);
      pointer-events: none;
      z-index: 10;
    }
    .title-box { text-align: center; }
    h1 {
      margin: 0;
      font-size: 20px;
      color: #ffd700;
      text-shadow: 2px 2px 0px #b71c1c;
      letter-spacing: 1px;
    }
    .controls {
      font-size: 12px;
      color: #a5d6a7;
      margin-top: 3px;
    }
    .stats {
      font-size: 18px;
      font-weight: bold;
    }
    #mission {
      position: absolute;
      bottom: 18px;
      width: 100%;
      text-align: center;
      font-size: 15px;
      font-weight: bold;
      color: #ffd700;
      text-shadow: 2px 2px 4px black;
      pointer-events: none;
      z-index: 10;
    }
  </style>
</head>
<body>

  <!-- ETIQUETA SEMÁNTICA MODEL 3D -->
  <model id="zelda-3d-world" data-engine="Three.js WebGL">
    <div id="hud">
      <div class="stats" id="hp-display">❤️❤️❤️❤️❤️</div>
      <div class="title-box">
        <h1>⚔️ ZELDA LEGENDS OF UNIVERSER 3D 🔺</h1>
        <div class="controls"><b>Flechas / WASD</b>: Mover | <b>Espacio</b>: Espada Maestra + Luz de Navi 🧚‍♂️</div>
      </div>
      <div class="stats" style="color:#ffd700;" id="rupee-display">💎 Rupias: 0</div>
    </div>
    <div id="mission">👹 ¡Derrota a Ganondorf para rescatar a 👸 Zelda y al 👑 Rey Rhoam!</div>
  </model>

  <script>
    // Manifest de App
    const manifest = {
      name: "Zelda Legends of universer",
      short_name: "Zelda 3D",
      start_url: ".",
      display: "standalone",
      background_color: "#0d1117",
      theme_color: "#1b5e20"
    };
    const blob = new Blob([JSON.stringify(manifest)], {type: 'application/json'});
    document.getElementById('app-manifest').setAttribute('href', URL.createObjectURL(blob));

    // --- ESCENA, CÁMARA Y RENDERIZADOR 3D ---
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb);
    scene.fog = new THREE.Fog(0x87ceeb, 25, 65);

    const camera = new THREE.PerspectiveCamera(55, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.set(0, 14, 18);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.shadowMap.enabled = true;
    document.getElementById("zelda-3d-world").appendChild(renderer.domElement);

    // --- ILUMINACIÓN 3D ---
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
    scene.add(ambientLight);

    const sunLight = new THREE.DirectionalLight(0xfff9c4, 0.9);
    sunLight.position.set(15, 25, 15);
    sunLight.castShadow = true;
    scene.add(sunLight);

    // --- FUNCIÓN PARA CREAR ETIQUETAS EMOJI + NOMBRE EN 3D ---
    function createEmojiBadge(emojiText, labelText, bgColor = "rgba(0,0,0,0.65)") {
      const canvas = document.createElement("canvas");
      canvas.width = 256;
      canvas.height = 96;
      const ctx = canvas.getContext("2d");

      // Fondo redondeado semitransparente
      ctx.fillStyle = bgColor;
      ctx.beginPath();
      ctx.roundRect(18, 12, 220, 72, 20);
      ctx.fill();
      ctx.strokeStyle = "#ffd700";
      ctx.lineWidth = 3;
      ctx.stroke();

      // Emoji grande
      ctx.font = "36px Arial";
      ctx.textAlign = "center";
      ctx.fillText(emojiText, 128, 48);

      // Nombre debajo
      ctx.fillStyle = "#ffffff";
      ctx.font = "bold 18px Courier New";
      ctx.fillText(labelText, 128, 74);

      const texture = new THREE.CanvasTexture(canvas);
      const spriteMat = new THREE.SpriteMaterial({ map: texture, transparent: true });
      const sprite = new THREE.Sprite(spriteMat);
      sprite.scale.set(2.4, 0.9, 1);
      return sprite;
    }

    // --- TERRENO DE HYRULE ---
    const ground = new THREE.Mesh(
      new THREE.BoxGeometry(36, 1, 28),
      new THREE.MeshStandardMaterial({ color: 0x558b2f })
    );
    ground.position.y = -0.5;
    ground.receiveShadow = true;
    scene.add(ground);

    // Santuario Dorado
    const sanctuary = new THREE.Mesh(
      new THREE.CylinderGeometry(3.5, 3.8, 0.3, 6),
      new THREE.MeshStandardMaterial({ color: 0xffd700, metalness: 0.5, roughness: 0.3 })
    );
    sanctuary.position.set(0, 0.15, -10);
    sanctuary.receiveShadow = true;
    scene.add(sanctuary);

    // Trifuerza 3D
    const triforce = new THREE.Mesh(
      new THREE.ConeGeometry(1.2, 1.8, 3),
      new THREE.MeshStandardMaterial({ color: 0xffea00, emissive: 0xffa000, emissiveIntensity: 0.5 })
    );
    triforce.position.set(0, 4.6, -10);
    scene.add(triforce);

    // --- CONSTRUCTORES DE PERSONAJES CON DETALLES Y EMOJIS ---

    // 1. 🧝‍♂️ LINK (Túnica, cinturón dorado, botas, cabello rubio, gorro, Escudo Hyliano y Espada Maestra)
    function createLink3D() {
      const group = new THREE.Group();

      // Botas cafés
      const bootMat = new THREE.MeshStandardMaterial({ color: 0x4e342e });
      const bootL = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.3, 0.35), bootMat);
      bootL.position.set(-0.2, 0.15, 0.05);
      const bootR = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.3, 0.35), bootMat);
      bootR.position.set(0.2, 0.15, 0.05);

      // Túnica Verde
      const body = new THREE.Mesh(
        new THREE.CylinderGeometry(0.42, 0.52, 0.95, 10),
        new THREE.MeshStandardMaterial({ color: 0x2e7d32 })
      );
      body.position.y = 0.75;
      body.castShadow = true;

      // Cinturón y hebilla dorada
      const belt = new THREE.Mesh(
        new THREE.CylinderGeometry(0.49, 0.51, 0.14, 10),
        new THREE.MeshStandardMaterial({ color: 0x3e2723 })
      );
      belt.position.y = 0.6;
      const buckle = new THREE.Mesh(
        new THREE.BoxGeometry(0.22, 0.18, 0.1),
        new THREE.MeshStandardMaterial({ color: 0xffd700, metalness: 0.7 })
      );
      buckle.position.set(0, 0.6, 0.48);

      // Cabeza y ojos
      const head = new THREE.Mesh(
        new THREE.SphereGeometry(0.4, 12, 12),
        new THREE.MeshStandardMaterial({ color: 0xffcc80 })
      );
      head.position.y = 1.52;

      const eyeMat = new THREE.MeshBasicMaterial({ color: 0x1a237e });
      const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.05, 6, 6), eyeMat);
      eyeL.position.set(-0.14, 1.54, 0.36);
      const eyeR = new THREE.Mesh(new THREE.SphereGeometry(0.05, 6, 6), eyeMat);
      eyeR.position.set(0.14, 1.54, 0.36);

      // Cabello rubio
      const hair = new THREE.Mesh(
        new THREE.BoxGeometry(0.84, 0.25, 0.65),
        new THREE.MeshStandardMaterial({ color: 0xfdd835 })
      );
      hair.position.set(0, 1.72, -0.05);

      // Gorro Verde Clásico
      const hat = new THREE.Mesh(
        new THREE.ConeGeometry(0.44, 0.95, 10),
        new THREE.MeshStandardMaterial({ color: 0x1b5e20 })
      );
      hat.position.set(0, 2.02, -0.18);
      hat.rotation.x = -0.42;

      // Escudo Hyliano detallado (Borde plateado, centro azul, Trifuerza)
      const shieldGroup = new THREE.Group();
      shieldGroup.position.set(-0.56, 0.88, 0.15);
      const shieldRim = new THREE.Mesh(
        new THREE.BoxGeometry(0.14, 0.88, 0.66),
        new THREE.MeshStandardMaterial({ color: 0xcfd8dc, metalness: 0.6 })
      );
      const shieldCore = new THREE.Mesh(
        new THREE.BoxGeometry(0.16, 0.74, 0.52),
        new THREE.MeshStandardMaterial({ color: 0x1565c0 })
      );
      const shieldTri = new THREE.Mesh(
        new THREE.ConeGeometry(0.14, 0.2, 3),
        new THREE.MeshStandardMaterial({ color: 0xffd700 })
      );
      shieldTri.rotation.z = Math.PI / 2;
      shieldTri.position.x = -0.08;
      shieldGroup.add(shieldRim, shieldCore, shieldTri);

      // Espada Maestra (Master Sword)
      const swordPivot = new THREE.Group();
      swordPivot.position.set(0.56, 0.88, 0);
      const blade = new THREE.Mesh(
        new THREE.BoxGeometry(0.08, 0.16, 1.45),
        new THREE.MeshStandardMaterial({ color: 0xe0f7fa, emissive: 0x00e5ff, emissiveIntensity: 0.35 })
      );
      blade.position.z = 0.75;
      const hilt = new THREE.Mesh(
        new THREE.BoxGeometry(0.45, 0.16, 0.16),
        new THREE.MeshStandardMaterial({ color: 0x3949ab })
      );
      swordPivot.add(blade, hilt);

      // Etiqueta Emoji
      const badge = createEmojiBadge("🧝‍♂️🗡️", "LINK", "rgba(27, 94, 32, 0.8)");
      badge.position.y = 3.0;

      group.add(bootL, bootR, body, belt, buckle, head, eyeL, eyeR, hair, hat, shieldGroup, swordPivot, badge);
      group.userData = { swordPivot };
      return group;
    }

    // 2. 🧚‍♂️ NAVI (Esfera brillante, luz azul, 4 alitas y etiqueta)
    function createNavi3D() {
      const group = new THREE.Group();
      const core = new THREE.Mesh(

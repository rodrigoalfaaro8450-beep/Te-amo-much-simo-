He preparado todo listo para que los archivos estén organizados en una carpeta llamada `FloresMagicasGirasoles`. Dentro de esa carpeta debes crear los tres archivos:

**Carpeta:** FloresMagicasGirasoles/
- index.html
- style.css
- script.js

El contenido de cada archivo es el siguiente:

---

**index.html**
```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Flores Mágicas Espirales</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<h1>💛 Te Amo 💛</h1>
<h2>Feliz 21 de septiembre mi Amoii hermosa, Te amo muchisimo 💖</h2>
<button id="giftBtn">Ver regalo</button>

<script src="script.js"></script>
</body>
</html>
```

---

**style.css**
```css
body {
  margin: 0;
  height: 100vh;
  background: #111;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  font-family: 'Comic Sans MS', cursive, sans-serif;
  perspective: 1000px;
}

h1 { font-size: 2.5rem; margin: 10px 0; text-align: center; color: #FFD700; }
h2 { font-size: 1.5rem; margin: 5px 0 20px; text-align: center; color: #FFF176; }

button {
  background: #FFD700;
  color: #111;
  padding: 12px 25px;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  font-size: 1rem;
  transition: transform 0.2s ease;
  z-index: 2;
}
button:hover { transform: scale(1.1); }

.flower {
  position: absolute;
  top: -100px;
  pointer-events: none;
  will-change: transform;
}

.flower svg {
  filter: drop-shadow(0 0 10px rgba(255,255,200,0.9));
}
```

---

**script.js**
```javascript
const btn = document.getElementById('giftBtn');
let raining = false;

btn.addEventListener('click', () => {
  if (!raining) {
    raining = true;
    setInterval(createFlower, 250);
  }
});

function createFlower() {
  const flower = document.createElement('div');
  flower.classList.add('flower');

  const colors = ["#FFD700","#FFEA00","#FFF176","#FBC02D","#FDD835","#FFB74D","#FF8A65","#FF5252"];
  const petalColor = colors[Math.floor(Math.random() * colors.length)];

  const size = Math.random() * 40 + 30;
  flower.style.width = size + "px";
  flower.style.height = size + "px";
  flower.style.left = Math.random() * 100 + "vw";

  flower.innerHTML = `
    <svg viewBox="0 0 64 64" xmlns="http://www.w3.org/2000/svg">
      <!-- Centro del girasol -->
      <circle cx="32" cy="32" r="8" fill="#8B4513"/>
      <!-- Pétalos del girasol -->
      <g fill="${petalColor}">
        <ellipse cx="32" cy="4" rx="6" ry="12"/>
        <ellipse cx="32" cy="60" rx="6" ry="12"/>
        <ellipse cx="4" cy="32" rx="12" ry="6"/>
        <ellipse cx="60" cy="32" rx="12" ry="6"/>
        <ellipse cx="12" cy="12" rx="6" ry="12" transform="rotate(-45 12 12)"/>
        <ellipse cx="52" cy="12" rx="6" ry="12" transform="rotate(45 52 12)"/>
        <ellipse cx="12" cy="52" rx="6" ry="12" transform="rotate(45 12 52)"/>
        <ellipse cx="52" cy="52" rx="6" ry="12" transform="rotate(-45 52 52)"/>
      </g>
    </svg>
  `;

  document.body.appendChild(flower);

  const amplitudeX = Math.random() * 60; 
  const frequencyX = Math.random() * 2 + 1;
  const rotationSpeed = Math.random() * 200 + 100;
  const spiral = Math.random() * 2 + 1;
  const tilt = Math.random() * 30 - 15;

  const start = Date.now();

  const anim = setInterval(() => {
    const t = (Date.now() - start) / 1000;
    const x = amplitudeX * Math.sin(frequencyX * t + t*spiral);
    const y = t * 80 + 20 * Math.sin(t*3); // caída con flotación
    const rotateY = t * rotationSpeed;
    const rotateX = tilt;
    const scale = 0.8 + 0.4 * Math.sin(t*3);
    flower.style.transform = `
      translate(${x}px, ${y}px)
      rotateX(${rotateX}deg)
      rotateY(${rotateY}deg)
      scale(${scale})
    `;
    flower.style.opacity = 1 - t/8;
  }, 20);

  setTimeout(() => {
    clearInterval(anim);
    flower.remove();
  }, 9000 + Math.random()*2000);
}
```

---

Solo debes guardar estos tres archivos dentro de la carpeta `FloresMagicasGirasoles` y abrir `index.html` en tu navegador para ver tu regalo de girasoles animados con tu mensaje especial.


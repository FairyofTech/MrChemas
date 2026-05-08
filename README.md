# Mr. Chemas — Guía de Despliegue

## Estructura del proyecto

```
mr-chemas/
├── index.html        ← Página principal
├── robots.txt        ← Instrucciones para buscadores
├── CNAME             ← Para GitHub Pages (si aplica)
├── css/
│   └── styles.css    ← Todos los estilos
├── js/
│   └── main.js       ← JavaScript (WhatsApp, animaciones)
└── img/
    └── logo.png      ← Logo de Mr. Chemas
    └── camisa-1.jpg  ← (agregar tus fotos aquí)
    └── camisa-2.jpg
    └── ...
```

---

## ¿Necesitás el CNAME?

**SÍ** si usás **GitHub Pages** con un dominio personalizado (ej: mrchemas.com).

El archivo `CNAME` ya está creado con el contenido:
```
mrchemas.com
```

**NO** necesitás el CNAME si usás:
- Hosting compartido (cPanel, SiteGround, GoDaddy, etc.)
- Netlify con dominio personalizado (Netlify lo maneja por su interfaz)
- Vercel (igual, lo maneja en el dashboard)

---

## ¿Necesitás el robots.txt?

**SÍ, siempre.** Ya está incluido. Solo actualizá la URL del Sitemap cuando tengas el dominio definitivo.

```
Sitemap: https://mrchemas.com/sitemap.xml
```

---

## Cómo agregar fotos de camisas

1. Guardá las imágenes en la carpeta `img/` (ej: `img/camisa-real-madrid.jpg`)
2. En el `index.html`, dentro de cada `.jersey-img`, **borrá** el bloque `<div class="jersey-img-placeholder">` y **agregá**:

```html
<img src="img/camisa-real-madrid.jpg" alt="Camisa Real Madrid 2025" loading="lazy" />
```

Recomendación: imágenes en formato `.webp` o `.jpg`, tamaño máximo 800×600 px.

---

## Deployment en GitHub Pages

1. Subí todos los archivos al repositorio
2. Ve a Settings → Pages → Source: branch `main`, carpeta `/root`
3. En el campo "Custom domain" escribí `mrchemas.com`
4. El archivo `CNAME` se creará automáticamente (o usá el que ya incluimos)
5. En tu registrador de dominio, apuntá los registros DNS:
   - Tipo A → `185.199.108.153`
   - Tipo A → `185.199.109.153`
   - Tipo A → `185.199.110.153`
   - Tipo A → `185.199.111.153`

---

## Deployment en Netlify

1. Arrastrá la carpeta del proyecto a app.netlify.com
2. En Site Settings → Domain Management → Add custom domain
3. Seguí las instrucciones de DNS de Netlify
4. (No necesitás el archivo CNAME en Netlify)

---

## Cambiar el número de WhatsApp

Abrí `js/main.js` y cambiá esta línea:

```js
const WA_NUMBER = '50660141920'; // 506 = código de Costa Rica
```

---

Creado por [Fairy of Tech](https://fairyoftech.com) ✨

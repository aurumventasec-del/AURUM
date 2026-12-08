# AURUM | Calidad que vale oro — Tienda Online

Tienda online SPA con catálogo por categorías, **galería de hasta 3 fotos por producto**, **selector de colores/variantes**, **cupones de descuento en el carrito**, Combos VIP, confirmación por WhatsApp, vista previa **Open Graph** y panel privado sincronizado con Firebase.

## Cómo publicar tu tienda en internet (gratis)

### Opción 1: Netlify Drop (la más rápida — 10 segundos, sin comandos)
1. Abre **https://app.netlify.com/drop** en tu navegador.
2. Arrastra la carpeta completa **`aurum-tienda`** de tu Escritorio y suéltala en la página.
3. En segundos recibirás tu enlace público (ej. `https://aurum-ventas.netlify.app`) listo para poner en Instagram, TikTok, Facebook y WhatsApp.
   - Si creas una cuenta gratuita en Netlify, puedes personalizar el nombre del enlace.

### Opción 2: Firebase Hosting (tu enlace `https://aurum-tienda.web.app`)
Ya tienes listos los archivos `firebase.json` y `.firebaserc` configurados con tu proyecto **`aurum-tienda`**.
1. Instala Node.js (si no lo tienes) y luego ejecuta una sola vez:
   ```bash
   npm install -g firebase-tools
   firebase login
   ```
2. Entra a la carpeta `aurum-tienda` y ejecuta:
   ```bash
   firebase deploy --only hosting
   ```
3. Tu tienda quedará publicada en **`https://aurum-tienda.web.app`** con vista previa bonita (`og-preview.png`) al compartir el enlace por WhatsApp, Facebook o Instagram.

## Cupones incluidos por defecto
Puedes editarlos, pausarlos o crear nuevos desde **Acceso Privado (PIN `2529`) → pestaña Cupones**:
- `AURUM10` — 10% de descuento
- `TIKTOK5` — 5% OFF seguidores TikTok
- `IG5` — 5% OFF comunidad Instagram
- `BIENVENIDO` — $2.00 OFF (compra mínima $10)

## Galería de fotos y colores
- Desde **Acceso Privado → Catálogo → Editar**, puedes subir hasta **3 fotos reales** por producto (se optimizan automáticamente) y escribir colores o variantes separados por coma (ej. `Negro, Azul, Blanco`).
- El **Parlante especial para almohadas** (`Negro, Azul`) y el **Power Bank 20000mAh Futurem** (`Negro, Blanco`) ya vienen preconfigurados como ejemplo.

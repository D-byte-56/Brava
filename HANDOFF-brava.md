# Handoff: sitio Brava (pollo buffalo)

## Contexto
- Will arma sitios para negocios. Brava es una marca de EJEMPLO (pollo buffalo) para enseñar a prospectos.
- Todo el texto del sitio está en español NICARAGÜENSE (voseo CON tilde: pedí, elegí, vení, salí, sos, tocá, tené, empezás, sabés, aguantés; "mirala", "llevale" van sin tilde), con frases atrevidas (ej. "Es tan rica que tu mujer se pondrá celosa").
- La carpeta "Website Burger" es una copia fiel del sitio All Star Burgers: NO se usa ni su código, ni sus videos ni sus fotos. Brava se hizo desde cero.

## Dónde está todo
- Página publicada (artifact): https://claude.ai/artifact/Pub8wDPgRc8n8ZpRGtNi1Y  → leerla con la acción "read" antes de cambiarla y republicar a la misma URL.
- Copia local: C:\Users\khama\Downloads\Pechuga de Pollo Website\Pechuga de Pollo\images\sitio-brava\index.html (+ carpeta img\)
  - La copia local necesita encabezado completo (<!doctype html>, <meta charset="utf-8">, viewport); la versión publicada no lo lleva.
- Imágenes originales de ChatGPT: carpeta ...\Pechuga de Pollo\images\
- Video de la caída (CapCut, Seedance): ...\images\video-caida.mp4 — 720x1280, 24 fps, 5.09 s, tiene audio (quitarlo). Marca de agua "CapCut AI" arriba a la izquierda.
- Cuadros de referencia del video: cuadro-inicial-video.png y cuadro-final-video.png.

## Estructura del sitio (una sola página)
0. Telón de carga (.curtain, 17-oct-2026): pantalla carbón con BRAVA y salsa escurriendo (CSS puro). Se muestra solo la primera vez por sesión (sessionStorage "brava-telon"); html.loading lo activa, sube como telón (.up) cuando cargó todo y el video avisó con el evento "brava:video"; mínimo 1.8 s, máximo 5 s. Al subir, html.ready hace entrar el texto de la portada (animación rise). En la copia local el <body> empieza en el comentario <!-- body -->.
1. Barra superior (logo BRAVA, Menú, Picante, Ubicación, botón Pedir; se esconde al bajar).
2. Portada: foto de bandeja BRAVA (img/portada.webp), titular "Crujiente por fuera. Peligrosa por dentro."
3. Franja naranja que corre.
4. Escena de la caída (sección de 460vh con contenedor sticky): pechuga entra desde arriba girando, cae sobre la salsa, salpicado con canvas, 6 manchas (mancha1-4.webp) se estampan en la pantalla y escurren, la pantalla se oscurece y aparece "Es tan rica que tu mujer se pondrá celosa." palabra por palabra. Golpe en progreso 0.42; oscurecido 0.58–0.80; frase 0.76–0.99.
5. Menú (fondo durazno): La Brava, La Celosa, La Ex, Sin Culpa — todas con foto — y el especial "El Chorizaso" (tarjeta ancha a dos columnas, clase dish.wide, foto img/menu-chorizaso.webp; frase: "A toda brava le gusta su chorizaso."). Precios en córdobas (17-oct): La Brava C$190, La Celosa C$170, La Ex C$160, Sin Culpa C$240 (combo con bebida), El Chorizaso C$220.
6. Elige tu picante: 5 botones (Suave, Clásica, Brava, Diabla, Infierno) con barra y frase.
7. Acompañantes y bebidas (banda roja) con miniaturas: Papas Bravas, Aros sin Compromiso, Apio con Ranch, Limonada Apagafuegos, Malteada Arrepentida.
8. Postres (fondo durazno #ffd6b8, sección .sweets, 3 tarjetas): La Reconciliación (churros con cajeta), El Perdón (brownie con helado), La Última Tentación (cheesecake de fresa). Fotos: img/menu-reconciliacion.webp, menu-perdon.webp, menu-tentacion.webp (fondo quitado con rembg).
9. Pie: "Ven con hambre. Sal con antojo.", dirección/horario/redes "por definir".
- Colores: fondo carbón #1c0e08, salsa #ff5a1f, naranja texto sobre claro #b3330a, empanizado #f4b860, crema #fff3e3, durazno #ffe6d1.
- Tipografías: Big Shoulders Display (títulos) y Figtree (texto).

## Video en la escena de la caída (HECHO, 15-oct-2026)
- Archivo: sitio-brava\video\caida-scroll.mp4 (sin audio, fotograma clave en cada cuadro, 2.1 MB con CRF 30). También publicado en el artifact como video/caida-scroll.mp4.
- Cómo funciona: el video se descarga completo (fetch → blob) y su currentTime sigue el progreso de la escena. Constantes en el script: VID = { start:.05, end:.72, hitAt:2.5 }. El golpe queda en progreso ≈ .38; las manchas usan data-t RELATIVO al golpe (0 a .07); oscurecido .58–.80; frase .76–.99.
- Respaldo: si el video no carga (o mientras carga) se usa la animación anterior de pechuga + salsa (IMPACT = .42). La clase "has-video" en #pin activa el video.
- En celular (pantalla más alta que 3:4) el video cubre toda la pantalla; en escritorio se centra a toda altura con bordes fundidos (mask) hacia #110704.
- El titular "Ahora, mírala caer." ahora va al centro (entre la pechuga y la salsa del primer cuadro).
- Marca de agua "CapCut AI": sigue ahí, arriba a la izquierda. Si Will exporta sin marca, basta reemplazar el mp4 con el mismo comando ffmpeg:
  ffmpeg -i video-caida.mp4 -an -vf "scale=720:-2" -c:v libx264 -profile:v main -preset slow -tune film -g 1 -keyint_min 1 -crf 30 -pix_fmt yuv420p -movflags +faststart caida-scroll.mp4
- Probado en Chromium (390x844 y 1280x800). Falta probar en el celular real (iPhone/Android).

## Animaciones (17-oct-2026) — Will pidió animar CADA sección (esto manda sobre la preferencia general de "animación sobria")
- Al bajar: JS pone html.rv-on y data-rv en cada pieza; IntersectionObserver añade .in (una sola vez, threshold 0, rootMargin -10% abajo).
  Tipos: words (titulares palabra por palabra, se envuelven en span.w), up (eyebrow, párrafos, readout, datos del pie), card (menú: sube + la foto se achica a su tamaño), tilt (postres: suben girando), row (acompañantes: entran de la izquierda y la miniatura gira), pop (botones 1-5), meter (la barra se llena al entrar).
  Usan translate/scale/rotate sueltos para no chocar con el hover (que usa transform).
- Portada: parallax (la foto baja más lento con --py, el texto sube y se desvanece).
- Franja naranja: corre por JS; acelera con la velocidad del scroll y cambia de sentido si subís.
- Menú/postres: al pasar el mouse la tarjeta sube y la foto gira y crece; al tocar en celular, la foto crece.
- Picante: al tocar, pulso de brillo en la barra; texto entra de nuevo; niveles 4-5 sacuden el nombre; nivel 5 = destello rojo + temblor.
- Botonera flotante (div.dock con id "fab", celular Y computadora): "Pedí ahora", WhatsApp (verde, con anillo que late; número por definir) y "Volver arriba" (aparece al bajar 1.6 pantallas). Entra después de la portada y se esconde durante la escena de la caída. Tooltips al pasar el mouse.
- Todo se apaga con prefers-reduced-motion.
- Respaldo de antes de estas animaciones: no guardado en la carpeta (pedirlo si hace falta revertir).

## Ronda 2 de mejoras (17-oct-2026)
- Barra: enlaces Menú, Picante, Postres, Ubicación + "Pedir" (va a #pedir). En celular, botón hamburguesa (#burger) que abre una hoja (#sheet) con 6 enlaces que entran escalonados; se cierra con la X, con Esc o al tocar un enlace.
- Franja naranja: ya no tiene borde inferior; debajo cuelgan 8 gotas de salsa (.drips) que crecen al aparecer y se estiran lento.
- Picante: a la derecha (abajo del título en celular) la pechuga (.chick) se va poniendo roja según el nivel: capa .chick-sauce con la misma silueta (mask) y mix-blend-mode multiply; brillo y brasas (.ember, 2 por nivel); en nivel 5 tiembla.
- Sección nueva "Cómo pedir" (#pedir, fondo naranja #ff5a1f): Pasá por ella / Te la llevamos / Comé aquí + botón "Pedí por WhatsApp". Todo con "por definir".
- Pie: mapa ilustrado de muestra con pin pulsando ("Mapa por definir"), horario por días con —:—, botón WhatsApp; "Síguenos" → "Escribinos".
- Escena de la caída: botón "Sonido" (abajo a la izquierda, apagado por defecto). El splash se sintetiza con Web Audio (no hay archivo); suena al golpe (evento "brava:hit"). Recuerda la elección en localStorage "brava-sonido".
- Cursor de salsa (solo computadora con mouse): gota naranja, dorada sobre enlaces, y rastro de gotitas en un canvas (.trail).
- Metas: description, theme-color, og:title/description/image y favicon SVG (gota).
- Video re-codificado a CRF 30: 2.1 MB (antes 3.6 MB), misma calidad visible.

## Pendientes
- El Elote Atrevido se QUITÓ del sitio (Will lo pidió). Quedan 5 acompañantes/bebidas.
- Dirección, horario y enlaces de redes reales. (Precios ya puestos en córdobas; referencia: combo de comida rápida en Managua ≈ C$252.)
- Revisar en celular real la escena con video (fluidez del scroll, marca de agua).

## Preferencias de Will
- Conversar en español, explicaciones sencillas sin jerga.
- Todo prompt o texto para copiar en un bloque de código.
- Revisa en el teléfono: diseñar primero para móvil.
- No inventar reseñas ni cifras; placeholders marcados.
- Imágenes las genera él en ChatGPT; videos en CapCut (Seedance, ~100 créditos diarios).
- Después de 30 mensajes: crear un handoff y pedirle que abra un chat nuevo.

## Precios (córdobas, de ejemplo, "no muy caros")
- Menú: La Brava 190 · La Celosa 170 · La Ex 160 · Sin Culpa 240 · El Chorizaso 220
- Acompañantes: Papas Bravas 70 · Aros 80 · Apio con Ranch 50 · Limonada 45 · Malteada 95
- Postres: La Reconciliación 90 · El Perdón 110 · La Última Tentación 120
- Idioma: Will dice en cada sitio si va en inglés o español (ya no hay idioma por defecto).

## Arreglos (17-oct, tarde)
- Fotos de tarjetas (.dish-pic img) ahora van en un marco fijo absoluto (82% x 84%, object-fit: contain): una foto más cuadrada (El Perdón) empujaba el contenido y cortaba el precio.
- Animaciones: respaldo por si se baja muy rápido (todo lo que ya pasó o está en pantalla se muestra igual).
- Probado sin desbordes en 360, 390, 768, 1024, 1280, 1440 y 1700 px.

## 25-nov-2026
- Paquete completo para llevar a otra computadora: sitio-brava-completo.zip (index.html + img/ 21 fotos + video/ + LEEME.txt + este HANDOFF).
- La capa roja de la pechuga del picante ya no usa CSS mask (el navegador la bloquea al abrir con doble clic): ahora es una copia de la imagen teñida con filter + mix-blend-mode multiply.
- Se quitó img/elote.webp (ya no se usa).

## 27-nov-2026 — Ubicación y horario (Brava es marca de MUESTRA para portafolio; no crear perfil de Google)
- Ubicación: Altamira, Managua (solo zona, sin dirección exacta) + "Delivery en todo Managua".
- Mapa ilustrado SVG: cuadras, parque, Carretera a Masaya, ruta naranja que se dibuja y pin con bandera BRAVA que cae al aparecer el pie.
- Horario: Lun–Jue 11 a.m.–10 p.m. · Vie–Sáb 11 a.m.–11 p.m. · Dom 12 p.m.–9 p.m.
- Insignia "Abierto ahora / Cerrado · abre…" calculada con la hora de Nicaragua (America/Managua) y el día de hoy resaltado; se actualiza cada minuto.
- En "Cómo pedir": "Delivery en todo Managua" y "Altamira, Managua". Sigue pendiente: número de WhatsApp y redes.
- Pie: nota "Brava es una marca de muestra creada para portafolio: el local, los precios y el horario son ilustrativos."

- WhatsApp (27-nov): +505 8336-5872 (número de Will). Los 3 botones de WhatsApp (botonera flotante, "Pedí por WhatsApp" en Cómo pedir y el del pie) abren wa.me/50583365872 con el mensaje "Hola, vi el sitio de Brava y me interesa", en pestaña nueva. Solo faltan Instagram y TikTok.

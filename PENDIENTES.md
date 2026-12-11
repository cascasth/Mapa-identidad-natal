# Pendientes — Centro Ser Integral

_Última actualización: 11-dic-2026_

Cada conversación de Claude lee este archivo al empezar y lo actualiza al terminar.

---

## 🔴 Pendiente ahora

### 🛍️ Tienda Esencia (by Centro Ser Integral) — empezada el 11-dic
- Marca: **Esencia · by Centro Ser Integral**. Colores: ciruela `#4A1236`, vino `#6D113F`, oro `#A97A2C` (solo adornos), fondo crema `#FBF6EF`.
  Logos en `esencia/` (logo, horizontal, isotipo y el de Mandala Land).
- 4 líneas: **Mandala Land** (arte tejido a mano, listo o por encargo) · **Guardianes** (llaveros de inicial + charms de signo,
  colores…; la inicial va como variante y los charms como productos aparte) · **Love Luna** (gato con frases serias y graciosas:
  descargables ya, merch próximamente) · **Intenciones**. Solo envíos a México. Sin sección "Regalos": casilla "Es para regalo".
- La tienda vive en **Tiendanube** (Teresa la está remodelando, hoy en plan gratis). El plan gratis **no** permite dominio propio:
  al abrir, subir al plan Básico (~$149 MXN/mes) y conectar `tienda.centroserintegral.org`.
  Productos digitales: Tiendanube los cobra pero no manda el archivo; empezar a mano, luego app o Make.
- En el sitio: `esencia.html` (presentación), repisa **"Vitrina Esencia"** en la Biblioteca, "🛍 Tienda Esencia" en el menú ☰ y en el pie
  de todas las páginas, y puentes "Arma tu Guardián" en el blog de astrología, `ascendente.html` y `mapa-natal.html` (solo en español).
  Todos los enlaces del sitio van a `esencia.html`; solo `esencia.html` lleva a Tiendanube.
- [ ] **SIN PUBLICAR (decisión de Teresa, 11-dic):** todo esto está en la rama `claude/eloquent-bardeen-1bv8u9`, no en `main`.
      Se publica cuando la tienda esté lista. Antes de unir: traer lo nuevo de `main` a la rama y revisar que no choque.
- [ ] **Al abrir la tienda:** poner la dirección en `var TIENDA = ''` (al final de `esencia.html`) y confirmar las direcciones
      de las 4 categorías (`data-tienda="mandala-land/"`, etc.). Mientras esté vacía, los botones dicen "Abrimos muy pronto".
- [ ] Cambiar los dibujos de la vitrina y de `esencia.html` por fotos reales cuando las haya.
- [ ] Más adelante: puentes desde Tzolkin y Horóscopo Chino si hay charms de esos sistemas.

### 🗺️ Mapa natal
- [ ] **Confirmar la primera venta real** con el Portero nuevo: que llegue el mapa a la persona
      y que la orden quede anotada en Make (Data store "CSI · Pagos verificados").
      Cuando llegue, Teresa avisa y se revisa la ejecución en Make.

### 🌳 Árbol Pro
- [ ] **Confirmar la primera venta real** ($23 USD): que la persona reciba su acceso por correo
      y pueda abrir `arbol_num_pro.html`.

### 📚 Página principal (index) — conversación "Página principal"
- [ ] **Blog** — publicado el 16-oct (`blog/`). Cada libro de la repisa "Blog" es un **tema** con su lista
      de entradas (`blog/<tema>/`). Lenguaje **neutro**. Tarot usa la tabla aprobada "Revela / La herida que insiste".
      Signos: **una página por signo** con sus 12 ascendentes (no 144 páginas).
      Publicado: Astrología (Aries a Cáncer, tanda 2 el 16-oct) · Tarot (arcanos 0 a VI, tanda 1 el 16-oct).
      Siguientes tandas: arcanos VII–XIII → Leo, Virgo, Libra → arcanos XIV–XXI
      → Escorpio a Piscis. Luego temas Tzolkin, Numerología y Horóscopo Chino (hoy "Próximamente").
      Al agregar una entrada: tarjeta en `blog/<tema>/index.html` (tarot en orden 0, I, II…; signos en orden del zodiaco;
      otros temas, lo más nuevo arriba), las 4 más nuevas en "Entradas recientes" de `blog/index.html`, contador del tema,
      `sitemap.xml`, y los enlaces Anterior/Siguiente o los chips de signos.
      Tzolkin: tema abierto el 27-oct (libro activo en la repisa Blog de la Biblioteca y en el catálogo) con "Tu Kin Dreamspell y el amor" (`blog/tzolkin/tu-kin-y-el-amor.html`):
      los 20 sellos con su glifo (`/Glifos/glifo_NN.png`), "Cómo amas / Tu desafío / Para reflexionar".
      El blog **no lleva arte propio**: símbolo grande arriba y `og_titulo4.png` para redes (en Tzolkin, los glifos del sitio).
      Idea: cada post de redes lleva a su entrada con "lee más en el blog".
- [x] **Historias · "Las páginas que faltaban"** — serie completa (3 partes, publicadas los domingos 18-oct, 25-oct y 1-nov).
      Carpeta `historias/las-paginas-que-faltaban/`: `index.html` (índice de la serie), `parte-1.html`,
      `parte-2.html`… Estilo común en `historias/historias.css`; medición de lectura en `historias/historias.js`
      (eventos lectura_25/50/75, lectura_fin y clic_mapa en Clarity y en el Pixel de Meta como "LecturaHistoria").
      Imágenes en `img/`: `portada.jpg`, `parte-1-1.jpg` … `parte-1-7.jpg` (la 6 es la de redes: versión horizontal `parte-1-redes.jpg`; la serie usa `portada-redes.jpg`).
      - [x] Parte 1 "El cuaderno de Rosario" **publicada el 17-oct** (Teresa la programó en Facebook para el domingo 18)
            junto con el índice de la serie y el libro de la Sala de lectura.
      - [x] Parte 2 "El mapa invisible" **publicada el 25-oct** (la Parte 1 ya enlaza "Sigue con la Parte 2 →").
            Red social: `parte-2-redes.jpg` (el celular con el sello).
      - [x] Parte 3 "La tercera línea" (FINAL) **publicada el 1-nov**. **Serie completa.**
            Redes: `parte-3-redes.jpg` (el abrazo).
            Verificado: Rosario Kin 9 Luna Roja Solar, Daniela Kin 229 Luna Roja Galáctica; ángel Nelchael (6 de julio).
      Continuidad: la mesa es **redonda** (la lámpara va en la "orilla", nunca "esquina"). La hoja suelta de Rosario
      dice "Mi número: 11" (sin "camino"). En la calculadora evolutiva Rosario da Camino 11, Mente 11 y Corazón 11;
      Daniela: Misión 28/10, Base 18/9, Pasado 13/4, Camino 19/10.
      Guiño a propósito (no corregir): en la Parte 1 aparece "once" 3 veces (once publicaciones, a las once,
      once pestañas).
      **Medición:** ver la sección "📊 Medición" más abajo.
      Cada parte: "Fin de la Parte X", recuadro CTA → /mapa-natal.html, enlace a la siguiente
      o "Próximamente", enlace al índice, Open Graph completo, Clarity + Pixel, leyenda "solo en español".
- [ ] Idea segunda etapa: "Avísame cuando salga la siguiente parte" (correo, con Make).
- [ ] Más adelante: archivos para miembros en la Sala de lectura.

### 🧹 Orden general
- [ ] **Teresa borra a mano** (Claude no tiene permiso) estas ramas viejas en GitHub → pestaña
      *Branches* → ícono de basura: `backup-mayo26-v1`, `new-faeture`, `claude/zealous-planck-rvb0r6`,
      `claude/funnel-copy-changes-sa71vm`, `claude/paypal-mapa` (botón de PayPal que ya no se usa).
      Ya aprobó borrarlas el 16-oct. No afectan la página publicada.
- [ ] Escenarios viejos apagados en Make (respaldos de mayo y septiembre, "sin img"). Decidir si se borran.

---

## 📣 Redes sociales (aprendido en oct-2026)
- **Límite de Meta:** la página de Facebook solo puede poner enlaces en **2 publicaciones al mes** (sin Meta One);
  tampoco deja enlaces en comentarios. Se renueva el día 1. Usar esos 2 enlaces para lo más importante
  (ej. la última parte de una historia → página de la serie). Los **anuncios pagados no tienen ese límite**.
- Alternativas sin límite: historias con sticker de enlace, link en la bio de Instagram, botón "Más información"
  de la página, WhatsApp, y compartir desde el perfil personal de Teresa.
- En la sección "Enlaces" del perfil y en las vistas previas Facebook solo muestra el dominio: es normal.
  Teresa descartó crear una dirección corta (ej. `/historia`) por eso.
- **Redes en el sitio** (desde el 9-nov): íconos de Facebook (facebook.com/CentroSerIntegral), Instagram
  (instagram.com/centroserintegral) y TikTok (tiktok.com/@centroserintegral) en el pie de página de todas las páginas
  (bloque `csi-redes`; en pies claros de calculadoras van en morado). YouTube no se usa.
- Si una vista previa sale incompleta: Depurador de Facebook → "Volver a extraer" y volver a publicar.
- El carrusel estilo periódico en Instagram rindió mejor que los posts normales.

## 📊 Medición (Clarity + Pixel de Meta)
- Desde el 2-nov, en **todas** las páginas con Clarity/Pixel (Biblioteca, Mapa, calculadoras, Árbol, privacidad,
  historias) solo se mide en centroserintegral.org y **no** en los dispositivos de Teresa: abrir cualquier página con
  `?soy-teresa` apaga la medición en ese dispositivo (`?no-soy-teresa` la enciende). Antes de esa fecha (y antes del
  25-oct en historias) los datos incluyen muchas visitas de Teresa (~48 de 143 sesiones en oct).
- El proyecto de Clarity **también recibe bioevolutivaconsciente.com** (otro sitio): filtrar por URL "contiene
  centroserintegral.org". Pendiente: darle a ese sitio su propio proyecto de Clarity.
- El **blog** tiene Clarity desde el 9-nov (con el mismo apagado `?soy-teresa`); no tiene Pixel.
- Etiqueta de Clarity `historia` = `las-paginas-que-faltaban-1/2/3` para filtrar por parte.

## 💡 Ideas para después
- Pedir a quienes dan testimonio permiso para usar nombre + inicial (ya se hizo con los 5 actuales).

---

## ✅ Hecho (lo más reciente arriba)

**11-dic**
- Tienda **Esencia** (lista en su rama, **sin publicar**): página `esencia.html`, Vitrina Esencia en la Biblioteca, botón en menú ☰ y pie de 39 páginas,
  puentes a Guardianes (blog de astrología, Ascendente, Mapa), `sitemap.xml` y `llms.txt`.

**9-nov**
- Íconos de Facebook, Instagram y TikTok en el pie de página de 39 páginas.
- Clarity en las 24 páginas del blog.

**2-nov**
- Medición: el apagado `?soy-teresa` y "solo en el dominio real" ahora aplica en todo el sitio, no solo en las historias.

**1-nov**
- **Parte 3** (final) de "Las páginas que faltaban" publicada: la serie está completa.

**27-oct**
- Blog: tema **Tzolkin** abierto ("Tu Kin Dreamspell y el amor"), libro activo en la repisa Blog.
- Menú "☰ Gratis" de todas las páginas con **Sala de lectura** y **Blog**, en el orden del librero.
- Catálogo: textos de Palabras, Árbol Pro ("un solo pago y uso de por vida") y Tzolkin ("cuenta Dreamspell", sin nombrar autores).

**25-oct**
- **Parte 2** de "Las páginas que faltaban" publicada; la medición ya no cuenta vistas previas ni las visitas de Teresa.

**17-oct**
- **Historias** publicadas: libro "Las páginas que faltaban" en la Sala de lectura, índice de la serie y Parte 1.

**16-oct**
- **Blog** publicado: repisa "Blog" con un libro por tema; Astrología (Aries a Cáncer) y Tarot (El Loco a Los Enamorados).
- Página principal: la Numerología Evolutiva Personal pasó al **Estante abierto** (la Sala de lectura queda
  libre para las historias); el Árbol Pro se agregó al catálogo de texto.
- Página principal: repisa "Archivo Antiguo" → **Blog**; tomo sellado ahora dice solo **"Próximamente"**;
  en la Sala de lectura la Numerología Evolutiva Personal dice **"Gratis con tu correo"**.
- Mapa: testimonio nuevo de **Lucila O.** (tarjeta destacada) y nombres en todos los testimonios
  (Ángeles H., María G., María O., Lucila O.).
- Porteros de Make: ya no mandan aviso por pedidos vacíos de robots; solo avisan si el pedido trae correo.
- "Validar link" de Make: arreglado un error que impedía abrir enlaces de acceso (desde el 14-oct).

**13–14 oct**
- **Portero del Mapa** (Make): revisa con PayPal que la orden esté cobrada y no usada antes,
  y solo entonces pasa el pedido al escenario que genera el mapa. La página del Mapa ya le manda
  el número de orden.
- **Árbol Pro de pago** ($23 USD): tarjeta de compra con PayPal, Portero en Make que verifica el pago
  y manda la llave de acceso; ejemplos de un árbol en la tarjeta; tomo en el librero.

**9 oct**
- Acceso por correo solo en la **Numerología Evolutiva Personal** (la del Nombre quedó libre).
- Árbol Básico (gratis) publicado y al día con el Pro; leyenda de (K), (D) y maestros en la del Nombre.

**8 oct**
- Biblioteca reorganizada, nombres oficiales, menús, botones al Mapa, SEO y sitemap.
- Mapa: el formulario solo se abre con el pago confirmado por PayPal (se quitó el atajo `?pagado=si`).

---

## 📌 Datos de referencia (sin secretos)

**Make** (zona us2) — escenarios activos:
| Escenario | Para qué |
|---|---|
| Mapa Natal · Portero (verifica pago PayPal) | Recibe el pedido de la página del Mapa, verifica el pago y lo pasa al generador |
| Integration Webhooks Mapa Natal | Genera el mapa (Claude, imagen, PDF) y lo manda por correo |
| Árbol Pro · Portero (verifica pago y da acceso) | Verifica el pago del Árbol Pro y manda la llave |
| CSI · Acceso · Enviar link | Manda por correo el enlace de acceso a calculadoras |
| CSI · Acceso · Validar link | Revisa que la llave del enlace sea válida |

Data stores: **CSI · Accesos calculadoras** (llaves de acceso) · **CSI · Pagos verificados**
(órdenes de PayPal ya usadas, para que no se repitan).

**Precios**: Mapa $36 USD · Árbol Pro $23 USD.

# Registro de uso de IA

## Herramienta
Gemini search y Gemini auto (versión gratuita).

## Prompt 01 - Análisis
**Objetivo:** Identificar requisitos del PDF.

**Prompt:**
Actúa como revisor técnico de arquitectura web estática (HTML5 + CSS3, sin JavaScript).

SIN escribir todavía el código final de la web:
1. Indica si falta algún caso borde de accesibilidad o diseño responsive (375px a 1280px).
2. Valida mi separación en secciones globales y componentes reutilizables.
3. Señala qué decisiones técnicas debo poder justificar en una sustentación.

**Resultado:**
1. Casos borde de accesibilidad y diseño responsive (375 px a 1280 px)El enunciado exige soporte desde 320 px hasta 1440 px o más (y revisaremos específicamente el rango 375 px a 1280 px, además del piso de 320 px por si evalúan el extremo inferior) sin JavaScript. Estos son los casos borde que suelen fallar si no se prevén explícitamente:   Contraste y estados en --color-accent (#D6F98A) y --color-muted (#8A93A6):Usar #0D121C (--color-on-accent) sobre #D6F98A es una buena decisión de contraste para botones/etiquetas, pero hay que verificar textos pequeños o bordes sutiles sobre #0D121C y #1C2333 (--color-surface), especialmente --color-muted (#8A93A6) en párrafos secundarios o placeholders y --color-error (#FF6B6B) sobre fondos oscuros.El texto del <h1> tiene dos colores (#D6F98A y #FFFFFF): asegúrate de que el salto de línea entre "Soluciones inteligentes para hacer crecer" y "tu negocio en línea" no rompa de forma extraña a 375 px ni deje una palabra huérfana a 1280 px.   Formularios sin JavaScript (input[type="email"] + botón "Suscribirme"):Hay dos formularios (#home / Hero y #faq / Boletín). Ambos <input type="email"> necesitan <label> accesible (visible o sr-only bien posicionado sin ocultar a lectores de pantalla), autocomplete="email" y foco visible (:focus-visible).   Sin JS, los estados de validación nativa (:invalid, :user-invalid si aplica, o bordes con --color-error #FF6B6B) deben probarse en foco, escritura y envío vacío/malformado para que no se recorten ni colapsen en 375 px.Menú de navegación sin JS entre 375 px y 1280 px:En 375 px, el logo "Valhalla" más 5 o 6 enlaces (Inicio, Nosotros, Servicios, Preguntas, Testimonios y opcionalmente Precios) desborda horizontalmente (overflow-x) o obliga a envolver en múltiples filas si no se resuelve con patrón CSS-only (por ejemplo, <details>/<summary> o checkbox hack accesible con foco visible y cierre/navegación clara).Revisa el punto de transición entre móvil/tablet y 1280 px: en 1280 px la barra debe verse limpia en una línea, con buen espaciado táctil (min-height / área clicable cómoda) y sin tapar anclas (scroll-margin-top en secciones con id si hay encabezado fijo o pegajoso).Carrusel / indicadores de testimonios (#testimonial-1, #testimonial-2, #testimonial-3) sin JS:Los enlaces de ancla #testimonial-1 a #testimonial-3 cambian el foco o el desplazamiento, pero el navegador no resalta automáticamente un enlace "activo" salvo con :target en el elemento destino o estados :focus-visible. Debes definir cómo se ve visualmente cada tarjeta/estado y asegurar que saltar con anclas no oculte la tarjeta bajo el header ni provoque scroll horizontal accidental en el contenedor de testimonios a 375 px o 1280 px.El Anexo A muestra una tarjeta destacada en tono lima brillante y otras oscuras: define claramente si el estado activo/destacado corresponde al testimonio seleccionado o a una regla fija, y cómo se comporta en 1 columna (móvil) vs. fila/rejilla (escritorio).   Imágenes, iconos y desbordamiento horizontal en 375 px y 1280 px:Imágenes (<img>) con max-width: 100%; height: auto; (y object-fit donde aplique) para evitar deformaciones o desbordes, y alt descriptivo en la foto de "Nosotros" y en los avatares (o alt="" decorativo solo si el icono/adorno es puramente visual, nunca en contenido informativo).SVGs de íconos (Lucide / Heroicons) con tamaño explícito y aria-hidden="true" cuando acompañan texto ya legible.   En 1280 px (y hasta 1440 px), limitar el ancho máximo del contenedor (max-width) y centrarlo evita que líneas de texto se vuelvan demasiado anchas o que el contenido se pegue a los bordes.2. Validación de separación en secciones globales y componentes reutilizablesPara un sitio estático de una sola página (index.html + css/styles.css, y opcionalmente una sección con Tailwind v3 o Bootstrap 5.3 en #pricing), separar secciones/regiones de página de componentes UI reutilizables facilita mantener los tokens y evitar duplicación:   Secciones globales (estructura de documento / regiones):Encabezado (header / #home): logo de marca (Valhalla), navegación principal (nav) y control de navegación en pantallas pequeñas.Contenido principal (main): agrupa las secciones temáticas del flujo de la landing:Hero (#home o bloque inicial con h1, bajada y formulario de suscripción).Nosotros (#about, etiqueta "Nosotros", bloque de texto/CTA + imagen).Servicios / Cómo funciona (#services, etiqueta "Cómo funciona", introducción + lista de 3 servicios).Preguntas frecuentes y Boletín (#faq, preguntas/respuestas + bloque "¿Cómo podemos ayudarte?" con formulario).Testimonios (#testimonials, etiqueta "Testimonios", título, tarjetas y controles #testimonial-1..#testimonial-3).(Opcional Plus A) Precios (#pricing, 3 planes: Básico 40 USD, Pro 70 USD destacado, Empresa 110 USD, cada uno con enlace a #faq).Pie de página (footer): copyright "© 2026 Valhalla. Todos los derechos reservados.", enlaces de navegación y "Volver arriba ↑" (#home).Componentes reutilizables (patrones repetidos con variantes):Contenedor de ancho (container): centra el contenido y aplica el padding lateral responsive.Etiqueta de sección / eyebrow (badge / eyebrow): para las etiquetas pequeñas como "Nosotros", "Cómo funciona" y "Testimonios" (con radio píldora 999px y uso de --color-accent).   Botones y enlaces de acción (button / link): botón sólido con --color-accent y texto --color-on-accent (radio 999px) y enlaces de acción como "Conoce más →" o "Volver arriba ↑".   Formulario de suscripción (newsletter-form / signup-form): reutilizable tanto en Hero como en #faq (campo de correo con radio píldora + botón "Suscribirme").   Tarjeta base (card): radio de 24px, con variantes para testimonios (--color-surface y estado destacado) y, si haces el Plus A, alineada con la sección #pricing sin chocar con clases de Bootstrap si eliges esa opción.   Ítem de servicio (service-item) / Ítem de FAQ (faq-item): estructura repetida de ícono/encabezado + descripción breve.   Indicadores de paginación/carrusel (pagination-dots / carousel-indicators): los 3 enlaces circulares #testimonial-1, #testimonial-2, #testimonial-3.   Observaciones de validación:Mantén los nombres de clases e id en inglés y descriptivos de su función (requisito explícito de la prueba).Si realizas el Plus A, aísla bien la sección #pricing: con Tailwind v3 desactivando preflight y configurando theme.extend, o con Bootstrap 5.3 aplicando data-bs-theme="dark" y sobrescribiendo variables CSS solo dentro de #pricing sin pisar .btn, .card, .container o .badge de tu CSS propio.3. Decisiones técnicas que debes poder justificar en la sustentaciónEn la defensa (de unos 10 minutos, además de lo exigido en el README.md), prepárate para defender con claridad al menos estos puntos:   Semántica HTML5 frente a <div>: por qué usaste <header>, <nav>, <main>, <section>, <article> (por ejemplo, en cada testimonio o tarjeta), <h1..h3> sin saltos ilógicos, <form>/<label>/<input> y <footer>, y qué elementos de la referencia siguen siendo anclas internas (href="#...") sin enlaces vacíos href="#".Mecanismo sin JavaScript para el menú y los testimonios: cómo resolviste la navegación móvil y el cambio/selección de testimonios (#testimonial-1, #testimonial-2, #testimonial-3) usando solo HTML y CSS, cuáles son las ventajas de simplicidad/cero JS y qué limitaciones de accesibilidad o estado visual tiene una solución puramente CSS.Flexbox vs. CSS Grid por sección: en qué bloques elegiste Flexbox (por ejemplo, alineación en una fila o columna de barras de navegación, formularios inline/apilados, grupos de botones o chips) y en cuáles Grid (por ejemplo, rejillas bidimensionales o distribución de columnas en escritorio/tableta), bajo un enfoque mobile-first.Arquitectura de tokens CSS y cascada: cómo definiste las variables CSS (--color-bg, --color-surface, --color-footer, --color-accent, --color-text, --color-muted, --color-on-accent, --color-error, radios de 999px y 24px, tipografía Inter) y cómo evitaste conflictos de especificidad.Estrategia de puntos de quiebre (breakpoints) y mobile-first: cómo escalaste desde pantallas pequeñas (320 px / 375 px) hasta 1280 px y 1440 px+ sin depender de un solo ancho fijo.Plus A (si aplica) y flujo de Git/GitHub: por qué elegiste Tailwind CSS v3 o Bootstrap 5.3 (y cómo aislaste su impacto en el resto de la página), cómo organizaste ramas, commits convencionales y Pull Requests en valhalla-landing-<nombre>-<apellido>, y qué documentaste en README.md y PROMPTS.md.

**Uso:**
Me sirvió como segunda lectura del archivo de requisitos para tener más claro que es lo que debía hacer e ir con mayor seguridad.

## Prompt 02 - HTML
**Objetivo:** Recordar como funciona el atributo de semantica aria.labelledby para hacer el HTML con las buenas practicas que recordaba pero no muy bien.
**Prompt:** recuerdame como funciona el arial-labelledby y exactamente qué es, tengo una vaga idea de que debo usarlo para identificar los sections, pero no estoy muy seguro
**Resultado:** (Nota: el atributo correcto en HTML es aria-labelledby, con doble l, no arial-labelledby.)
¿Qué es exactamente aria-labelledby?

Es un atributo de accesibilidad (WAI-ARIA) que sirve para darle un nombre accesible a un elemento HTML tomando el texto que ya existe en otro elemento de la página mediante su id.

En lugar de inventar o duplicar un texto oculto, le dices al navegador y a las tecnologías de asistencia (como lectores de pantalla): "El nombre de este bloque es el texto que está dentro del elemento con este id".
HTML
<section id="about" aria-labelledby="about-title">
  <h2 id="about-title">El mejor lugar para auditar tu software</h2>
  ...
</section>

Aquí, el lector de pantalla anuncia la región como "El mejor lugar para auditar tu software, región" (o sección).

## Prompt 03 - CSS
**Objetivo** Asegurarme de no tener fallos de scroll horizontal como en anteriores proyectos, acelerando el proceso de razonar y recordar.
**Prompt:** Como me aseguro de no tener scroll horizontal con css:
**Resultado:**La forma más segura es corregir el elemento que se desborda y usar overflow-x: clip (o hidden) en el contenedor principal como red de seguridad. Ocultar el scroll sin arreglar el ancho real puede dejar contenido cortado o difícil de ver.

1. Red de seguridad en el contenedor raíz

Aplica overflow-x: clip en html o en tu contenedor principal (wrapper) para cortar el desborde horizontal sin crear un contexto de desplazamiento como hace hidden:
css
html, body {
  max-width: 100%;
  overflow-x: clip;
}
Usa el código con precaución.

2. Revisa las causas más comunes

• box-sizing: border-box: Evita que padding y border sumen ancho extra a elementos con width: 100%.css
*, *::before, *::after {
  box-sizing: border-box;
}
Usa el código con precaución.
• Imágenes, videos y tablas: Limita su ancho máximo para que no superen su contenedor.css
img, video, svg {
  max-width: 100%;
  height: auto;
}
Usa el código con precaución.
• Unidades 100vw: En escritorio, 100vw incluye el ancho de la barra de scroll vertical y provoca desborde. Prefiere 100% o 100dvw según el caso.
• Flexbox y Grid: Un hijo con texto largo, <pre>, o un elemento sin min-width: 0 puede empujar el ancho del contenedor. Añade min-width: 0 a hijos flex/grid cuando haga falta.
• Márgenes negativos o animaciones: Revisa margin-left/margin-right negativos o elementos desplazados fuera de pantalla (translateX).


## Reflexión
La IA la he usado para acelerar mi razonamiento, memorización y redacción, no para reemplazar mi capacidad de desarrollo de software. Todo lo que ha hecho la IA ha sido guiado y verificado por mi, lo que yo mismo no comprendía lo desechaba aunque funcionara ya que soy yo quien se hará responsable por el proyecto desarrollado.
Algunos conceptos los consulté y estudié asistido por la IA, pero siempre validando el rigor de lo que decía.
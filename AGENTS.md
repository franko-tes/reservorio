# AGENTS.md

Instrucciones de trabajo para agentes de IA (y para cualquiera) que construya o
mantenga este repositorio. Última revisión: noviembre de 2026.

---

## 1. Qué es y stack

Un reservorio de material de estudio sobre temas técnicos, publicado como sitio
estático. Es documentación propia del progreso del autor, no una plataforma.

- Todo vive en `docs/` y se publica con GitHub Pages desde la rama `main`,
  carpeta `/docs`. El repositorio es **público** (ver sección 6).
- El contenido lo escribe el autor. El agente ayuda con estructura, forma y
  revisión; no decide qué dice cada contenido.

**HTML y CSS. Nada más.** Sin JavaScript, frameworks, preprocesadores ni
dependencias externas.

- Las páginas tienen que abrirse con doble clic (`file://`) y desde GitHub Pages.
- Rutas siempre relativas.
- Cualquier tecnología nueva se propone y se espera la decisión del autor.
- JavaScript solo con un disparador concreto: un buscador (GitHub Pages no tiene
  búsqueda de servidor) o actualizaciones manuales que causen enlaces rotos. En
  ese segundo caso corresponde un script que genere el HTML al construir, no
  JavaScript en el navegador.

## 2. Estructura y nomenclatura

```
docs/
  index.html                        portada: solo muestra áreas
  estilo.css                        hoja única compartida
  favicon.svg                       ícono de pestaña («F_», el mismo de la portada franko-tes.github.io)
  <area>/
    index.html                      índice del área: sus temas y contenidos
    NN-<tema>/                      una carpeta por tema
      NN.N-<abreviatura>-<nombre>.html
```

Jerarquía: **área** (carpeta) → **tema** (primer número) → **contenido**
(segundo número).

- `NN` es el tema, `N` el orden dentro del tema (uno o más dígitos, sin ceros
  a la izquierda: `02.9`, `02.10`), `<abreviatura>` la sigla del
  área (`ad` = Active Directory) y `<nombre>` una palabra que describe el
  contenido. Ejemplo: `01.1-ad-introduccion.html`.
- El tema lo nombra el autor y va como subtítulo de cada contenido. Cada tema
  vive en su carpeta `NN-<tema>`, con el número del tema y el nombre sin tildes
  ni espacios (`01-introduccion`, `02-fundamental`, `03-protocolos`).
- Cada área numera sus temas desde 01 y usa su propia sigla.

## 3. Cómo se trabaja

- **Proponer antes de cambiar.** Ante la duda se pregunta, con opciones y una
  recomendación. Si el autor pide "analicemos" o "mostrame cómo quedaría", no
  se toca ningún archivo.
- **Decisiones de a una.** Se plantea un punto, se espera la respuesta y recién
  después se pasa al siguiente. Las opciones van en una tabla corta (a favor /
  en contra) con la recomendada y su porqué; las modificaciones, en una lista
  numerada que se confirma punto por punto.
- **Revisión de un contenido nuevo, ágil.** Solo se informa lo que hay que
  revisar (texto o código), cada punto directo con su recomendación; lo que
  está bien no se menciona. El volcado (marco, paginación, índice del área,
  portada y verificación) se hace sin confirmar paso a paso, salvo que algo se
  salga de lo habitual.
- **`git add`, `git commit` y `git push` los hace siempre el autor.** El agente
  pasa los comandos, uno por bloque, y muestra el diff si se lo piden. Un
  "¿commiteamos?" es un pedido de comandos. Mensajes en español, con `feat:`
  (contenido nuevo) o `docs:` (ajuste de uno existente) y sin `Co-Authored-By`.
- **Varios equipos.** El autor trabaja desde más de una PC; lo que viaja es el
  repositorio. Al empezar se le recuerda `git pull` y, al terminar, commit y
  `git push`. Las reglas y decisiones van en este archivo; los detalles
  (pendientes, historial) quedan en la memoria local de cada sesión.
- **Material de referencia.** Los HTML y CSS que pasa el autor se adaptan al
  sistema: nunca reemplazan a `estilo.css`, y antes que sumar CSS se renombra
  o se reutiliza.
- **Alcance mínimo:** solo se tocan los archivos que el pedido nombra.
- **Verificar antes de afirmar.** Medidas, contrastes y comparaciones se
  calculan o se prueban en el navegador. Si algo no se pudo verificar, se dice.
- **Datos del autor al navegar.** Su mail y sus datos personales no se envían
  a ningún sitio: ni como User-Agent, ni en otros encabezados, URLs o
  formularios, aunque el sitio lo pida. Si un sitio exige un contacto, se usa
  un nombre de cliente genérico o se le pregunta al autor.

## 4. Diseño

### Paleta

**Gruvbox con acento naranja, modo oscuro fijo**; en impresión (`@media print`)
pasa a Gruvbox claro. Los valores viven en `:root` de `estilo.css`.

| Token | Uso |
|---|---|
| `--color-bg`, `--color-bg-subtle`, `--color-code-bg` | Fondo, bloques y callouts, código |
| `--color-text`, `--color-text-muted` | Texto y texto secundario |
| `--color-border` | Bordes |
| `--color-primary` | Enlaces, borde de banda clave, cifras |
| `--color-accent` | **Solo** `strong.highlight` |
| `--color-warning` | **Solo** `span.error-mark`, siempre con tachado |

- Los colores se usan solo mediante tokens; no hay valores sueltos.
- Todo texto cumple contraste WCAG AA (4,5:1).
- El error nunca depende solo del color: lleva tachado.

### Enlaces

Color `--color-primary`, con **subrayado**. Un enlace dentro de una oración debe
distinguirse por algo más que el color (WCAG 1.4.1).

### Tipografía y grilla

Fuentes del sistema. Una sola regla:

- **Espaciado, alturas e interlineado: múltiplos de 4 px** (`--space-*`,
  `--tap-size`, `--lh-*`).
- **Tamaños de letra: pares, en pasos de 4 px desde 16 px** (14 · 16 · 20 · 24 ·
  28 → 32 px); 14 px es la única excepción, por legibilidad en celular.
- Tamaños en `rem` mediante los tokens `--fs-*`. El `em` solo se usa en
  `--fs-code`. No se escriben tamaños sueltos ni `px` en el texto.
- Un componente nuevo con texto usa estos tokens y, si cambia el tamaño, define
  su interlineado.

### Componentes

Las clases están documentadas por sección en `estilo.css` (nomenclatura tipo
BEM: `.ficha__header`, `.topic__summary`).

- No se escriben estilos en el HTML (`<style>`, `style=`).
- Se reutilizan las clases existentes. Un componente nuevo se consulta antes y se
  agrega al **final** del CSS, con su sección numerada.
- **Glosario** (`.concept`): los conceptos se numeran con un entero
  simple del 1 al N dentro de la ficha (sin prefijo de grupo, para no confundirlo
  con `01.3`). Debajo del título, el subtítulo del concepto
  (`.concept__subtitle`: una analogía o una aclaración corta) va en texto
  atenuado y cursiva; el naranja es de `strong.highlight`.
- **Índice del área**: cada tema es un `<details class="topic">` **cerrado por
  defecto**, con `NN - Tema` y su contador de contenidos en el `<summary>`.
- **Temario** (`.temario`): toda ficha lo lleva, justo después del `</header>`.
  Es un `<details>` con los `h2` y sus `h3`, como enlaces a su `id`
  (`seccion-4`, `seccion-4-1`). En los glosarios, los conceptos van como
  subpuntos de "Conceptos", solo con su nombre, enlazados al `id` del
  `.concept`. En celular es un desplegable cerrado; desde 1216 px, una columna
  fija a la izquierda de la ficha centrada.
- **Listas anidadas**: llevan sangría propia (ya resuelta en el CSS). En el HTML,
  2 espacios por nivel y el `</li>` del punto padre después del `</ul>` anidado.
- **Títulos por punto**: una lista con varios puntos "Riesgo:" o "Relevante:"
  puede pasar a `dl.term-list`, con un título corto en texto plano en el `dt`.
  Se ofrece en cada contenido; no se aplica por defecto.
- **Cadenas largas** sin espacios (SPN, DN, GUID, rutas): se miden a 320 px
  (272 px útiles). Si desbordan, van en un `pre.code-block` con `tabindex="0"`
  debajo de la oración.

## 5. Convenciones del HTML

### Contenido (ficha)

```
<main id="inicio">
  <article class="ficha">
    <header class="ficha__header">
      <p class="ficha__kicker">  nombre del área  </p>
      <h1>  nombre del contenido  </h1>
      <p class="ficha__subtitle">  nombre del tema  </p>
    </header>
    <details class="temario">…</details>
    … secciones …
    <nav class="ficha__pagination" aria-label="Paginación del contenido">…</nav>
  </article>
</main>
<footer class="site-footer">
  <p><a href="../index.html">← Área</a> · <a href="#inicio">↑ Volver arriba</a></p>
</footer>
```

- **Numeración de títulos:** los `h2` llevan `1.`, `2.`… y los `h3`, el número
  de su `h2` más el propio (`2.1.`), escritos en el HTML. En las fichas de
  glosario, el `h3` de cada concepto (`.concept`) no se numera: ya tiene el suyo
  en `.concept__id`. Si se agrega, quita o mueve una sección, se renumera lo que
  sigue, junto con su `id` y su entrada en el temario.
- **Paginación:** `← 01.1 - Título` y `01.2 - Título →`. Cruza de un tema a otro,
  y en ese caso el enlace lleva el nombre del tema: `02.1 - Fundamental:
  Estructura jerárquica →`. El "siguiente" va siempre a la derecha.
- **Rutas:** la hoja de estilos es `../../estilo.css`, el ícono
  `../../favicon.svg` (`<link rel="icon" … type="image/svg+xml">`, justo antes
  de la hoja) y el pie vuelve al índice del área con `../index.html`. Los enlaces a otro tema llevan la carpeta:
  `../02-fundamental/02.1-ad-estructura.html`.
- **Pie:** vuelve al **área** y sube al inicio de la página.
- **Etiquetas** (`ul.tags`) al final de cada contenido; no se muestran en los
  índices.
- **Área Security+:** los temas son los 5 dominios del examen y los contenidos
  se numeran correlativos dentro del tema (`01.4` no es necesariamente el
  objetivo 1.4). El objetivo que cubre cada contenido va en dos lugares: en el
  subtítulo, `<Tema> · Objetivo N.N` (o `Objetivos 1.3 y 1.4`), y al comienzo
  de su descripción en el índice del área, `Objetivo N.N. …`. La sección 1
  de cada contenido empieza con el enunciado del objetivo, traducido y con el
  original en inglés entre comillas.

### Textos y vocabulario

- Para lo que ve el lector se dice **"contenido"** (no "ficha"); `.ficha` es solo
  el nombre de la clase.
- Etiquetas en `strong.highlight` al inicio de un punto: **"Riesgo:"** solo para
  problemas de seguridad y **"Relevante:"** para el resto.
- **Resaltado en naranja** (`strong.highlight`): solo la idea que conviene
  retener (lo irreversible, lo contraintuitivo o la regla que ordena un
  concepto), como máximo una por sección y en una frase corta. El nombre de una
  técnica de ataque también puede ir resaltado.
- **Rojo tachado** (`span.error-mark`): en "Para no confundirse", la frase
  errónea va ahí, sin ❌ ni otros símbolos. Usarlo en otra sección se propone
  antes.
- **Referencias a otros contenidos:** como texto, "(ver 02.5)". El enlace lo
  decide el autor en cada caso. No se citan contenidos que todavía no existen.
- **Preguntas de repaso:** tipo examen, en inglés. Cada una tiene un escenario
  o una pregunta (con BEST, MOST o similar), cuatro opciones en
  `ol.quiz__options` (las letras A a D las pone el CSS) y la explicación en
  español. La explicación empieza con la letra y la opción correcta en
  `strong` («B. VM escape.») y dice por qué fallan las demás. La pregunta y
  las opciones llevan `lang="en"`. Preguntan por la teoría del contenido: los
  casos y ejemplos reales se cuentan en el texto, pero no se pregunta por sus
  detalles (quién, cuándo, qué ganó). La última pregunta repasa un contenido
  anterior y lleva al final de su enunciado
  `<span lang="es">(Repaso de la 0N.N)</span>`.
- Idioma `es`; archivos en UTF-8 con `<meta charset>`. Las tildes y la ñ se
  escriben directamente; las entidades se reservan para `&`, `<` y `>`.

### `<title>` y metadatos

- **Contenido:** `<title>` = `<Área>: <título>` (por ejemplo `Active Directory:
  qué es y cómo funciona`), sin sufijo, para no alargar la pestaña.
- **Índices:** portada `Reservorio de estudio`; área `<Área> — Reservorio`.
- Toda página lleva `meta description` y Open Graph (`og:title`,
  `og:description`, `og:type`, `og:locale`). Los contenidos suman JSON-LD
  (`TechArticle`, con `isPartOf` = `<Área> — <Tema>` y `position`).
- `og:url`, `og:image`, `author` y `datePublished` quedan con el comentario
  "Completar…" hasta definir el dominio propio.

### Formato del código

`<head>` y `<body>` sin sangría; 2 espacios por nivel dentro de `<main>`. Todos
los HTML siguen el mismo formato.

## 6. Contenido

- **No se inventan datos.** Fechas, cifras, CVEs, comandos, puertos, versiones:
  si el autor no los dio, no se agregan. Un dato falso en material de estudio es
  peor que uno ausente.
- **No se completa ni se mejora el contenido** del autor aunque el agente sepa
  del tema. Se puede señalar: "falta X, ¿lo agregás?". También se señalan las
  contradicciones y los datos incompletos.
- **Repositorio público, sin información sensible:** nada de credenciales,
  nombres de clientes o empleadores, IPs/hosts internos ni datos personales.
  Para ejemplos de red, los rangos de documentación `192.0.2.0/24`,
  `198.51.100.0/24` y `203.0.113.0/24`.
- **Ejemplos ficticios y comunes a todo el sitio:** `techcorp.local` (y
  `labcorp.local` cuando hace falta un segundo).
- **Casos reales con nombre:** cuando un contenido cuenta un caso o un ejemplo
  real, se nombran las empresas, organismos, países y productos involucrados,
  tal como los da la fuente, para dar contexto y poder buscarlo. Los ejemplos
  inventados siguen con `techcorp.local`.
- **Nombres de ejemplo en castellano** (OUs, áreas, grupos propios: `Finanzas`,
  `Sistemas`, `Empleados`). Los nombres reales de AD y Windows quedan en inglés
  (`Domain Controllers`, `CN=Users`, `Domain Admins`, atributos, etiquetas de la
  interfaz).
- No se generan datos técnicos con IA de imágenes.
- **Contenido a partir de una fuente:** entra solo lo verificado y útil, sin
  profundizar. En cada revisión se informan dos listas con su porqué: lo
  agregado que no estaba en la fuente y lo de la fuente que quedó fuera.
- **Revisión contra las fuentes:** cada contenido nuevo se contrasta con las
  fuentes que pasó el autor (para Security+: los objetivos del examen, las
  Course Notes y sus notas del video). Se informan los errores, los datos
  imprecisos, las frases ambiguas y lo que quedó afuera, cada uno con su
  recomendación, y se aclara lo que no se pudo verificar porque solo está en el
  video.
- **Sin laboratorio:** no se proponen pruebas de lab. Lo que no se pudo
  verificar con una fuente oficial se señala y queda fuera.

## 7. Calidad mínima

- Contraste AA y áreas de toque de al menos 44 px (`--tap-size`). Única
  excepción: los enlaces de la columna del temario en escritorio (desde
  1216 px), que miden 32 px; en el desplegable del celular siguen en 44 px.
- Un solo `h1` por página y encabezados sin saltos de nivel.
- Cada `<nav>` con su `aria-label`; `lang="es"`.
- Sin scroll horizontal desde 320 px de ancho.
- Enlaces relativos que resuelvan, y anclas (`#id`) que existan.

## 8. Mantenimiento

### Agregar un contenido

1. Crear `NN.N-<abreviatura>-<nombre>.html` en la carpeta de su tema
   (`docs/<área>/NN-<tema>/`) a partir del formato de otro, con las rutas
   `../../estilo.css`, `../../favicon.svg` y `../index.html`.
2. Índice del área: sumar la entrada dentro de su tema y actualizar el contador
   de contenidos de ese tema.
3. Paginación: completar "anterior" en el nuevo y el "siguiente" del contenido
   que lo precede (con la carpeta si cambia de tema).
4. Portada: contadores del encabezado (`N áreas · N temas · N contenidos`) y de
   la entrada del área.
5. Metadatos del nuevo: `<title>`, descripción, Open Graph y JSON-LD.
6. Temario: un `id` en cada `h2` y `h3` numerado, y su entrada en el temario.
7. Verificar (ver abajo).

El autor genera los contenidos con otra IA, usando el HTML y CSS del sitio como
referencia. Si un archivo llega con `../estilo.css` o con `index.html` en el
pie, se pasa a las rutas de arriba, y los enlaces a otro tema llevan la carpeta.

**Un tema nuevo** suma además su carpeta `NN-<tema>` y un
`<details class="topic">` en el índice del área, con los enlaces a su carpeta. **Un área nueva**, una carpeta con su `index.html` (copiando el de otra) y
su entrada en la portada.

### Verificar un cambio

- Servidor local: `python3 -m http.server --directory docs 8000`.
- Probar a 320, 375 y 1024 px: sin scroll horizontal y con los enlaces resueltos.
- Si el cambio es de CSS, comparar antes y después que las demás páginas no se
  mueven. El navegador puede servir el CSS viejo de caché: verificar en otro
  puerto o forzando la recarga.
- Al terminar de verificar, se apaga el servidor y se avisa en una línea.

### Este archivo

Tiene que reflejar el proyecto tal como está, con las reglas y decisiones
necesarias para trabajar desde cualquier equipo. Si el autor decide algo que lo
contradice, se actualiza en la misma tarea y se avisa qué cambió. Los pendientes
y el historial de decisiones no van acá: quedan en la memoria local.
Cada decisión nueva que haga falta para trabajar se propone para este archivo
en la misma tarea, con el texto y la sección donde iría.

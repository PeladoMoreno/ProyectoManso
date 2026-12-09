# Proyecto Río Manso

Página web de **anteproyecto de una cabaña** en un lote sobre el río Manso (Patagonia argentina). Es un sitio estático de una sola página que muestra las referencias de estilo, un **modelo 3D navegable**, los **planos a escala**, materiales y superficies.

- **Sitio publicado:** https://peladomoreno.github.io/ProyectoManso/
- **Repo:** https://github.com/PeladoMoreno/ProyectoManso
- **Estado:** "Ideas v1" (diciembre 2026). Es un anteproyecto para discutir, no documentación de obra.

Este README está escrito para que una persona o un agente que llega sin contexto pueda entender el proyecto y seguir trabajando.

---

## 1. Qué hay en el repo

```
index.html      ← TODO el sitio: HTML + CSS + JS en un único archivo (~1000 líneas)
img/ref-1.png … ref-5.png   ← fotos de referencia de estilo (sección 01)
.gitignore
README.md
```

No hay build, ni `package.json`, ni dependencias instaladas, ni tests. Las únicas dependencias externas se cargan por CDN:

- `three@0.128.0` (`three.min.js` + `examples/js/controls/OrbitControls.js`, build global, **no** módulos ES)
- Google Fonts: Archivo e Inter

### Archivos que existen en la máquina del autor pero NO están en el repo

Están en `.gitignore` a propósito, así que un clon nuevo no los tiene y la página no los necesita:

| Archivo | Qué es |
|---|---|
| `Proyecto-Rio-Manso.html` | Copia autocontenida (~1,2 MB) con three.js y las imágenes embebidas en base64, para mandar por mail/WhatsApp y abrir sin conexión. Se genera a partir de `index.html`; el script que la genera no está versionado. |
| `img/lote-rio.png` | Foto del lote. |
| `img/croquis-plantas.jpg`, `img/croquis-perspectivas.jpg` | Croquis a mano originales de los que salió el programa. |

No agregar esos archivos al repo sin que el autor lo pida: el repo es público.

---

## 2. Cómo correrlo

```bash
git clone https://github.com/PeladoMoreno/ProyectoManso.git
cd ProyectoManso
python3 -m http.server 8000     # y abrir http://localhost:8000
```

También funciona abriendo `index.html` con doble clic. Hace falta conexión a internet para el CDN de three.js; sin conexión, el visor muestra "No se pudo cargar three.js" y el resto de la página anda igual.

### Parámetros de URL (útiles para capturas automáticas)

El visor 3D acepta `?view=` y `?mode=` para arrancar directamente en una vista, sin animación:

| Parámetro | Valores |
|---|---|
| `view` | `ext` (exterior ¾, por defecto), `rio`, `cerros`, `living`, `cocina`, `altillo`, `corte` |
| `mode` | `dia` (por defecto), `tarde` |

| `var` | Variante de techo: `cf` (Caída Contrafrente, por defecto) o `lat` (Caída Lateral). |
| `hf`, `hb`, `ex` | Medidas de la variante elegida (ver "Exploración: techo a un agua"): las dos alturas del techo y el borde del entrepiso, en metros. |
| `cam` | `x,y,z,tx,ty,tz`: posición y objetivo de la cámara a mano, para capturas de detalle. |

Ejemplo: `http://localhost:8000/?view=corte&hf=6&hb=3.4&ex=4.5`

El renderer se crea con `preserveDrawingBuffer:true`, así que el canvas se puede exportar con `toDataURL` (es lo que hace el botón "Descargar imagen").

## 3. Cómo se publica

GitHub Pages sirve la rama `main` desde la raíz (modo "legacy", sin Actions). **Cada push a `main` publica** en un par de minutos. No hay rama de staging ni PRs: el historial es lineal sobre `main`.

Convención de commits usada hasta ahora: en español, con prefijo del área, por ejemplo `Render: salamandra entre escalera y pared, caño atravesando el entrepiso`.

---

## 4. La cabaña (el diseño que representa la página)

Un volumen simple a dos aguas, **chapa negra por fuera y madera clara por dentro**, con el frente (hastial) totalmente vidriado mirando al río.

| Dato | Valor |
|---|---|
| Exterior | 5,60 × 10,30 m |
| Espesor de muro | 0,15 m |
| Techo | dos aguas, ~50°, alero a +3,30, cumbrera a +6,65 |
| Entrepiso | nivel +2,70 |
| Terreno | −0,45 (la casa va sobre pilotes/platea) |
| Planta baja | 57,7 m² |
| Entrepiso | 26,5 m² (16,5 m² con altura libre > 1,80) |
| Total cubierto | 84,2 m² |
| Deck | 2,40 × 5,60 m, descubierto, al frente |

**Programa, de adelante (río) hacia atrás:**

1. **Deck** hacia el río.
2. **Living · comedor · cocina** integrados, en doble altura (5,00 × 5,30 m interiores). La cocina va sobre una pared larga; la opuesta es la de la escalera.
3. **Baño** (1,50 × 2,30) y **paso/guardado**, debajo del entrepiso.
4. **Dormitorio** de planta baja al fondo (3,30 × 5,30).
5. **Arriba:** dormitorio abierto en entrepiso, con baranda hacia el vacío del living.

**Entorno modelado:** río al frente, cordillera nevada cruzando el río, y una ladera con bosque de coihues que sube detrás de la cabaña.

---

## 5. Estructura de `index.html`

Todo está en un archivo. Orden de arriba hacia abajo:

| Líneas aprox. | Contenido |
|---|---|
| 1–158 | `<head>` y CSS. Variables de color en `:root` (tema oscuro, acento madera `--wood`). Las clases `.plan .xxx` son los estilos de los planos SVG. |
| 160–183 | `<svg>` oculto con `<defs>`: tramas compartidas por los planos (`hatch`, `deckpat`, `earth`, `chapapat`, `glassgrad`…). |
| 185–202 | Nav fija y hero con los 4 KPI. |
| 211–350 | Las 6 secciones de contenido (ver abajo). |
| 356–541 | **JS de planos**: genera los 4 SVG. |
| 543–996 | **JS del modelo 3D** (un IIFE). |

### Secciones de la página

| # | `id` | Qué muestra |
|---|---|---|
| 01 | `referencias` | Grilla con las 5 fotos de `img/` + qué se toma de cada una. |
| 02 | `renders` | Visor three.js, botones de vista, día/atardecer, descargar imagen. |
| 03 | `planos` | Pestañas: planta baja, planta alta, corte A-A, vista desde el río. |
| 04 | `materiales` | 4 muestras hechas con gradientes CSS. |
| 05 | `superficies` | Tabla de superficies + lista "Para la próxima vuelta". |
| 06 | `concepto` | Idea, programa y esquema en corte (grilla CSS). |

Los textos (medidas, superficies, KPI) están **escritos a mano en el HTML**; no se calculan a partir de la geometría.

### Planos (SVG)

- Se dibujan por código, no hay archivos SVG. Una función por plano: `planPB()`, `planPA()`, `corte()`, `vista()`.
- **La unidad del SVG es el metro**: el `viewBox` está en metros y los grosores/tipografías son decimales chicos (`stroke-width:.02`, `font: .25px`).
- Helpers: `R` (rect), `L` (línea), `C` (círculo), `P` (path), `PG` (polígono), `T` (texto), `dimH`/`dimV` (cotas, que calculan el texto solas si no se les pasa etiqueta), `ring` (anillo de muros), `winTop`/`winBot`/`winX` (ventanas), `bed`, `person`, `level` (marca de nivel).
- Constantes: `LEN=10.3`, `WID=5.6`, `T_=0.15`.

**Coordenadas de planta:** `x` = largo, de `0` (frente vidriado) a `10,30` (fondo). `y` = ancho, de `0` (lado cocina) a `5,60` (lado escalera). El deck queda en `x` negativo. En corte y vista, la altura va en `y` **negativo** (el SVG crece hacia abajo): la cumbrera está en `y = -6.65`.

### Modelo 3D (three.js r128)

**Coordenadas del mundo** (la casa está centrada en el origen):

- `x` = largo: frente vidriado en `−5,15`, fondo en `+5,15`. El río está hacia `−x`, la ladera hacia `+x`.
- `z` = ancho: lado cocina en `−2,8`, lado escalera en `+2,8`.
- `y` = altura: piso terminado en `0`, terreno en `−0,45`.

**Conversión plano → 3D:** `x3d = xPlano − 5,15` y `z3d = yPlano − 2,8`.

Bloques del IIFE, en orden:

1. **Renderer, cámara, OrbitControls.** Sombras PCF suaves, salida sRGB, tone mapping ACES.
2. **Texturas procedurales** en canvas (`canvasTex`): chapa, madera, suelo. No hay archivos de textura. Usan un generador pseudoaleatorio con semilla (`rnd`), así que la escena es **determinística**: cambiar el orden o la cantidad de llamadas a `rnd()` mueve todo lo que se genera después (árboles, libros, pasto).
3. **Materiales:** objeto `M` (generales) y `MX` (interior).
4. **Helpers de geometría:** `box` (centro + tamaño), `boxW(x0,x1,y0,y1,z0,z1,mat)` (caja por sus límites, el más usado), `woodBox` (igual pero con textura de madera a escala), `cyl`, `wall` (muro de dos capas, chapa afuera y madera adentro, extruido desde un contorno con huecos), `rectWin`, `bar`, `plant`, `bookRow`.
5. **Casa** (todo cuelga del grupo `house`): muros laterales `wallA`/`wallB`, hastiales `front`/`back`, piso, platea, deck, techo (`roofParts`), y después el interior por ambiente: entrepiso y baranda, escalera, tabiques, cocina, comedor, living, salamandra, dormitorios, baño, sillones del deck.
6. **Entorno:** terreno con `hGround(x,z)` (plano adelante, ladera atrás), agua, playa, árboles (`tree`, `coihue`), cordillera (objeto `MTN`: heightfield con ruido, color por vértice, nieve, bruma propia por shader), cielo degradé, pasto instanciado, piedras.
7. **Conversión de color:** un `scene.traverse` pasa todos los colores hex de sRGB a lineal, porque r128 no lo hace solo. Cualquier material creado **después** de ese bloque necesita convertir su color a mano.
8. **Luces** y `setMode('dia'|'tarde')`: sol, hemisférica, luces puntuales interiores, niebla, cielo, emisivos de lámparas y fuego.
9. **Vistas:** objeto `views` con `{p: posición de cámara, t: target, cut: bool, l: etiqueta}`. `goView(k)` anima la cámara. `cut:true` (vista `corte`) oculta `wallB`, la mitad `+z` del techo y la protección de la salamandra para ver el interior como maqueta.
10. **Loop** de render y `ResizeObserver`.

Para **agregar una vista**: sumar una entrada en `views` y un `<button class="vbtn" data-v="clave">` en `#vbar`.

---

## 6. Inconsistencias conocidas (leer antes de tocar)

### Exploración: techo a un agua (solo en el modelo 3D)

El visor 3D ya no muestra el techo a dos aguas: explora un **techo a un agua** en **dos variantes**, que se eligen con las pestañas `#vartabs` arriba del visor (un solo visor, una sola escena; la cámara no se mueve al cambiar, para comparar):

| Variante | Clave (`V`, `?var=`) | Cómo cae el techo | Planta alta |
|---|---|---|---|
| **Caída Contrafrente** | `cf` | Del frente vidriado hacia el fondo (en `x`). | Cama al fondo, bajo la parte baja del techo. |
| **Caída Lateral** | `lat` | De costado (en `z`): del lado cocina (`−z`, alto) al lado escalera (`+z`, bajo). | Reorganizada: escritorio y paso del lado alto, con una ventana apaisada nueva en ese muro; cama con la cabecera contra la pared baja; guardado bajo en el rincón; ventana del contrafrente corrida hacia el lado alto. |

Cada variante tiene tres controles (sliders sobre el visor) y guarda sus propias medidas en `PV.cf` / `PV.lat` (`P` apunta a la activa; valores por defecto en `DEFS`):

| Variable | Rango | En `cf` (por defecto) | En `lat` (por defecto) |
|---|---|---|---|
| `P.hf` | 3,50–7,00 | Altura del frente (5,60) | Altura lado cocina (5,60) |
| `P.hb` | 2,40–6,00 | Altura del contrafrente (3,20) | Altura lado escalera (3,80) |
| `P.ex` | 2,65–6,75 | Borde del entrepiso (5,15) | Borde del entrepiso (5,15) |

Las alturas van del piso terminado a la cara inferior del techo. `roofY(x)` da esa altura en `cf`, `roofZ(z)` en `lat`, y `roofAt(x,z)` en la variante activa.

- La **planta baja es la misma en las dos variantes**, incluida la escalera marinera. En `lat` la escalera llega al entrepiso por el lado bajo (1,99 m libres con las medidas por defecto); la lectura de resultados lo muestra y avisa si baja de 1,80.
- `buildDyn()` tiene una rama por variante para la envolvente (muros, frente, contrafrente, techo) y otra para los muebles de arriba; entrepiso, baranda, escalera, caño y lámparas son comunes.
- El entrepiso está fijo en **+2,20** (`EP`, con `EPT=0,15` de espesor: quedan 2,05 libres abajo). La planta baja no cambia.
- Todo lo que depende de esas medidas (muros, techo, entrepiso, baranda, escalera, caño, lámparas, muebles de arriba, figuras de 1,80 m) se arma en `buildDyn()` dentro del grupo `dyn`, y se rearma entero en cada cambio. El resto de la casa es fijo.
- `buildDyn()` solo puede usar materiales de `M`/`MX` creados antes de la conversión de color (bloque 7).
- **Planos, textos, KPI y tabla de superficies siguen describiendo la versión a dos aguas** (cumbrera +6,65, entrepiso +2,70). Es una exploración: cuando el autor elija variante y medidas hay que actualizarlos. Los bloques 5 y 9 de la lista de arriba describen la versión anterior en lo que toca a techo, hastiales y `roofParts`.

### Escalera y salamandra

El modelo 3D evolucionó más que los planos y los textos. Además del techo, hoy **no coinciden** en dos puntos:

| Elemento | Modelo 3D (lo más nuevo) | Planos SVG y textos (quedaron viejos) |
|---|---|---|
| **Escalera** | Vertical tipo marinera (~75°), pegada al borde del entrepiso, en `z` 1,35–1,81. Donde iba la escalera vieja ahora hay una biblioteca baja. | "Escalera-mueble" de 14 escalones a lo largo de la pared, con guardado abajo. Aparece en `planPB`, `planPA`, `corte`, en "Programa" y en "Para la próxima vuelta". |
| **Salamandra** | Entre la escalera y la pared lateral, casi bajo el borde del entrepiso (`x=0,2`, `z=2,27`); el caño atraviesa el entrepiso. En la esquina del frente quedó un sillón de lectura. | En la esquina del frente, lado escalera (plano: `x=0,8`, `y=4,75`), con el caño dibujado ahí en planta alta, corte y vista. |

El historial de commits indica que el 3D es la versión vigente, pero **confirmar con el autor** cuál es la decisión antes de "corregir" los planos.

Otros detalles a saber:

- Las medidas se repiten en tres lugares (texto HTML, JS de planos, JS del 3D). Si cambia una dimensión hay que tocar los tres.
- En el 3D el hastial del fondo está en `x=5,0` y el entrepiso llega hasta ahí; en plano el interior llega a `10,15`. Son equivalentes (5,0 + 5,15).
- El terreno 3D usa una malla de 300×300 y la cordillera una de 300×480, más ~5200 matas de pasto instanciadas: en equipos modestos carga lento.

## 7. Pendientes definidos por el autor

De la sección "Para la próxima vuelta" de la página:

1. Medidas del lote y ubicación del río respecto del acceso.
2. Norte: hacia dónde mira el frente vidriado, para ajustar ventanas laterales y aleros.
3. Retiros y línea de ribera (consultar municipio y DPA).
4. Definir la escalera (ver inconsistencia de arriba).
5. Frente: todo chapa, o frente retirado 1 m y revestido en madera con porche cubierto.
6. Presupuesto: cómputo por rubros.

## 8. Convenciones para seguir trabajando

- Mantener **un solo archivo** (`index.html`) sin paso de build, salvo que el autor pida otra cosa.
- Todo el contenido visible va en **español rioplatense** ("arrastrá", "usá").
- Las medidas se muestran con **coma decimal** (helper `f2`).
- No subir de versión de three.js sin revisar: el código usa la API de r128 (`outputEncoding`, `THREE.sRGBEncoding`, `examples/js`), que cambió en versiones posteriores.
- Los planos y renders son esquemáticos; la página lo aclara en el pie y en el rótulo de los planos, y esa aclaración debe quedar.

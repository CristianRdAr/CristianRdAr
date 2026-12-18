# Design System — Perfil de GitHub de Cristian

Mini guía de diseño para mantener la coherencia visual del README y de futuros assets.
Regla de oro: **fondo claro, tarjetas tipo bento, acentos puntuales, sin ruido.**

## 1. Paleta

| Rol | Hex | Uso |
| --- | --- | --- |
| Fondo de página / asset | `#FAFAF7` | Fondo crema de los SVG y de las secciones. |
| Superficie de tarjeta | `#FFFFFF` | Tarjetas bento, chips de estado, píldoras. |
| Borde suave | `#E7E5DE` | Contorno de tarjetas y de los SVG (1 px). |
| Borde de chip | `#E3E1DA` | Contorno de chips/píldoras de tecnología. |
| Tinta principal | `#17202A` | Titulares, nombre, títulos de tarjeta. |
| Tinta secundaria | `#1F2937` | Texto de rol, chips y filas de contenido. |
| Texto terciario | `#6B7280` | Descripciones, overlines, pies de tarjeta. |
| Acento primario (teal) | `#0E7C66` | Estructura: flechas, números de paso, etiquetas `CAPA 0x`, resultados (`Nativo`, `B2`). |
| Tinte teal | `#E6F2EF` | Fondo de círculos numerados. |
| Acento secundario (ámbar) | `#E8A33D` | **Detalles puntuales**: un punto por asset (junto al overline) y la píldora "Formación DAW". |
| Tinte neutro | `#F1F3F5` | Fondo de chips de tecnología y de nodos del diagrama. |
| Línea sutil | `#EFEDE7` / `#E9E7E0` | Separadores internos y retícula de fondo del banner. |

Regla de acento: **máximo un elemento ámbar por asset, salvo el banner que admite dos** (punto junto al overline y píldora "Formación DAW"); el teal marca estructura y acciones.

## 2. Tipografía

- **Sans (todo el contenido):** `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif`
- **Mono (etiquetas técnicas, números):** `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`
- **No** se usan fuentes externas (`@import`, Google Fonts): GitHub serviría el SVG dentro de `<img>` y rompería.

Escala usada:

| Nivel | Tamaño | Peso | Ejemplo |
| --- | --- | --- | --- |
| Display | 80 px | 700 | "Cristian" (banner) |
| Título de sección | 30 px | 700 | "Tecnologías organizadas por capas" |
| Título de tarjeta | 26 px | 700 | "Frontend" |
| Rol | 28 px | 500 | "Desarrollador Web Fullstack" |
| Título de paso | 18 px | 700 | "Planificar" |
| Cuerpo | 15–16 px | 400 | Descripciones y chips |
| Pie de tarjeta | 13–13.5 px | 400 | "Componentes, estilos…" |
| Overline mono | 11–13 px, `letter-spacing` 1.5–2 | 400 | `STACK TÉCNICO`, `CAPA 01` |

## 3. Espaciado y radios

- Base 8 px: **8 / 16 / 24 / 32 / 40 / 48**.
- Padding interno de tarjeta: 24 px (horizontal), 20–32 px (vertical).
- Separación entre tarjetas bento: **20 px**; entre tarjetas del workflow: **16 px**.
- Radios: **24 px** contenedor SVG, **20 px** tarjeta bento, **16 px** tarjeta secundaria, **19 px** chip (píldora completa), **10 px** nodo de diagrama.
- Márgenes exteriores de contenido dentro de un SVG: 40–64 px.

## 4. Assets

| Archivo | Dimensiones | Contenido | Dónde se usa |
| --- | --- | --- | --- |
| `assets/banner.svg` | 1200 × 400 | Nombre, rol, ubicación, píldoras (Madrid, DAW) + mini-tarjetas de arquitectura (UI·API·DB) e idiomas | Cabecera del README del repositorio `<usuario>/<usuario>` |
| `assets/stack-bento.svg` | 1200 × 544 | 4 tarjetas bento por capa con chips de tecnología | Sección "Stack" |
| `assets/workflow.svg` | 1200 × 340 | 4 pasos: Planificar → Construir con Git → Revisar y documentar → Iterar | Sección "Mi forma de trabajar" |

Uso en el README (Markdown simple, igual que el resto del perfil; máximo 100 % de ancho):

```markdown
![Cristian — Desarrollador Web Fullstack en Madrid: stack por capas, idiomas y arquitectura UI, API y base de datos](./assets/banner.svg)
```

## 5. Reglas técnicas de los SVG

1. Sin `<script>`, sin eventos inline (`onload`, `onclick`), sin `<foreignObject>`, sin `@import`.
2. Siempre `width`, `height` y `viewBox` explícitos.
3. Todo el texto en elementos `<text>` con fuentes de sistema.
4. Escapar `&` como `&amp;`, `<` como `&lt;`, `>` como `&gt;`.
5. Verificar que ningún texto supera el ancho de su tarjeta (aprox. `caracteres × tamaño × 0.55–0.6`).
6. Legible en GitHub Light y GitHub Dark: cada SVG lleva fondo propio claro y borde `#E7E5DE` definido.
7. Sin imágenes rasterizadas, sin logos de terceros, sin barras de porcentaje de habilidades ni contadores.

## 6. Reglas de contenido

- Idioma: **castellano** en todo el contenido visible.
- Sin etiquetas tipo "Open to Work" ni mensajes de búsqueda de empleo.
- Stack por capas reales (Frontend / Backend / Bases de datos / Control de versiones), sin porcentajes.
- Un solo acento ámbar por asset (dos como máximo en el banner) y máximo 4–6 chips por tarjeta.

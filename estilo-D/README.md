# Aswang navideño, estilo D (Luces de árbol)

En cada vista previa, la fila de arriba es el **original** y la de abajo el **estilo D**. Cuando la animación tiene murciélagos, la columna izquierda los muestra y la derecha no.

## Paleta final (opción 2, "Terciopelo de árbol")

| Parte | Color |
|---|---|
| Pelo | Verde pino |
| Corona | Estrella dorada de árbol, con destello |
| Estrellas del pelo y bombillas | Luces de colores que se encienden y apagan |
| Sujetador | Burdeos |
| **Falda** | **Verde pino oscuro con borde dorado** |
| **Mangas** | **Burdeos** |
| **Cola** (sale de la falda) | **Verde pino oscuro con borde dorado, igual que la falda** |
| Guante de la mano | Burdeos, continuación de la manga |
| Puntas de las garras | Gris metálico claro original |
| Sombras negras dentro de la ropa | Burdeos o verde casi negro, según la prenda |
| Medias | Verde bosque |
| Murciélagos | Dorados |

Las otras opciones que se compararon están en [`opciones-falda-mangas/`](opciones-falda-mangas/README.md).

Corrección de cola y mangas, con antes y después: [`correccion-cola-mangas/`](correccion-cola-mangas/README.md).

**Partes que conservan el color original a propósito:** el adorno gris de la cabeza, el tapón y el cristal de la poción, y las puntas metálicas claras de las garras.

---

## 00. Idle

![Idle](00_idle/idle_preview.gif)

Hoja: [`idle_sheet.png`](00_idle/idle_sheet.png) · [x4](00_idle/idle_sheet_x4.png) · [fondo magenta](00_idle/idle_sheet_magenta.png)
Frames de 64 × 68 px, 8 frames. Fila 1 con murciélagos, fila 2 sin murciélagos.

---

## 01. Descended

![Descended](01_descended/descended_preview.gif)

- En el frame 1 la estrella está girada 25° para seguir la cabeza inclinada.
- En la pose agachada, los brazos y el pecho se separaron a mano.

Hoja: [`descended_sheet.png`](01_descended/descended_sheet.png) · [x4](01_descended/descended_sheet_x4.png) · [fondo magenta](01_descended/descended_sheet_magenta.png)
Frames de 58 × 59 px, 2 frames. Fila 1 con murciélagos, fila 2 sin murciélagos.

---

## 02. Commanding

![Commanding](02_commanding/commanding_preview.gif)

- El brazo que señala lleva la manga burdeos y la garra metálica gris.
- La estela de movimiento del brazo toma el burdeos de la manga.

Hoja: [`commanding_sheet.png`](02_commanding/commanding_sheet.png) · [x4](02_commanding/commanding_sheet_x4.png) · [fondo magenta](02_commanding/commanding_sheet_magenta.png)
Frames de 57 × 55 px, 6 frames, sin versión con murciélagos.

---

## 03. Victory

![Victory](03_victory/victory_preview.gif)

- Las bombillas de las coletas siguen el movimiento del pelo.
- La poción sigue roja y el frasco vacío conserva su cristal blanco.

Hoja: [`victory_sheet.png`](03_victory/victory_sheet.png) · [x4](03_victory/victory_sheet_x4.png) · [fondo magenta](03_victory/victory_sheet_magenta.png)
Frames de 52 × 56 px, 14 frames, sin versión con murciélagos.

---

## 04. Flying (ronda 3)

![Flying](04_flying/flying_preview.gif)

- En esta animación los murciélagos la llevan volando, por eso solo existe la versión con murciélagos. Todos pasan a dorado.
- La estrella está **girada 45°** porque en el vuelo la cabeza va muy inclinada hacia delante.
- Los brazos abiertos llevan manga burdeos y garras grises. El pecho, la falda y las medias siguen la paleta final.

Hoja: [`flying_sheet.png`](04_flying/flying_sheet.png) · [x4](04_flying/flying_sheet_x4.png) · [fondo magenta](04_flying/flying_sheet_magenta.png)
Frames de 56 × 61 px, 8 frames, una sola fila.

---

## 05. Long Range Attack (ronda 3)

![Long Range Attack](05_long_range/long_range_preview.gif)

- **Fila 1, Preparación (2 frames):** en el primer frame está agachada y la estrella va girada 40°. En el segundo ya adopta la pose de disparo.
- **Fila 2, Bucle (8 frames):** el brazo derecho estirado lleva manga burdeos y garra gris. La cola apunta hacia atrás en verde pino con borde dorado.
- Los dos grupos comparten el mismo tamaño de frame y la misma posición, así que la preparación enlaza con el bucle sin saltos.
- La vista previa reproduce la preparación una vez y luego el bucle dos veces.

Hoja: [`long_range_sheet.png`](05_long_range/long_range_sheet.png) · [x4](05_long_range/long_range_sheet_x4.png) · [fondo magenta](05_long_range/long_range_sheet_magenta.png)
Frames de 55 × 55 px. Fila 1 preparación, fila 2 bucle.

---

Los tiempos de los GIF son solo para la vista previa, no son los del juego.

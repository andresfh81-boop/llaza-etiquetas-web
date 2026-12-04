# Etiquetas de corte Llaza (web)

App para generar e imprimir etiquetas de marcaje a partir de una hoja de
corte de Llaza en PDF. Funciona **entera en el navegador**: no hay ningún
servidor, el PDF no sale de tu ordenador o móvil.

Es la versión "instalable" de la app, hermana de
[llaza-etiquetas](https://github.com/andresfh81-boop/llaza-etiquetas) (la
versión de escritorio con Flask). Pensada para abrirse desde cualquier
móvil u ordenador, en cualquier wifi, sin instalar Python ni nada.

## Cómo se usa

Abre la dirección publicada (GitHub Pages) desde el móvil o el ordenador
que sea. En el móvil, con "Añadir a pantalla de inicio" queda como un
icono más, igual que una app instalada.

1. Subir PDF de hoja de corte (eligiéndolo o arrastrándolo sobre el
   botón), o "Crear etiqueta genérica" para marcajes sueltos sin nº de
   pedido.
2. Revisar / editar la lista de marcajes detectados.
3. Elegir formato de etiqueta, disposición, color (rojo, azul, verde,
   amarillo o negro) y tamaño.
4. 👁 Vista previa → 🖨 Imprimir (o "Guardar como PDF" desde el diálogo
   de impresión del navegador).

Si el PDF trae "COLOR ESTRUC: NNNN", "COLOR LAMAS: NNNN" y/o
"DIMENSIONES: A x B mm", esos datos se detectan solos (y también se
pueden escribir o corregir a mano, por ejemplo en una etiqueta
genérica):
- El color de estructura y el de las lamas salen juntos, a la derecha
  de cada etiqueta, del mismo tamaño que el nº de hoja: "7416 / 9016"
  (o un solo número si son el mismo RAL).
- La medida de la pérgola sale junto al nº de hoja, algo más pequeña.

La pestaña "✉ Sobre" imprime una etiqueta para el sobre de envío: una
palabra grande (UMARA, editable), el nº de pedido, opcionalmente
"PLANO PÉRGOLA", la medida y los dos RAL. La página es del tamaño del
sobre elegido (C4, B5, 175×229 o C5), no un A4.

### Formato nuevo Umara (todo el pedido en un PDF)

Desde diciembre de 2026 el pedido llega en un único PDF (planta, alzados,
plano detalle, canalones, soportes, bases, taladros, plano eléctrico y, al
final, la HOJA DE CORTE). La app lo reconoce sola: lee las pegatinas solo de
las páginas de la hoja de corte, y del cajetín del plano saca la
motorización («MOTORIZACIÓN: CHERUBINI») y los accesorios para marcar las
centrales de luces, igual que con el plano del cliente. El color se lee
también con el formato «COLOR ESTRUC: RAL 9416 …» y el nº de pedido con
«Pedido 54007841».

### Plano del cliente

Si junto a la hoja de corte se sube el plano que se manda al cliente (el que
trae en el cajetín «ELECTRONICA:» y «ACCESORIOS:»), se marcan solas las
pegatinas de la central de cada luz que lleve (LED PERIMETRAL → `CTRAL LED
PERIMETRAL`, LED en lamas → `CTRAL LED LAMA`, focos → `CTRAL FOCO`). Con
electrónica **Cherubini** no se marca el transformador; con **Somfy, Teleco**
y las demás, también el `TRANSF.` de esa luz. Se puede desmarcar a mano.

### Pestaña «☑ Checklist»

Checklist de la caja para marcar con el boli: una línea por cosa (CLIPS,
TORNILLOS ½ LAMA, PLETINA REFUERZO, BOLSA EXTRA, BANDA BUTILO, PINTURA RETOQUE,
ESQUINEROS INGLETE, ESQUINEROS LED, INSTRUCCIONES, PLANO, PLANO DETALLE), cada una con un cuadrado a
la izquierda. Formato 4 por hoja (2×2 en un A4). Dos modos:
- **Por orden de trabajo:** arriba el nº de OT, la medida y el RAL de la hoja de corte.
  Sale 1 etiqueta (solo hace falta una).
- **Genérico:** sin datos, con «OT: ____» para escribirlo a mano. Se abre directamente
  con el botón «☑ Checklist genérico» de la portada, sin subir PDF. Salen 4, la hoja entera.

Las líneas se pueden cambiar, quitar o añadir; «Lista de siempre» vuelve a las 11 de serie.
La letra se ajusta sola al alto y ancho de la etiqueta.

Con la casilla «Añadir el checklist a las pegatinas» (en esta pestaña y en la de
pegatinas) sale además como una etiqueta más al final de las pegatinas de la hoja
de corte, en su mismo formato, para aprovechar la hoja (pensado para el de 4 por hoja).

## Diferencias con la versión de escritorio

- No genera un `.docx`: se imprime directamente desde la vista previa
  (o se guarda como PDF desde el propio diálogo de impresión).
- No hay "configuración estándar": cada hoja empieza siempre con los
  mismos ajustes por defecto (formato 21, horizontal, rojo, letra
  automática) y se cambian ahí mismo si hace falta.

## Estructura

```
index.html            La app entera (las 2 pantallas: portada y revisar)
static/extractor.js   Extracción de marcajes y color de estructura del PDF con pdf.js (equivalente a nucleo/extractor.py)
static/app.js         Lógica de la app (listas, vista previa, impresión, arrastrar y soltar)
static/estilo.css     Estilos
vendor/pdfjs/         Librería pdf.js (vendorizada, sin depender de ningún CDN)
manifest.json, sw.js  Convierten la página en una PWA instalable
```

## Desarrollo local

No hace falta ningún servidor especial, cualquier servidor de ficheros
estático vale, por ejemplo:

```bat
python -m http.server 8000
```

y abrir `http://localhost:8000`.

## Publicar en GitHub Pages

Con el repositorio subido a GitHub: **Settings → Pages → Source: Deploy
from a branch → main / (root)**. La URL queda en
`https://<usuario>.github.io/<repositorio>/`.

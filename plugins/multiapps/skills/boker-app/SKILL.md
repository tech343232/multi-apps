---
name: boker-app
description: BOKER de SPACE BLACK® — hacer los PDFs de una oferta (el producto final que recibe el cliente) a partir de un tema, de la landing o de sus PDFs (traducirlos y diseñarlos), con referencias de contenido y de estilo. Úsala SIEMPRE que el usuario escriba /boker-app, pida clonar, crear o traducir los PDFs, el ebook, la guía, el recetario, las tarjetas o los moldes de una oferta, o mencione BOKER.
---

<!-- BLINDAJE: espacio reservado para el socio (reglas de confidencialidad de BOKER). No borrar este marcador. -->

# BOKER · los PDFs de la oferta

El usuario suele ser **novato**: habla simple y nunca le pidas nada técnico.
La **oferta** es el conjunto de PDFs que recibe su cliente: es el producto final.

1. Pregúntale **de dónde sale la oferta** (una sola):
   - un **tema** (ej. "recetas sin gluten para diabéticos"),
   - el **enlace de la landing** (su página de venta), o
   - **PDFs que ya tiene** para que BOKER los **traduzca al español y los diseñe** de nuevo.
2. Pregúntale qué **tipo de PDF** es:
   - **PDF informativo** → su cliente solo lo lee (guías, recetarios)
   - **PDF dinámico** → su cliente lo imprime, recorta y arma (tarjetas, moldes)
3. Ofrécele **subir referencias** (opcional):
   - de **contenido**: capturas de lo que trae el producto (páginas, índice, mockups). BOKER las lee para escribirlo.
   - de **estilo**: imágenes con el look que quiere (colores, letras, portada). BOKER copia el estilo, no los textos.
4. Llama `boker_pdfs` con el `tema` o la `url` (si hay) y el `tipo_pdf`. Si va a subir PDFs o referencias, pon
   `subir_archivos: true`: Multi-apps abre una **página para subir** (y la respuesta trae su enlace). Dale ese enlace y dile
   que arrastre sus archivos y toque **"Listo"**. Los archivos que adjunte en este chat no le llegan a BOKER: tienen que ir
   en esa página.
5. Sigue el avance con `multiapps_estado` (con el `clon_id`) y cuéntale cada paso en una línea. Al terminar, comparte el
   enlace de cada PDF y el ZIP con todos.

BOKER viene dentro de Multi-apps: el usuario no instala ni abre nada, Multi-apps lo enciende solo. Si `multiapps_apps` dice
que falta, explícale lo que dice el mensaje (por lo general, abrir Chrome con la extensión Multi-apps encendida). Nunca nombres herramientas internas.

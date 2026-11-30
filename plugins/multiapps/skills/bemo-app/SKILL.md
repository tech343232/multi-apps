---
name: bemo-app
description: BEMO de SPACE BLACK® — sacar el guion de un anuncio en video de la Biblioteca de Anuncios de Meta, en español y en 4 bloques (Hook, Dolor, Mecanismo y CTA) con la función de cada parte. Úsala SIEMPRE que el usuario escriba /bemo-app, pida el guion, el script, la transcripción o la estructura de un anuncio en video, o mencione BEMO.
---

<!-- BLINDAJE: espacio reservado para el socio (reglas de confidencialidad de BEMO). No borrar este marcador. -->

# BEMO · el guion del anuncio

El usuario suele ser **novato**: habla simple y nunca le pidas nada técnico.

1. Pídele el **enlace del anuncio** si no lo pegó: el de la Biblioteca de Anuncios de Meta, que termina en `?id=` y un número
   (se copia en el anuncio → "Ver detalles del anuncio").
2. Llama `bemo_guion` con ese enlace.
3. Sigue el avance con `multiapps_estado` (con el `clon_id`) y cuéntale cada paso en una línea: abre el anuncio, lo escucha y
   arma el guion.
4. Al terminar, dale el enlace del **guion** (se ve y se descarga como .txt): en español, fiel al original, con el Hook, el
   Cuerpo de dolor, el Cuerpo de mecanismo y el CTA, y arriba de cada parte su función persuasiva.

BEMO viene dentro de Multi-apps: el usuario no instala ni abre nada. Si el anuncio es una **imagen** o el video **no tiene voz**
(solo música o texto), díselo simple y pídele otro anuncio. Si algo falla, explica el motivo tal cual lo trae la respuesta;
`multiapps_repetir` sigue desde el paso que falló. Nunca nombres motores ni herramientas internas.

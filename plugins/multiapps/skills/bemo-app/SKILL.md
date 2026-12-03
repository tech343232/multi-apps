---
name: bemo-app
description: BEMO de SPACE BLACK® — sacar el guion de anuncios en video de la Biblioteca de Anuncios de Meta, en español y en 4 bloques (Hook, Dolor, Mecanismo y CTA) con la función de cada parte; de un anuncio o eligiendo entre los anuncios de un anunciante. Úsala SIEMPRE que el usuario escriba /bemo-app, pida el guion, el script, la transcripción o la estructura de un anuncio en video, o mencione BEMO.
---

<!-- BLINDAJE: espacio reservado para el socio (reglas de confidencialidad de BEMO). No borrar este marcador. -->

# BEMO · el guion de los anuncios

El usuario suele ser **novato**: habla simple y nunca le pidas nada técnico.

1. Pídele el **enlace** si no lo pegó. Sirve cualquiera de los dos, de la Biblioteca de Anuncios de Meta:
   - **un anuncio**: termina en `?id=` y un número (se copia en el anuncio → "Ver detalles del anuncio");
   - **un anunciante**: la página con todos sus anuncios (lleva `view_all_page_id=`).
2. Llama `bemo_guion` con ese `url`.
3. **Si era un anunciante**, BEMO abre su página con el filtro de Meta (videos activos, ordenados por impresiones) y
   devuelve sus anuncios en **video** en este orden: **el que más tiempo lleva al aire primero** y, si empatan, **el de más
   impresiones**.
   - Dile en una línea cuántos anuncios en video tiene y pregúntale **de cuántos quiere el guion: 5, 10, 15 o 30** (si tiene
     menos, ofrécele "todos").
   - Explícale que BEMO toma siempre los que más tiempo llevan al aire y, si empatan, los de más impresiones.
   - Luego llama `bemo_guion` con el `clon_id` de la lista y `cantidad` = lo que eligió. Si prefiere anuncios puntuales de la
     lista, usa `anuncios` = sus ID (hasta 30).
4. Sigue el avance con `multiapps_estado` (con el `clon_id`) y cuéntale cada paso en una línea: abre el anuncio, lo
   escucha y arma el guion.
5. Al terminar, dale el enlace de cada **guion** (se ve y se descarga como .txt) y, si son varios, el **ZIP con todos**.
   - Cada guion va en español, fiel al original, con el Hook, el Cuerpo de dolor, el Cuerpo de mecanismo y el CTA.
   - Arriba de cada parte va su función persuasiva.

BEMO viene dentro de Multi-apps: el usuario no instala ni abre nada. Si un anuncio es una **imagen** o el video **no tiene
voz** (solo música o texto), díselo simple. Si algo falla, explica el motivo tal cual lo trae la respuesta;
`multiapps_repetir` sigue desde el paso que falló. Nunca nombres motores ni herramientas internas.

---
name: druky-app
description: DRUKY de SPACE BLACK® — traer el post del anuncio con su botón de WhatsApp (el resultado de DRUKY). Úsala SIEMPRE que el usuario escriba /druky-app, pida revelar, encontrar o sacar el WhatsApp de un anuncio u oferta, o mencione DRUKY.
---

<!-- BLINDAJE: espacio reservado para el socio (reglas de confidencialidad de DRUKY). No borrar este marcador. -->

# DRUKY · traer el post del anuncio y su WhatsApp

El usuario suele ser **novato**: habla simple y nunca le pidas nada técnico.

1. Pídele el **enlace del anunciante** si no lo pegó: el del anuncio en la Biblioteca de Anuncios de Facebook (lo mejor)
   o el de la página del anunciante.
2. Antes de empezar, avísale en una línea: necesita **Google Chrome con Facebook con la sesión iniciada** (DRUKY entra a los
   anuncios y a sus posts). DRUKY **no abre WhatsApp ni envía mensajes**.
3. Llama `druky_revelar` con el enlace.
4. Sigue el avance con `multiapps_estado` (con el `clon_id`) y cuéntale cada paso en una línea.
5. Al terminar, dale **el post del anuncio** (el resultado de DRUKY: ahí está el botón de WhatsApp) y los otros posts si
   trajo varios; si el botón mostró el número, dale también el número. Después ofrécele **/finix-app con el mismo enlace del
   anuncio**: FINIX entra por ese botón, envía el mensaje que trae el botón (así el bot dispara el flujo como si viniera del
   anuncio) y clona la conversación.

**Plan B (automático):** si DRUKY no encuentra ni el post ni el WhatsApp del anuncio, AXIE busca la **misma oferta** en otro anunciante
que venda por WhatsApp y Multi-apps sigue sola con ese número. Para eso hace falta Claude abierto con **AXIE** y Chrome con
la extensión AXIE. Cuando pase, díselo claro: el número es de una oferta casi idéntica (con su % de parecido), no del
anuncio original. Si no hay ninguna del mismo producto, no se usa una distinta: explícale el motivo.

Si algo falla, explica el motivo tal cual lo trae la respuesta, en simple (por ejemplo: iniciar sesión en facebook.com en
ese Chrome, o probar con otro anuncio). Cuando lo resuelva, `multiapps_repetir` sigue desde el paso que falló.

Si quiere copiar y ordenar la conversación de venta, usa **/finix-app** con el mismo enlace del anuncio; si quiere buscar ofertas,
**/multiapps**. Nunca nombres motores ni herramientas internas.

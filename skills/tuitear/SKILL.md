---
name: tuitear
description: Redacta o revisa tuits, hilos, citas y respuestas para @nuevasomosaguas en X. Úsala cuando pidan anunciar un laboratorio, una entrega de Substack, un libro de la biblioteca o un hito del proyecto, preparar un lote semanal o contestar y citar tuits ajenos.
---

# Tuitear desde @nuevasomosaguas

`@nuevasomosaguas` (`x.com/nuevasomosaguas`) es el escaparate público de la facultad, nunca el depósito del material. Todo lo duradero vive en `nuevasomosaguas.github.io`, `laboratorios-y-simulaciones` y `nuevasomosaguas.substack.com`. Cada publicación sigue la voz de `ESTILO.md` y `AGENTS.md`: frases cortas, castellano natural, rigor comprobado, cero humo y cero guerras culturales.

## 1. Leer la fuente antes de escribir

Nada de memoria. Antes de redactar un borrador, comprueba el material real:

- **Laboratorio:** lee `laboratorios-y-simulaciones/problemas/NN-slug/index.qmd`. Saca de ahí la paradoja, las cifras exactas que devuelve el código y la URL (`https://nuevasomosaguas.github.io/laboratorios-y-simulaciones/problemas/NN-slug/`).
- **Entrega de Substack:** lee `ns-substack/articulos/NN-slug/<slug>.md` y sus figuras en `imagenes/`.
- **Obra de la biblioteca:** consulta `website/biblioteca.bib`. Enlaza a `https://nuevasomosaguas.github.io/biblioteca.html#<clave>` solo si la obra pertenece al núcleo (tiene campo `estrato`); si está en el área secundaria, enlaza a su campo `cuelga`.
- **Respuesta o cita ajena:** lee el texto completo o la captura del hilo original antes de escribir. Si falta contexto, pídelo.

## 2. Formatos

| Formato | Cuándo usarlo | Qué lleva | Largo |
|---|---|---|---|
| **Anuncio de laboratorio** | Laboratorio nuevo o rescate semanal del catálogo | 1) Paradoja o dato que choca, sin reventar el final. 2) Qué mueve el lector en R en el navegador. 3) Enlace al laboratorio y lectura de respaldo. | 1 tuit o hilo de 3 |
| **Hilo de Substack** | Entrega quincenal de `ns-substack` | 1) Pregunta o cifra concreta + gráfico limpio (`somosaguas-ggplot2` o `somosaguas-makie`). 2–3) El mecanismo paso a paso. 4) Enlace al artículo con código y bibliografía. | Hilo de 3–4 tuits |
| **Cara a cara o cifra pública** | Enfrentar un libro con su crítica o revisar una cifra que circula | Tesis habitual o número del telediario, qué dice la fuente primaria y qué cambia en el mecanismo. | 1–3 tuits |
| **Cita de tuit ajeno** | Un hilo con tracción (en español o en inglés) toca un mecanismo, una cifra o un debate metodológico | Citar el tuit raíz en español con una idea cerrada y, si existe, una prueba del catálogo (cifra, captura, laboratorio o autor). Vive en tu muro y presenta la cuenta. | 1 tuit |
| **Respuesta directa** | Solo en tuits raíz en español, recientes y con movimiento real | Responde a la pregunta exacta del autor con una prueba tangible. Evita subrespuestas enterradas con cero alcance. | 1 tuit |

## 3. Reglas de oficio para X

- **Límite de 280 caracteres.** Cuenta los caracteres de cada tuit antes de entregarlo (en X cualquier enlace cuenta como 23 caracteres). Si propones un texto más largo, avisa y ofrece la versión recortada.
- **Abre por el choque, nunca por el rótulo.** Evita empezar por «Nuevo laboratorio:» o «Hilo sobre…». Arranca por la pregunta, la paradoja o la cifra que frena el dedo.
- **Enseña la obra, nunca la etiqueta.** En una cuenta pequeña nadie conoce todavía el proyecto. En lugar de prometer «una facultad cuantitativa», enseña piezas reales: «91 laboratorios de R ejecutables en el navegador con pruebas automáticas», «150 obras con sus réplicas críticas» o el número que sale al ejecutar el modelo.
- **Captura y enlace con cabeza.** Las páginas de `website` y `laboratorios-y-simulaciones` generan tarjeta Open Graph y Twitter Card. En hilos o respuestas competidas, pon una captura limpia (un gráfico o el laboratorio en el navegador) en el tuit principal y deja el enlace en el cierre del hilo o en una autorrespuesta inmediata si prefieres no frenar el alcance inicial.
- **Publica en español.** El perfil, la web y los laboratorios están en español. Si reaccionas a un hilo en inglés, cita el tuit raíz en español en tu propio muro en vez de dejar una respuesta corta en inglés.
- **Sin gancho barato.** Nada de ristras de emojis, numeraciones tipo «1/🧵», exclamaciones de venta («¡Brutal!», «Te va a sorprender»), hashtags de relleno ni peticiones de retuit.
- **Cero guerra cultural y cero troles.** Ningún partido por su nombre. Si alguien objeta con datos, código o fuentes, responde con el mismo rigor. Si provoca o pide credenciales sin argumentos, pasa de largo o contesta una sola vez con una prueba limpia y cierra.

## 4. Cómo entregar borradores y revisiones

- **Al redactar:** entrega siempre **dos opciones** salvo que pidan una sola: un hilo corto (2–3 tuits) y un tuit suelto, o dos ángulos distintos si es una respuesta o cita. Indica junto a cada tuit el **recuento de caracteres** (URL = 23) y qué **captura o gráfico** conviene adjuntar.
- **Al revisar tuits ya publicados:** si el responsable pasa una captura pidiendo opinión, evalúa cuatro puntos sin rodeos: blanco elegido (tuit raíz frente a subrespuesta, idioma y tracción), gancho y prueba tangible, erratas o palabras repetidas, y una reescritura lista para publicar.

## 5. Repaso antes de entregar

1. Cada cifra, año, autor y URL está comprobado en el archivo fuente o en su fuente primaria.
2. Cada tuit queda por debajo de 280 caracteres (URL = 23).
3. Sin erratas ni repeticiones por arrastre.
4. Sin claudismos de `ESTILO.md`: nada de «no es X, sino Y», «no solo X, sino también Y», «de forma/manera», «a través de», adverbios en `-mente` vacíos ni rayas `—`.
5. Números según `AGENTS.md`: coma decimal (`0,65`), porcentajes pegados (`50%`), millares con punto (`20.000`), años sin punto (`1985`).
6. Ninguna mención ni material procedente de `bootcamp-soluciones` ni de archivos locales privados.

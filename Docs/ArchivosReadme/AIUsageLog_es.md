# Registro de uso de IA

[English](AIUsageLog_en.md) | **Español**

Este registro muestra en qué partes de **Avisa** usamos IA, qué le pedimos y qué decidimos como equipo. Los prompts están en español. Son los principales, no todos, y algunos están acortados o corregidos para que se entiendan mejor.

## Contenido

1. [Resumen](#1-resumen)
2. [Hito 2: Benjamín Valenzuela](#2-hito-2-benjamín-valenzuela)
3. [Hito 2: Erick Soto](#3-hito-2-erick-soto)
4. [Hito 1](#4-hito-1)

---

## 1. Resumen

| Hito | Dónde se usó | Herramienta | Para qué | Quién la usó |
|---|---|---|---|---|
| 2 | Auditoría HAI | Claude | Entender las guías, auditar la funcionalidad IA y corregir el Figma. | Benjamín Valenzuela |
| 2 | Figma | Claude | Modificar las pantallas y agregar la funcionalidad IA. | Benjamín Valenzuela |
| 2 | Documentos del repositorio | Claude | Ordenar y traducir los documentos. | Benjamín Valenzuela |
| 2 | Alcance, flujos y low-fi | Claude | Armar el PDF de flujos y mejorar la foto de los bocetos. | Erick Soto |
| 2 | Presentación en Canva | Claude | Adaptar la plantilla y proponer las diapositivas. | Erick Soto |
| 2 | App demo para Android | Claude | Programar la demo a partir del Figma. | Erick Soto |
| 1 | Figma | Claude | Diseño en alta fidelidad y prototipo navegable. | Erick Soto |
| 1 | Presentación y anexos | OpenAI Codex | Preparar y simplificar el material del equipo. | Benjamín Valenzuela |

---

## 2. Hito 2: Benjamín Valenzuela

### 2.1. Auditoría HAI

Claude explicó las 18 guías de Amershi et al. y el instructivo del profesor. Benjamín revisó las propuestas y decidió cuáles se aplicaban en el Figma.

**Prompts principales**

> Además, para cuando tengamos que hacer la HAI, el profe dejó este instructivo, para que lo tengas en cuenta solamente.

> Crea una nueva página en el Figma, tanto para el modo oscuro como para el claro, y ponle que es versión con auditoría, así tienes el antes y el después.

> El texto de "parece ser" da 0 confianza al usuario, mejor deja "emergencia detectada", y además deja el "escuchamos".

> Quita el interruptor para apagar la escucha, no nos parece útil.

**Qué decidimos**

| Propuesta de Claude | Decisión del equipo |
|---|---|
| Mostrar lo que la app escuchó. | Aceptada. |
| Agregar un interruptor para apagar la escucha. | Rechazada: no nos pareció útil. |
| Cambiar “Emergencia detectada” por “Parece ser”. | Rechazada: daba poca confianza en una emergencia. |

### 2.2. Figma

Partimos del prototipo del Hito 1. Claude modificó las pantallas y agregó la funcionalidad IA, siguiendo los componentes y el estilo que ya tenía la app.

**Prompts principales**

> Ahora vamos con el paso 2 de las correcciones (imagen 1): reducir los pasos para alertar. Consideramos que la persona ya tiene la app instalada y ya se registró, así que el inicio de sesión no se toca. Lo que cambia es la emergencia, y hay que ajustar el Figma:
>
> 1. Quita de toda la app el rastro de la emergencia predeterminada.
> 2. Quita la diferencia entre mantener presionado y tocar una vez, porque existía por la emergencia predeterminada.
> 3. Ahora, al presionar el botón, se despliegan las opciones. Agrega un menú con el tipo de emergencia y, al elegir uno, muestra sus opciones, con una flecha o un botón para volver al menú anterior.
>
> Esas serían las modificaciones por ahora.

> La función de tocar me gusta, pero sería manteniendo presionado el botón de alertar: que entre en modo escucha y ahí la IA sugiera la opción adecuada, y salga en una ventana o menú de "¿aceptas esta sugerencia?". Si es así, pues envía la alerta como siempre nomás.
>
> Te autorizo, pero mantén el orden, la estructura y el estilo de la app, además del manejo de componentes.

> Quita la pantalla de confirmación. Que solo diga "emergencia detectada" con el tipo de emergencia, y que pase directo a alertar.

> Agrega el navbar del teléfono en la parte de abajo para simular un teléfono. Dime qué opinas de eso, porque creo que leí algo de eso en la retroalimentación.

> Encontramos un temita: cuando detecta la alerta después de la voz, no pregunta la ubicación. ¿Cómo podemos solucionarlo? Dime opciones.

> En el Figma, agrega la opción del micrófono en la pantalla de permisos, por favor. Se me había olvidado.

**Qué decidimos**

| Cambio | Decisión del equipo |
|---|---|
| **Menú de emergencias.** Se quitó la emergencia predeterminada y ALERTAR abre un menú. | Lo pidió el equipo para responder a la retroalimentación del Hito 1. |
| **Escucha.** Al mantener presionado ALERTAR, la IA detecta el tipo de emergencia. | Claude propuso un toque para hablar. Preferimos mantener presionado, para que el toque siga abriendo el menú. |
| **Sin pantalla de confirmación.** Se muestra “Emergencia detectada” y comienza la cuenta regresiva. | La primera versión pedía aceptar la sugerencia. La quitamos para no retrasar la ayuda. |
| **Barra del teléfono y botones.** Se agregó la barra inferior y se subieron los botones. | El equipo pidió la barra y relacionó el cambio con la retroalimentación del Hito 1. |
| **Ubicación solo si hace falta.** Se pregunta cuando la emergencia es en otro lugar. | El equipo notó el problema y eligió esta solución entre varias opciones. |
| **Permiso de micrófono.** Se agregó a la pantalla de permisos. | Claude lo propuso y el equipo pidió agregarlo, porque la escucha lo necesita. |

### 2.3. Documentos del repositorio

Claude hizo las versiones en inglés. Trabajamos por partes: Benjamín entregó las ideas y las definiciones, pidió correcciones y decidió qué quedaba.

**Prompts principales**

> Para nosotros, un terremoto es una emergencia desde el grado VII, porque hay daño estructural.

> Actualiza el README en inglés y crea el mismo README en español, con referencias a los documentos en español.

**Qué decidimos**

| Tema | Decisión del equipo |
|---|---|
| **Terremoto** | Definimos que es una emergencia desde el grado VII. |
| **README** | Pedimos tenerlo en inglés y en español, y que cada versión enlace a los documentos de su idioma. |

---

## 3. Hito 2: Erick Soto

### 3.1. Alcance, flujos y low-fi

Erick definió qué debía incluir el documento, entregó los bocetos y pidió los cambios. Claude lo guio, propuso los flujos y armó el PDF con sus textos y las pantallas del Figma. Los bocetos en papel son del equipo: Claude solo mejoró la luz, el contraste y la nitidez de la foto, sin redibujar nada.

**Prompts principales**

> Revisa cómo podemos agregar al repositorio el alcance, el flujo de navegación y los bocetos low-fi, y dame una guía paso a paso.

> Mejora la calidad de la foto de los bocetos low-fi, sin cambiar ninguna línea del dibujo.

> Rehaz el PDF en hoja A4, como un documento y no como una presentación.

**Qué decidimos**

| Tema | Decisión del equipo |
|---|---|
| **Bocetos** | Pedimos mejorar la foto sin cambiar ninguna línea del dibujo. |
| **Formato** | Rechazamos la versión con forma de presentación y pedimos una hoja A4. |

### 3.2. Presentación en Canva

Erick le entregó a Claude la plantilla de Canva, el Figma y las observaciones del profesor, para tener una idea de las diapositivas que convenía usar. Claude adaptó la plantilla, propuso los textos y tradujo las diapositivas. A partir de eso, Erick eligió entre opciones, pidió cambios y pulió la presentación.

**Prompts principales**

> https://www.figma.com/design/6XpdfYsHVRS0pW14QBO3e6/App-Emergencias-UX?node-id=0-1&t=fdxBuubbGcEPDhMo-1
>
> Este es un figma de mi aplicación de mi ramo de diseño de UX, requiero de acá investigues en este figma, NO PUEDES TOCAR NI MOVER NADA, solo debes ver y mirar bien su paleta de colores y orden, y colores y formas, letras, tipografías tamaños y grosores.
>
> Tomando todo eso en cuenta debes tomar el canva que te entregaré y con la plantilla que ya está colocada debes adaptar la plantilla, colores formas y todo lo demás, letras, grosores y tamaños, a todo lo que tenga que ver con el figma y así es una plantilla más cercana a lo que quiero, no tan lejano.
>
> Dame tus dudas, no puedes trabajar con dudas, dimelas y luego te entregaré el canva para que trabajes.

> podrías darme otra opción, quiero que te apegues más al diseño que te dí en canva, eso debes seguir, no inventes muchas cosas, quiero que al igual que el diseño base, lo sigas más, dame otra opción de diseño como ahora

> mueve al orden que correspondan las diapositivas, toma en cuenta para poder unir los temas correctamente pero que siga la rubrica, deja la última diapo para finalizar y para el pitch, adapta la última plana para eso

> vale, luego de esas 10 pantallas quiero que inicie el Pitch. Colocarás ciertas pantallas más, basate en el diseño de la presentación ya hecha, minimalista, esos colores, esas formas bien colocadas según se requiera siguiendo siempre el diseño ya colocado, será un pitch, no es necesario demasiado texto o algo así. Estos 4 temas deben estar en las diapositivas siguientes: Problema, Nuestra Solucion, Funcionalidades, Porqué deberían usarla. Ve dandome las dudas que tengas luego de revisar todo y antes de trabajar y así trabajas completo sin problemas

**Qué decidimos**

| Tema | Decisión del equipo |
|---|---|
| **Estilo** | Rechazamos la primera versión por alejarse de la plantilla y elegimos la segunda. |
| **Orden** | Pedimos ordenar las diapositivas según la pauta. |
| **Cierre** | Claude preparó 8 opciones y elegimos “Un botón basta”, por ser la más minimalista. |
| **Pitch** | Definimos los cuatro temas: problema, solución, funcionalidades y por qué usarla. |

### 3.3. App demo para Android

Claude programó la app a partir del Figma y de los documentos del repositorio. Usamos IA en esta parte porque es una demo: no necesitaba funcionar de verdad.

**Prompts principales**

> tomando en cuenta toda la info que tengas del proyecto requiero que comiences a pensar en como podría hacer.
>
> Crearás la aplicación, seguirás al pie de la letra el github, toma en cuenta los errores lo que pueda pasar, y así, usa solo pantallas del figma, están muchas contempladas, así que creo que no es necesario crear nada más nuevo, si ves que es necesario me lo dirás antes de seguir, ahora te toca revisar el figma y ver que esté todo lo que necesites. Para esto lo simularemos el comportamiento de IA dentro de la app, lo que pensamos para el funcionamiento de la Ia dentro de la app será que al mantener presionado se inicie la pantalla de escucha de voz y así al decirle algo la IA analiza, revisa lo dicho, analizar la gravedad y lo que es, elegir la emergencia que deba ser y avisar a las autoridades correspondientes.
>
> Será una demo, no es necesario que metas IA directamente, solo es demo, pueden ser pantallas que lo simulen como si funcionara y ya. Se decente, coloca transiciones que fucionen, la app debe ser navegable más no debe llamar ni a carabineros de verdad ni ambulancias de verdad ni bomberos de verdad, es todo fictisio, pero debes seguir el figma, lo harás para android 11 en adelante, trabaja firme y con confianza, hazla lo más liviano posible pero apegado a lo que te dije.
>
> Si tienes dudas hazlas antes de seguir trabajando, quiero que me dejes un apk instalable en el escritorio al terminar

> El figma está actualizado, es para cuando se mantenía el botón presionado nomás, sigue trabajando, recuerda que es una demo, no debes llamar a ningún contacto de emergencia ABC, el reconocimiento la idea es que funcione de verdad ojalá, intentalo de una forma simple, NO PESADA, y rápida. Recuerda seguir los documentos y el figma para todo, sigue

> Faltan 2 cosas que están incompletas y que quiero.
> Al presionar el botón 1 vez, se bugea y se baja la pestaña, la pestaña para elegir sin audio debe estar al presionar, no mantener.
> Al hablarle y decirle algo no puede ver si tiene que tirar algo de ubicación o no tirar nada de ubicación, ahora todo lo arroja como ubicación actual y si digo incendio lejos igual me lanza como ubicación actual, en ese caso no debería ser así, debería dejarme elegir ubicación (mockeada) pero que salga la pantalla al menos.
>
> Agrega una combinación de toques que simule la llegada de una alerta enviada por otro vecino. El nombre y el tipo de emergencia deben ser aleatorios.

**Qué decidimos**

| Tema | Decisión del equipo |
|---|---|
| **Voz** | Pedimos que el reconocimiento de voz funcionara de verdad y que fuera simple, liviano y rápido. |
| **Contactos ficticios** | Pedimos que la app no llame ni avise a nadie. |
| **Errores** | Erick probó la app en su teléfono y encontró dos fallas: el menú se cerraba solo y la ubicación no se preguntaba cuando correspondía. Se corrigieron. |
| **Alerta de un vecino** | Pedimos poder simular una alerta recibida, con un nombre y una emergencia aleatorios. |

En la demo no hay un modelo de IA: el tipo de emergencia se elige con reglas de palabras clave.

---

## 4. Hito 1

Erick Soto usó Claude para el diseño en alta fidelidad y el prototipo navegable en Figma. Benjamín Valenzuela usó OpenAI Codex, que preparó y simplificó la presentación y los anexos con el material del equipo. El boceto en papel y la investigación son del equipo.

Los siete prompts originales están en el [registro del Hito 1 (PDF, en inglés)](../Uso-IA/Avisa-AI-Usage-avence1.pdf). Ese documento no decía quién usó Claude, y aquí queda aclarado.

**Qué decidimos**

| Decisión | Motivo |
|---|---|
| **Mantener una emergencia predeterminada y otra específica.** | El botón grande viene de nuestro boceto en papel. En el Hito 2 quitamos la predeterminada. |
| **Permitir que cualquier vecino avise.** | Reemplazó la regla de que solo avisaba una persona encargada. |
| **Hacer visible la cancelación.** | Una cuenta regresiva permite detener una alerta enviada por accidente. |
| **Completar los datos de cada alerta.** | Se agregó la ubicación, la cantidad de respuestas y una línea de tiempo. |

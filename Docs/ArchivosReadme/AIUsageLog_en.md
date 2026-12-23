# AI Usage Log

**English** | [Español](AIUsageLog_es.md)

This log shows where we used AI in **Avisa**, what we asked for and what we decided as a team. The prompts are in Spanish. They are the main ones, not all of them, and some are shortened or corrected so that they are easier to understand.

## Contents

1. [Summary](#1-summary)
2. [Milestone 2: Benjamín Valenzuela](#2-milestone-2-benjamín-valenzuela)
3. [Milestone 2: Erick Soto](#3-milestone-2-erick-soto)
4. [Milestone 1](#4-milestone-1)

---

## 1. Summary

| Milestone | Where it was used | Tool | What for | Who used it |
|---|---|---|---|---|
| 2 | HAI audit | Claude | Understand the guidelines, audit the AI feature and correct the Figma file. | Benjamín Valenzuela |
| 2 | Figma | Claude | Modify the screens and add the AI feature. | Benjamín Valenzuela |
| 2 | Repository documents | Claude | Organize and translate the documents. | Benjamín Valenzuela |
| 2 | Scope, flows and low-fi | Claude | Build the flows PDF and improve the photo of the sketches. | Erick Soto |
| 2 | Canva presentation | Claude | Adapt the template and propose the slides. | Erick Soto |
| 2 | Android demo app | Claude | Program the demo from the Figma file. | Erick Soto |
| 1 | Figma | Claude | High-fidelity design and clickable prototype. | Erick Soto |
| 1 | Presentation and annexes | OpenAI Codex | Prepare and simplify the team's material. | Benjamín Valenzuela |

---

## 2. Milestone 2: Benjamín Valenzuela

### 2.1. HAI audit

Claude explained the 18 guidelines by Amershi et al. and the professor's instructions. Benjamín reviewed the proposals and decided which ones were applied in Figma.

**Main prompts**

> Además, para cuando tengamos que hacer la HAI, el profe dejó este instructivo, para que lo tengas en cuenta solamente.

> Crea una nueva página en el Figma, tanto para el modo oscuro como para el claro, y ponle que es versión con auditoría, así tienes el antes y el después.

> El texto de "parece ser" da 0 confianza al usuario, mejor deja "emergencia detectada", y además deja el "escuchamos".

> Quita el interruptor para apagar la escucha, no nos parece útil.

**What we decided**

| Claude's proposal | Team's decision |
|---|---|
| Show what the app heard. | Accepted. |
| Add a switch to turn listening off. | Rejected: we did not find it useful. |
| Change “Emergency detected” to “It seems to be”. | Rejected: it gave little confidence in an emergency. |

### 2.2. Figma

We started from the Milestone 1 prototype. Claude modified the screens and added the AI feature, following the components and style the app already had.

**Main prompts**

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

**What we decided**

| Change | Team's decision |
|---|---|
| **Emergency menu.** The preset emergency was removed and ALERTAR opens a menu. | The team asked for it to respond to the Milestone 1 feedback. |
| **Listening.** When pressing and holding ALERTAR, the AI detects the emergency type. | Claude proposed a tap to speak. We preferred press and hold, so that a tap still opens the menu. |
| **No confirmation screen.** “Emergency detected” is shown and the countdown starts. | The first version asked the person to accept the suggestion. We removed it so as not to delay help. |
| **Phone bar and buttons.** The bottom bar was added and the buttons were moved up. | The team asked for the bar and linked the change to the Milestone 1 feedback. |
| **Location only if needed.** It is asked for when the emergency is somewhere else. | The team noticed the problem and chose this solution among several options. |
| **Microphone permission.** It was added to the permissions screen. | Claude proposed it and the team asked to add it, because listening needs it. |

### 2.3. Repository documents

Claude made the English versions. We worked in parts: Benjamín provided the ideas and definitions, asked for corrections and decided what stayed.

**Main prompts**

> Para nosotros, un terremoto es una emergencia desde el grado VII, porque hay daño estructural.

> Actualiza el README en inglés y crea el mismo README en español, con referencias a los documentos en español.

**What we decided**

| Topic | Team's decision |
|---|---|
| **Earthquake** | We defined that it is an emergency from grade VII. |
| **README** | We asked for it in English and Spanish, with each version linking to the documents in its language. |

---

## 3. Milestone 2: Erick Soto

### 3.1. Scope, flows and low-fi

Erick defined what the document had to include, provided the sketches and asked for the changes. Claude gave guidance, proposed the flows and built the PDF with its texts and the Figma screens. The paper sketches are the team's: Claude only improved the light, contrast and sharpness of the photo, without redrawing anything.

**Main prompts**

> Revisa cómo podemos agregar al repositorio el alcance, el flujo de navegación y los bocetos low-fi, y dame una guía paso a paso.

> Mejora la calidad de la foto de los bocetos low-fi, sin cambiar ninguna línea del dibujo.

> Rehaz el PDF en hoja A4, como un documento y no como una presentación.

**What we decided**

| Topic | Team's decision |
|---|---|
| **Sketches** | We asked to improve the photo without changing any line of the drawing. |
| **Format** | We rejected the version that looked like a presentation and asked for an A4 page. |

### 3.2. Canva presentation

Erick gave Claude the Canva template, the Figma file and the professor's feedback, to get an idea of which slides to use. Claude adapted the template, proposed the texts and translated the slides. From there, Erick chose between options, asked for changes and polished the presentation.

**Main prompts**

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

**What we decided**

| Topic | Team's decision |
|---|---|
| **Style** | We rejected the first version for moving away from the template and chose the second one. |
| **Order** | We asked for the slides to be ordered according to the assignment guidelines. |
| **Closing** | Claude prepared 8 options and we chose “Un botón basta” (“One button is enough”), because it was the most minimalist. |
| **Pitch** | We defined the four topics: problem, solution, features and why to use it. |

### 3.3. Android demo app

Claude programmed the app from the Figma file and the repository documents. We used AI for this part because it is a demo: it did not need to really work.

**Main prompts**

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

**What we decided**

| Topic | Team's decision |
|---|---|
| **Voice** | We asked for the speech recognition to really work and to be simple, light and fast. |
| **Fictional contacts** | We asked for the app not to call or notify anyone. |
| **Errors** | Erick tested the app on a phone and found two faults: the menu closed by itself and the location was not asked for when it should have been. They were corrected. |
| **A neighbour's alert** | We asked to be able to simulate a received alert, with a random name and emergency. |

There is no AI model in the demo: the emergency type is chosen with keyword rules.

---

## 4. Milestone 1

Erick Soto used Claude for the high-fidelity design and the clickable prototype in Figma. Benjamín Valenzuela used OpenAI Codex, which prepared and simplified the presentation and annexes with the team's material. The paper sketch and the research are the team's.

The seven original prompts are in the [Milestone 1 log (PDF, in English)](../Uso-IA/Avisa-AI-Usage-avence1.pdf). That document did not say who used Claude, and it is clarified here.

**What we decided**

| Decision | Reason |
|---|---|
| **Keep a preset emergency and a specific one.** | The large button comes from our paper sketch. In Milestone 2 we removed the preset one. |
| **Allow any neighbour to send an alert.** | It replaced the rule that only one person in charge could send alerts. |
| **Make cancellation visible.** | A countdown makes it possible to stop an alert sent by accident. |
| **Complete the details of each alert.** | The location, the number of responses and a timeline were added. |

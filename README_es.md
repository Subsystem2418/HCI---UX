# Alertas de emergencia y coordinación entre vecinos

[English](README.md) | **Español**

**Curso:** ICC716-1: DISEÑO INTERFACE HUMANO COMPUTADOR — 2026  
**Universidad:** Universidad de La Frontera (UFRO), Temuco, Chile

Proyecto de diseño UX de una aplicación de alertas entre vecinos para zonas sin cobertura móvil o con cobertura intermitente.

---

## Índice

1. [Introducción](#1-introducción)
2. [Equipo](#2-equipo)
3. [Estrategia](#3-estrategia)
4. [Definición de emergencia](#4-definición-de-emergencia)
5. [Alcance de la solución](#5-alcance-de-la-solución)
6. [Funcionalidad IA](#6-funcionalidad-ia)
7. [Benchmark competitivo](#7-benchmark-competitivo)
8. [Customer Journey Map](#8-customer-journey-map)
9. [Low-fi y wireframes](#9-low-fi-y-wireframes)
10. [Prototipo](#10-prototipo)
11. [Cambios respecto al Hito 1](#11-cambios-respecto-al-hito-1)
12. [Registro de uso de IA](#12-registro-de-uso-de-ia)
13. [Contenido del repositorio](#13-contenido-del-repositorio)

---

## 1. Introducción

En zonas rurales sin cobertura móvil confiable, los avisos de emergencia se comparten por radio VHF, campanas o comunicación directa entre vecinos. Estos métodos ayudan a difundir la información, pero hacen difícil saber quién recibió el aviso y a quién falta contactar.

Una solución digital debe considerar la conexión intermitente como parte normal de su contexto de uso. También debe explicar qué pasa cuando no se puede confirmar la entrega y reducir las falsas alarmas, que pueden dañar la confianza de la comunidad.

> “Como vecino a cargo de las alertas de mi sector, necesito enviar un aviso de emergencia y saber quién lo recibió aunque no haya señal, para no quedarme con la duda de si alguien logró avisar a los demás”.

Nuestro proyecto aborda este problema con la propuesta de una aplicación para enviar alertas locales y revisar las confirmaciones de recepción. La llamamos **Avisa**. El proceso de diseño sigue los planos de The Elements of User Experience, de Jesse James Garrett.

---

## 2. Equipo

- Erick Soto
- Benjamin Valenzuela
- Fernando Jelvez

---

## 3. Estrategia

El objetivo es ayudar a los vecinos a comunicar una emergencia y a entender el alcance de un aviso, incluso cuando la conexión es inestable.

Las prioridades de diseño son:

- Hacer que las alertas sean fáciles de enviar bajo presión.
- Mostrar con claridad las confirmaciones recibidas y los estados pendientes.
- Prevenir y corregir las alertas accidentales.
- Considerar distintos niveles de experiencia con la tecnología.
- Apoyar la coordinación con los medios de comunicación que la comunidad ya usa.

### 3.1. Value Proposition Canvas

El Canvas conecta las necesidades de comunicación de los vecinos con las funciones propuestas. Identifica el aislamiento, la comunicación poco efectiva y la incertidumbre sobre la recepción como las dificultades centrales.

La propuesta responde con alertas rápidas, confirmaciones y comunicación local. Llegar a todos los vecinos es una necesidad de los usuarios; lograrlo depende de las condiciones de comunicación y requiere validación.

![Value Proposition Canvas](Docs/Value-Proposition/Value%20Proposition%20Canvas.png)

### 3.2. UX Personas

Las tres personas de diseño representan necesidades complementarias dentro del escenario del proyecto.

| Persona | Perfil | Necesidad principal |
|---|---|---|
| Mateo Benítez | Agricultor de 57 años y coordinador vecinal de emergencias. | Enviar avisos y saber quién confirmó la recepción para organizar el contacto por otros medios. |
| Valeria Soria | Asistente de una escuela rural, de 27 años. | Recibir información clara sobre qué pasó, dónde y qué hacer. |
| Margarita Muñoz | Agricultora de 64 años. | Recibir avisos comprensibles y pedir ayuda con una interfaz simple y accesible. |

Estos perfiles guían las decisiones de diseño y requieren validación con usuarios del contexto previsto.

![UX Persona — Mateo Benítez](Docs/UX-Persona/UX-Persona%20MB.png)

![UX Persona — Valeria Soria](Docs/UX-Persona/UX-Persona%20VS.png)

![UX Persona — Margarita Muñoz](Docs/UX-Persona/UX-Persona%20MM.png)

---

## 4. Definición de emergencia

La aplicación cubre nueve tipos de emergencia, agrupados según a cuántas personas afecta o puede alcanzar el peligro. Toda emergencia se alerta de inmediato, así que el nivel de criticidad define **a quién se avisa**, no qué tan rápido.

| Nivel | Cuándo corresponde | Tipos de emergencia | A quién se avisa |
|---|---|---|---|
| Comunitario | El peligro afecta o puede alcanzar a muchas personas. | Incendio forestal, aluvión, desborde de río o canal, terremoto y derrumbe de montaña. | Toda la comunidad de la zona y los servicios de emergencia. |
| Personal | El peligro afecta a una persona o a un grupo pequeño. | Incendio estructural, caída o accidente en el hogar, problema de salud repentino y persona extraviada. | Los servicios que correspondan, más el contacto de emergencia o los vecinos, según el tipo. |
| Sin nivel | La situación no es una emergencia. | — | No se envía ninguna alerta. |

Un terremoto se define como un sismo de grado VII o superior en la escala de Mercalli, cuando hay daños estructurales. Los usuarios no necesitan saber el grado: solo indican el daño que ven.

Avisar a los servicios de emergencia es parte de la propuesta de diseño y requiere validación con las instituciones involucradas.

[Leer la definición de emergencia completa](Docs/ArchivosReadme/DefinicionEmergencia_es.md)

---

## 5. Alcance de la solución

Avisa es una aplicación móvil con un botón principal, **ALERTAR**, para enviar avisos:

- **Tocar:** abre un menú para elegir el tipo de emergencia y confirmar la ubicación.
- **Mantener presionado:** la persona dice qué está pasando y la IA detecta el tipo de emergencia.

En ambos casos comienza una cuenta regresiva de 5 segundos, y la alerta se puede cancelar antes de que se envíe.

### Flujos

| Flujo | Qué cubre | Límites |
|---|---|---|
| **Principal:** enviar una alerta | Elegir el tipo a mano o con la voz, definir la ubicación y pasar por la cuenta regresiva. | Solo los 9 tipos de emergencia definidos. |
| **Secundario 1:** seguir y cerrar la alerta | Ver quién respondió, escribir a los vecinos, volver a avisar a los que faltan y cerrar la alerta. | Solo quien envió la alerta puede cerrarla. |
| **Secundario 2:** recibir y responder | Responder si está bien, si va en camino o si necesita ayuda, y escribir a quien avisó. | Quien recibe la alerta no puede cerrarla. |

[Ver el alcance y los flujos (PDF)](Docs/Flujos/Flujos-Avisa.pdf)

### Condiciones de diseño

Cuando no hay cobertura móvil, la propuesta es enviar las alertas por satélite y a través de teléfonos cercanos. La tecnología de comunicación, su alcance y su comportamiento durante las interrupciones requieren validación. La interfaz debe distinguir una recepción confirmada de la falta de confirmación.

Que un teléfono reciba el aviso no prueba que la persona lo haya leído o que vaya a responder. Las ubicaciones deben indicar cuándo se actualizaron y respetar lo que cada usuario decide compartir.

La aplicación busca apoyar la coordinación entre vecinos y los medios existentes, como la radio VHF, las campanas y el contacto directo.

---

## 6. Funcionalidad IA

Al mantener presionado ALERTAR, la persona puede decir qué está pasando con sus propias palabras. La IA detecta cuál de los 9 tipos de emergencia corresponde, lo muestra en pantalla y comienza la cuenta regresiva.

- **Mejora** la primera etapa del Customer Journey Map, cuando el estrés hace difícil pensar con calma.
- **No adivina:** si no entiende, no envía nada y ofrece hablar de nuevo o elegir el tipo.
- **La persona mantiene el control:** puede cancelar durante 5 segundos, y el menú funciona sin IA.

Auditamos la función con las 18 guías de Interacción Humano-IA de Amershi et al. (2019). Después de las correcciones, 7 cumplen, 8 cumplen en parte, 1 no cumple y 2 no aplican.

En el prototipo, la IA está simulada.

[Leer el resumen](Docs/ArchivosReadme/FuncionalidadIA_es.md) o el [informe de IA completo (PDF)](Docs/Funcionalidad-IA/Funcionalidad-IA-es.pdf): contrato de autonomía, matriz de errores, auditoría HAI y plan de evaluación.

---

## 7. Benchmark competitivo

El benchmark compara herramientas que sirven de referencia para la comunicación sin internet, el envío de ubicación y las alertas. Sus hallazgos apoyan las decisiones de Estrategia y Alcance.

| Herramienta | Relevancia para el proyecto | Evidencia usada |
|---|---|---|
| Bridgefy | Comunicación entre teléfonos cercanos sin internet; coincide en parte con el escenario del proyecto. | Exploración de la versión 5.0.23 para Android, capturas del equipo y documentación. |
| Meshtastic | Comunicación descentralizada por radios LoRa; una alternativa que requiere equipos adicionales. | Documentación oficial. |
| Life360 | Referencia de diseño para compartir ubicación, grupos de personas y alertas SOS. | Documentación oficial. |

![Benchmark competitivo](Docs/Benchmark/benchmark.png)

La síntesis organiza las decisiones de diseño en cuatro grupos:

- **Aumentar:** reforzar la navegación clara, el contexto de la ubicación y la preparación antes de una emergencia.
- **Incluir:** agregar alertas predefinidas y personalizadas, estados de recepción, información de ubicación y mecanismos de práctica y corrección.
- **Reducir:** disminuir la escritura, la configuración durante una emergencia y la incertidumbre.
- **Eliminar:** dejar fuera la publicidad en el flujo crítico, los estados vacíos sin explicación y las promesas de entrega sin respaldo.

Entre lo observado en Bridgefy hay íconos de navegación con etiquetas y ajustes ordenados, además de publicidad al estar conectado y una pantalla de conversaciones que no explica su estado vacío.

[Ver las capturas de Bridgefy](Docs/Benchmark/screenshots/)

La entrega sin conexión, las confirmaciones individuales y la actualización de ubicaciones requieren más pruebas. Las observaciones basadas en documentación no equivalen a una validación práctica.

### Fuentes

- [Bridgefy — Google Play](https://play.google.com/store/apps/details?id=me.bridgefy.main)
- [Meshtastic — Introduction](https://meshtastic.org/docs/introduction/)
- [Life360 — SOS Alerts](https://support.life360.com/hc/en-us/articles/23053474049687-SOS-Alerts)

---

## 8. Customer Journey Map

El mapa representa el recorrido de un vecino que intenta comunicar una emergencia cuando fallan los medios habituales. Se organiza en cuatro etapas:

1. **Detección de la emergencia:** identificar el riesgo y decidir avisar a otros.
2. **Intento de comunicación:** llamar o enviar mensajes y encontrarse sin señal.
3. **Búsqueda de medios alternativos:** usar radio VHF, campanas o contacto directo.
4. **Confirmación y coordinación:** intentar saber quién recibió el aviso y contactar a quienes no respondieron.

El momento crítico ocurre cuando el vecino necesita revisar el alcance del aviso. La incertidumbre se mantiene incluso después de transmitirlo.

El mapa identifica oportunidades para mostrar confirmaciones, explicar los estados pendientes y apoyar la coordinación por otros medios. Representa el escenario analizado por el equipo y requiere validación con usuarios.

![Customer Journey Map](Docs/Customer-journey/Customer.jpeg)

---

## 9. Low-fi y wireframes

Las primeras ideas se dibujaron en papel antes del diseño en alta fidelidad.

![Bocetos low-fi](Docs/Low-fi/low-fi-avisa.jpg)

[Wireframes en alta fidelidad, Hito 1 (PDF)](Docs/Wireframe%20HD/avisa-wireframes-hd.pdf)

---

## 10. Prototipo

- [Prototipo de la etapa 1 (Figma)](https://www.figma.com/proto/UhAd125GLDAXLPrUNQG8Ys/Avisa--stage-1-?node-id=16-45&p=f&t=regFOcBtdvIZBm8F-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=16%3A3&show-proto-sidebar=1)
- [Diseño actual (Figma)](https://www.figma.com/design/6XpdfYsHVRS0pW14QBO3e6/App-Emergencias-UX?node-id=0-1)

---

## 11. Cambios respecto al Hito 1

Respondimos a la retroalimentación del Hito 1 y agregamos la funcionalidad IA. Los cambios principales son:

- Definimos qué es una emergencia, con 9 tipos y su nivel de criticidad.
- Redujimos los pasos para alertar: ahora se puede mantener un solo botón y hablar.
- Agregamos al repositorio el alcance, los flujos de navegación y los bocetos low-fi.

[Leer todos los cambios](Docs/ArchivosReadme/CambiosHito1_es.md)

---

## 12. Registro de uso de IA

El registro muestra en qué usamos IA en ambos hitos, quién la usó, los prompts principales y qué decidió el equipo.

[Leer el registro de uso de IA](Docs/ArchivosReadme/AIUsageLog_es.md)

---

## 13. Contenido del repositorio

| Carpeta o archivo | Contenido |
|---|---|
| [`Docs/Value-Proposition/`](Docs/Value-Proposition/) | Value Proposition Canvas. |
| [`Docs/UX-Persona/`](Docs/UX-Persona/) | Perfiles de Mateo, Valeria y Margarita. |
| [`Docs/ArchivosReadme/`](Docs/ArchivosReadme/) | Documentos Markdown: definición de emergencia, funcionalidad IA, cambios respecto al Hito 1 y registro de uso de IA, en español e inglés. |
| [`Docs/Definicion-Emergencia/`](Docs/Definicion-Emergencia/) | Definición de emergencia en PDF, en español e inglés. |
| [`Docs/Flujos/`](Docs/Flujos/) | Alcance y flujos de navegación en PDF, en español e inglés. |
| [`Docs/Funcionalidad-IA/`](Docs/Funcionalidad-IA/) | Informe de la funcionalidad IA en PDF, en español e inglés. |
| [`Docs/Benchmark/`](Docs/Benchmark/) | Síntesis visual del benchmark. |
| [`Docs/Benchmark/screenshots/`](Docs/Benchmark/screenshots/) | Capturas de la exploración de Bridgefy. |
| [`Docs/Customer-journey/`](Docs/Customer-journey/) | Customer Journey Map. |
| [`Docs/Low-fi/`](Docs/Low-fi/) | Foto de los bocetos en papel. |
| [`Docs/Wireframe HD/`](Docs/Wireframe%20HD/) | Wireframes en alta fidelidad del Hito 1. |
| [`Docs/Uso-IA/`](Docs/Uso-IA/) | AI Usage Log del Hito 1, con los prompts originales. |

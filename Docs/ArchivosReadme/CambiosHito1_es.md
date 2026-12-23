# Cambios respecto al Hito 1

[English](CambiosHito1_en.md) | **Español**

Este documento muestra qué cambió en **Avisa** desde el Hito 1: qué nos observaron, qué hicimos y qué agregamos en el Hito 2.

## Contenido

1. [Resumen](#1-resumen)
2. [Respuesta a la retroalimentación](#2-respuesta-a-la-retroalimentación)
3. [Antes y después de enviar una alerta](#3-antes-y-después-de-enviar-una-alerta)
4. [Lo nuevo del Hito 2](#4-lo-nuevo-del-hito-2)

---

## 1. Resumen

| Observación del Hito 1 | Qué hicimos | Dónde verlo |
|---|---|---|
| Faltaba definir qué es una emergencia y qué tan crítica es. | Definimos 9 tipos y su nivel de criticidad. | [Definición de emergencia](DefinicionEmergencia_es.md) |
| Emitir una alerta tomaba demasiados pasos. | Ahora se puede alertar manteniendo un solo botón y hablando. | [Funcionalidad IA](FuncionalidadIA_es.md) |
| El alcance no estaba separado en flujos ni relacionado con los planos de UX Elements. | Definimos un flujo principal y dos secundarios, con sus límites y los planos. | [Alcance y flujos](../Flujos/Flujos-Avisa.pdf) |
| El flujo de navegación y el low-fi no estaban en el repositorio. | Los agregamos. | [Flujos](../Flujos/Flujos-Avisa.pdf) y [low-fi](../Low-fi/low-fi-avisa.jpg) |
| Había que revisar espacios y botones muy abajo. | Subimos esos botones y agregamos la barra del teléfono. | [Figma](https://www.figma.com/design/6XpdfYsHVRS0pW14QBO3e6/App-Emergencias-UX) |
| El AI Usage Log no decía quién usó Claude. | Ahora indica quién usó cada herramienta y qué decidió el equipo. | [Registro de uso de IA](AIUsageLog_es.md) |

---

## 2. Respuesta a la retroalimentación

### 2.1. Qué es una emergencia

**Antes:** la app ofrecía 6 opciones, y una era “Emergencia general”, que no decía qué estaba pasando. La cuenta regresiva mostraba a vecinos, Carabineros y Bomberos.

**Ahora:** hay 9 tipos, cada uno con su definición. Se dividen en emergencias comunitarias y personales, y ese nivel define a quién se avisa. Por ejemplo, una caída en el hogar avisa solo al SAMU y al contacto de emergencia. Si algo no es una emergencia, no se envía ninguna alerta.

### 2.2. Menos pasos para alertar

- Quitamos la alerta predeterminada, porque se enviaba sin decir qué estaba pasando.
- Al tocar ALERTAR se abre el menú de emergencias.
- Al mantener presionado ALERTAR, la persona habla y la IA detecta el tipo.
- Con la voz, la ubicación solo se pregunta si la emergencia es en otro lugar.

El registro no cambió. Se hace una sola vez, al instalar la app, así que no es parte de los pasos para alertar.

### 2.3. Alcance, flujos y low-fi

Separamos el alcance en un flujo principal, enviar una alerta, y dos secundarios: seguir y cerrar la alerta, y recibirla y responder. Cada uno tiene sus límites. El mismo documento relaciona los entregables con los planos de UX Elements.

También subimos la foto de los bocetos en papel que mostramos en la presentación del Hito 1.

### 2.4. Espacios y botones

Agregamos la barra de navegación del teléfono en la parte inferior de las pantallas y subimos los botones que quedaban muy abajo.

---

## 3. Antes y después de enviar una alerta

| | Hito 1 | Hito 2 |
|---|---|---|
| **Tocar ALERTAR** | Enviaba la alerta predeterminada. | Abre el menú para elegir la emergencia. |
| **Mantener presionado** | Abría la lista de emergencias. | Activa la escucha y la IA detecta el tipo. |
| **Tipos de emergencia** | 6, incluida “Emergencia general”. | 9, divididos en comunitarios y personales. |
| **Acciones para elegir a mano** | 3: mantener presionado, elegir el tipo y confirmar la ubicación. | 4: tocar, elegir el nivel, elegir el tipo y confirmar la ubicación. |
| **Acciones con la voz** | No existía. | 1: mantener presionado y hablar. |
| **A quién se avisa** | Vecinos, Carabineros y Bomberos. | Depende del tipo de emergencia. |
| **Cuenta regresiva** | 5 segundos para cancelar. | 5 segundos para cancelar, y además muestra la ubicación. |

Elegir a mano toma una acción más, porque ahora se separan las emergencias comunitarias de las personales. El camino más corto es la voz.

---

## 4. Lo nuevo del Hito 2

- **Funcionalidad con IA:** detecta el tipo de emergencia a partir de lo que dice la persona. El [informe](FuncionalidadIA_es.md) incluye el contrato de autonomía, la matriz de errores, la auditoría HAI y el plan de evaluación.
- **Mejoras por la auditoría HAI:** la app muestra lo que escuchó, la cuenta regresiva muestra la ubicación y hay un botón “Cambiar tipo” para corregir a la IA. Están en la página “Versión con auditoría HAI” del Figma y en la app demo.
- **Permiso de micrófono:** se agregó a la pantalla de permisos, porque la escucha lo necesita.
- **App demo para Android:** permite recorrer la app en un teléfono. La IA está simulada con reglas y no se avisa a nadie de verdad.
- **Repositorio en dos idiomas:** el README, la definición de emergencia, la funcionalidad IA, los flujos, el registro de uso de IA y este documento están en español e inglés.

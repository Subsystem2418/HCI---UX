# Funcionalidad IA

[English](FuncionalidadIA_en.md) | **Español**

Este documento resume la función de IA de **Avisa**. La tabla completa de la auditoría, las pantallas y el detalle del plan están en el PDF.

📄 **Documento completo:** [Funcionalidad-IA-es.pdf](../Funcionalidad-IA/Funcionalidad-IA-es.pdf)

## Contenido

1. [Qué hace](#1-qué-hace)
2. [Por qué usar IA](#2-por-qué-usar-ia)
3. [Contrato de autonomía](#3-contrato-de-autonomía)
4. [Matriz de errores](#4-matriz-de-errores)
5. [Auditoría HAI](#5-auditoría-hai)
6. [Plan de evaluación](#6-plan-de-evaluación)

---

## 1. Qué hace

Al mantener presionado el botón ALERTAR, la persona dice qué está pasando, por ejemplo *“Mi abuela se cayó”*. La IA detecta cuál de los [9 tipos de emergencia](DefinicionEmergencia_es.md) corresponde, lo muestra en pantalla y comienza una cuenta regresiva de 5 segundos. Si la persona no cancela, la alerta se envía.

- Si la emergencia es en otro lugar, la app pide marcar dónde es.
- Si no entiende, no envía nada: ofrece hablar de nuevo o elegir el tipo en el menú.
- Solo escucha mientras se activa con el botón ALERTAR.
- No decide a quién avisar: eso ya está definido para cada tipo de emergencia.

**Qué momento mejora:** la primera etapa del Customer Journey Map, *“Detección de la emergencia”*, cuando el estrés hace difícil pensar con calma.

---

## 2. Por qué usar IA

Cada persona describe una emergencia de forma distinta. Un menú obliga a clasificarla por cuenta propia, y una lista de palabras clave falla con frases inesperadas. La IA puede interpretar lo que la persona quiso decir.

> En el prototipo la IA está simulada. La app demo usa palabras clave solo para mostrar cómo funcionaría.

---

## 3. Contrato de autonomía

| Nivel | Qué hace la IA |
|---|---|
| Lo hace solo | Detecta el tipo de emergencia y si ocurre en otro lugar. |
| Lo hace y notifica | Muestra lo que detectó, inicia la cuenta regresiva y envía la alerta. |
| Pide permiso | Usa una ubicación distinta a la actual y el micrófono del teléfono. |
| Nunca hace | Escuchar sin que la persona lo active, enviar una alerta si no entendió o cerrar una alerta. |

---

## 4. Matriz de errores

| Error | Costo para el usuario | Cómo responde la app |
|---|---|---|
| **E1:** detecta otro tipo de emergencia | Alto | Muestra el tipo y a quién avisará. Se puede cancelar y elegir en el menú. |
| **E2:** no entiende lo que dijo la persona | Medio | No envía nada. Ofrece hablar de nuevo o elegir el tipo. |
| **E3:** detecta una emergencia que no existe | Alto | Da 5 segundos para cancelar. Después se puede cerrar como falsa alarma. |
| **E4:** no nota que la emergencia está en otro lugar | Muy alto | Muestra la ubicación. Se puede cancelar y marcar el punto. |

---

## 5. Auditoría HAI

Evaluamos la función con las 18 guías de Amershi et al. (2019), corregimos lo más grave y volvimos a evaluar.

| Juicio | Antes | Después |
|---|---|---|
| Cumple | 4 | 7 |
| Parcial | 9 | 8 |
| No cumple | 3 | 1 |
| No aplica | 2 | 2 |

**Qué cambió en el diseño:**

- La cuenta regresiva muestra la ubicación de la emergencia (G4).
- La cuenta regresiva tiene un botón *“Cambiar tipo”* para corregir a la IA (G9).
- Se muestra la frase que la app escuchó (G11 y G2).

El juicio de cada guía, su evidencia y lo que quedó pendiente están en el PDF.

---

## 6. Plan de evaluación

Proponemos una prueba con Mago de Oz: la persona usa la app y alguien del equipo simula las respuestas de la IA. Participarían seis personas, dos por cada UX Persona, en cinco situaciones: una con respuesta correcta y una por cada error de la matriz.

Las medidas y sus metas están en el PDF.

---

## Referencia

Amershi, S., et al. (2019). *Guidelines for Human-AI Interaction*. CHI '19. ACM. https://doi.org/10.1145/3290605.3300233

# Definición de emergencia

[English](DefinicionEmergencia_en.md) | **Español**

Este documento define qué se considera una emergencia en **Avisa**, qué tipos incluye la app y a quién se avisa en cada caso. Es la base común del equipo para el diseño de las pantallas y los flujos.

📄 **Versión en PDF:** [Definición_emergencia_es.pdf](../Definicion-Emergencia/Definici%C3%B3n_emergencia_es.pdf)

## Contenido

1. [Resumen](#1-resumen)
2. [Emergencia comunitaria](#2-emergencia-comunitaria)
3. [Emergencia personal](#3-emergencia-personal)
4. [Niveles de criticidad](#4-niveles-de-criticidad)

> **Sistema ABC:** **A**mbulancia (SAMU), **B**omberos y **C**arabineros.

---

## 1. Resumen

| Tipo de emergencia | Nivel | Servicios | Personas |
|---|---|---|---|
| [Incendio forestal](#21-incendio-forestal) | Comunitario | Bomberos y Carabineros | Toda la comunidad de la zona |
| [Aluvión](#22-aluvión) | Comunitario | Sistema ABC | Toda la comunidad de la zona |
| [Desborde de río o canal](#23-desborde-de-río-o-canal) | Comunitario | Sistema ABC | Toda la comunidad de la zona |
| [Terremoto](#24-terremoto) | Comunitario | Sistema ABC | Toda la comunidad de la zona |
| [Derrumbe de montaña](#25-derrumbe-de-montaña) | Comunitario | Sistema ABC | Toda la comunidad de la zona |
| [Incendio estructural](#31-incendio-estructural) | Personal | Sistema ABC | Vecinos cercanos |
| [Caída o accidente en el hogar](#32-caída-o-accidente-en-el-hogar) | Personal | SAMU | Contacto de emergencia |
| [Problema de salud repentino](#33-problema-de-salud-repentino) | Personal | SAMU | Contacto de emergencia |
| [Persona extraviada](#34-persona-extraviada) | Personal | Carabineros | Contacto de emergencia y vecinos de la zona |

---

## 2. Emergencia comunitaria

Afecta a un **grupo amplio de personas** o a un **sector amplio del territorio**.

### 2.1. Incendio forestal

Es un incendio que afecta a una zona forestal y se extiende por ella.

**Avisa a:** Bomberos y Carabineros.

### 2.2. Aluvión

Es un flujo rápido y violento de agua, barro, piedras y escombros que baja por una quebrada o ladera y puede afectar a una comunidad.

**Avisa a:** sistema ABC.

### 2.3. Desborde de río o canal

Es el desborde de un río o canal que pone en riesgo las viviendas de la comunidad.

**Avisa a:** sistema ABC.

### 2.4. Terremoto

Es un sismo destructivo de **grado VII o superior en la escala de Mercalli**, que provoca daños estructurales en viviendas o construcciones y pone en riesgo a la comunidad.

**Avisa a:** sistema ABC.

> **Nota:** el grado define el concepto. En la app, la persona solo indica el daño que ve: derrumbe, personas atrapadas, heridos o fuga de gas.

### 2.5. Derrumbe de montaña

Es el desprendimiento de rocas u otros materiales desde un cerro o montaña, con riesgo para una comunidad o un camino.

**Avisa a:** sistema ABC.

---

## 3. Emergencia personal

Afecta a **una persona o a un grupo pequeño** en un lugar específico, ya sea el usuario u otra persona.

### 3.1. Incendio estructural

Es un fuego que afecta a una vivienda o construcción y pone en riesgo a quienes están dentro o a las casas vecinas.

**Avisa a:** sistema ABC y vecinos cercanos.

### 3.2. Caída o accidente en el hogar

Es un golpe, caída, corte o quemadura dentro de una vivienda que deja a la persona herida o sin poder moverse por sí sola.

**Avisa a:** SAMU y contacto de emergencia.

### 3.3. Problema de salud repentino

Es un malestar grave que aparece de un momento a otro, como un desmayo, una convulsión, dolor en el pecho o dificultad para respirar.

**Avisa a:** SAMU y contacto de emergencia.

### 3.4. Persona extraviada

Incluye dos casos:

- **El usuario está perdido** y no puede volver o ubicarse por sí solo.
- **Se desconoce el paradero de otra persona** que podría estar en peligro.

**Avisa a:** Carabineros, contacto de emergencia y vecinos de la zona.

---

## 4. Niveles de criticidad

En Avisa, toda emergencia es importante y se alerta de inmediato. Por eso, el nivel **no define qué tan rápido se avisa, sino a cuántas personas**.

| Nivel | Cuándo corresponde | A quién avisa |
|---|---|---|
| **Comunitario** | El peligro afecta o puede alcanzar a muchas personas. | A toda la comunidad de la zona y a los servicios de emergencia. |
| **Personal** | El peligro afecta a una persona o a un grupo pequeño. | A los servicios que correspondan y a las personas indicadas en cada tipo, como el contacto de emergencia o los vecinos cercanos. |
| **Sin nivel** | No es una emergencia. | A nadie: no activa una alerta. |

```mermaid
flowchart TD
    A[Ocurre una situación] --> B{¿Es una emergencia?}
    B -- No --> C[Sin nivel<br/>No activa una alerta]
    B -- Sí --> D{¿Afecta o puede alcanzar<br/>a muchas personas?}
    D -- Sí --> E[Nivel comunitario<br/>Toda la comunidad y servicios]
    D -- No --> F[Nivel personal<br/>Servicios y personas según el tipo]
```

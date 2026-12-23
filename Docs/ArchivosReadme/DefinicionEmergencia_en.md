# Emergency Definition

**English** | [Español](DefinicionEmergencia_es.md)

This document defines what counts as an emergency in **Avisa**, which types the app includes and who is notified in each case. It is the team's common basis for designing the screens and flows.

📄 **PDF version:** [Definicion_emergencia_en.pdf](../Definicion-Emergencia/Definicion_emergencia_en.pdf)

## Contents

1. [Summary](#1-summary)
2. [Community emergency](#2-community-emergency)
3. [Personal emergency](#3-personal-emergency)
4. [Criticality levels](#4-criticality-levels)

> **ABC system:** **A**mbulance (SAMU), **B**omberos (firefighters) and **C**arabineros (police).

---

## 1. Summary

| Emergency type | Level | Services | People |
|---|---|---|---|
| [Wildfire](#21-wildfire) | Community | Firefighters and Carabineros | The whole community in the area |
| [Debris flow](#22-debris-flow) | Community | ABC system | The whole community in the area |
| [River or canal overflow](#23-river-or-canal-overflow) | Community | ABC system | The whole community in the area |
| [Earthquake](#24-earthquake) | Community | ABC system | The whole community in the area |
| [Landslide](#25-landslide) | Community | ABC system | The whole community in the area |
| [Structural fire](#31-structural-fire) | Personal | ABC system | Nearby neighbours |
| [Fall or accident at home](#32-fall-or-accident-at-home) | Personal | SAMU | Emergency contact |
| [Sudden health problem](#33-sudden-health-problem) | Personal | SAMU | Emergency contact |
| [Missing or lost person](#34-missing-or-lost-person) | Personal | Carabineros | Emergency contact and neighbours in the area |

---

## 2. Community emergency

It affects a **large group of people** or a **large area of the territory**.

### 2.1. Wildfire

It is a fire that affects a forest area and spreads through it.

**Notifies:** firefighters and Carabineros.

### 2.2. Debris flow

It is a fast and violent flow of water, mud, stones and debris that comes down a ravine or hillside and can affect a community.

**Notifies:** ABC system.

### 2.3. River or canal overflow

It is the overflow of a river or canal that puts the community's homes at risk.

**Notifies:** ABC system.

### 2.4. Earthquake

It is a destructive earthquake of **grade VII or higher on the Mercalli scale**, which causes structural damage to homes or buildings and puts the community at risk.

**Notifies:** ABC system.

> **Note:** the grade defines the concept. In the app, the person only reports the damage they see: collapse, trapped people, injured people or a gas leak.

### 2.5. Landslide

It is the fall of rocks or other materials from a hill or mountain, with risk to a community or a road.

**Notifies:** ABC system.

---

## 3. Personal emergency

It affects **one person or a small group** in a specific place, whether it is the user or someone else.

### 3.1. Structural fire

It is a fire that affects a home or building and puts the people inside or the neighbouring houses at risk.

**Notifies:** ABC system and nearby neighbours.

### 3.2. Fall or accident at home

It is a blow, fall, cut or burn inside a home that leaves the person injured or unable to move on their own.

**Notifies:** SAMU and emergency contact.

### 3.3. Sudden health problem

It is a serious health problem that appears from one moment to the next, such as fainting, a seizure, chest pain or difficulty breathing.

**Notifies:** SAMU and emergency contact.

### 3.4. Missing or lost person

It includes two cases:

- **The user is lost** and cannot get back or find their way on their own.
- **The whereabouts of another person are unknown** and that person could be in danger.

**Notifies:** Carabineros, emergency contact and neighbours in the area.

---

## 4. Criticality levels

In Avisa, every emergency is important and is alerted immediately. For this reason, the level **does not define how fast people are notified, but how many people are notified**.

| Level | When it applies | Who is notified |
|---|---|---|
| **Community** | The danger affects or could reach many people. | The whole community in the area and the emergency services. |
| **Personal** | The danger affects one person or a small group. | The relevant services and the people indicated for each type, such as the emergency contact or nearby neighbours. |
| **No level** | It is not an emergency. | Nobody: it does not trigger an alert. |

```mermaid
flowchart TD
    A[A situation occurs] --> B{Is it an emergency?}
    B -- No --> C[No level<br/>No alert is triggered]
    B -- Yes --> D{Does it affect or could it reach<br/>many people?}
    D -- Yes --> E[Community level<br/>Whole community and services]
    D -- No --> F[Personal level<br/>Services and people by type]
```

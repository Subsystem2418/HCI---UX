# Neighbourhood Emergency Alerts and Coordination

**English** | [Español](README_es.md)

**Course:** ICC716-1: DISEÑO INTERFACE HUMANO COMPUTADOR — 2026  
**University:** Universidad de La Frontera (UFRO), Temuco, Chile

UX design project for a neighbourhood alert application in areas with unavailable or intermittent mobile coverage.

---

## Index

1. [Introduction](#1-introduction)
2. [Team](#2-team)
3. [Strategy](#3-strategy)
4. [Emergency Definition](#4-emergency-definition)
5. [Solution Scope](#5-solution-scope)
6. [AI Feature](#6-ai-feature)
7. [Competitive Benchmark](#7-competitive-benchmark)
8. [Customer Journey Map](#8-customer-journey-map)
9. [Low-fi and Wireframes](#9-low-fi-and-wireframes)
10. [Prototype](#10-prototype)
11. [Changes since Milestone 1](#11-changes-since-milestone-1)
12. [AI Usage Log](#12-ai-usage-log)
13. [Repository Contents](#13-repository-contents)

---

## 1. Introduction

In rural areas without reliable mobile coverage, emergency warnings are shared through VHF radio, bells or direct communication between neighbours. These methods help spread information, but make it difficult to know who received a warning and who still needs to be contacted.

A digital solution must treat intermittent connectivity as a normal part of its context of use. It must also explain what happens when delivery cannot be confirmed and reduce false alarms, which can undermine community trust.

> “As the neighbour responsible for alerts in my area, I need to send an emergency warning and know who received it even when the signal is down, so I am not left wondering whether anyone managed to warn others.”

Our project addresses this problem through a proposed application for issuing local alerts and checking receipt confirmations. We call it **Avisa**. The design process follows the planes of Jesse James Garrett’s Elements of User Experience.

---

## 2. Team

- Erick Soto
- Benjamin Valenzuela
- Fernando Jelvez

---

## 3. Strategy

The objective is to help neighbours communicate an emergency and understand the reach of a warning, even when connectivity is unstable.

The design priorities are to:

- Make alerts easy to issue under pressure.
- Clearly show received confirmations and pending states.
- Prevent and correct accidental alerts.
- Support different levels of technological experience.
- Support coordination with the communication methods already used by the community.

### 3.1. Value Proposition Canvas

The Canvas connects neighbours’ communication needs with the proposed features. It identifies isolation, ineffective communication and uncertainty about receipt as central difficulties.

The proposal responds through quick alerts, confirmations and local communication. Reaching every neighbour is a user need; achieving it depends on communication conditions and requires validation.

![Value Proposition Canvas](Docs/Value-Proposition/Value%20Proposition%20Canvas.png)

### 3.2. UX Personas

The three design personas represent complementary needs within the project scenario.

| Persona | Profile | Main need |
|---|---|---|
| Mateo Benítez | A 57-year-old farmer and neighbourhood emergency coordinator. | Issue warnings and know who confirmed receipt to organise contact through other channels. |
| Valeria Soria | A 27-year-old rural school assistant. | Receive clear information about what happened, where and what to do. |
| Margarita Muñoz | A 64-year-old farmer. | Receive understandable warnings and ask for help through a simple, accessible interface. |

These profiles guide design decisions and require validation with users from the intended context.

![UX Persona — Mateo Benítez](Docs/UX-Persona/UX-Persona%20MB.png)

![UX Persona — Valeria Soria](Docs/UX-Persona/UX-Persona%20VS.png)

![UX Persona — Margarita Muñoz](Docs/UX-Persona/UX-Persona%20MM.png)

---

## 4. Emergency Definition

The application covers nine emergency types, grouped by how many people the danger affects or could reach. Every emergency is alerted immediately, so the criticality level defines **who is notified**, not how fast.

| Level | When it applies | Emergency types | Who is notified |
|---|---|---|---|
| Community | The danger affects or could reach many people. | Wildfire, debris flow, river or canal overflow, earthquake and landslide. | The whole community in the area and emergency services. |
| Personal | The danger affects one person or a small group. | Structural fire, fall or accident at home, sudden health problem and missing or lost person. | The relevant services, plus the emergency contact or neighbours, depending on the type. |
| No level | The situation is not an emergency. | — | No alert is issued. |

An earthquake is defined as grade VII or higher on the Mercalli scale, when structural damage occurs. Users never need to know the grade: they only report the damage they can see.

Notifying emergency services is part of the design proposal and requires validation with the institutions involved.

[Read the full emergency definition](Docs/ArchivosReadme/DefinicionEmergencia_en.md)

---

## 5. Solution Scope

Avisa is a mobile application with a main button, **ALERTAR**, for issuing warnings:

- **Tap:** opens a menu to choose the emergency type and confirm the location.
- **Press and hold:** the person says what is happening and the AI detects the emergency type.

In both cases a 5-second countdown starts, and the alert can be cancelled before it is sent.

### Flows

| Flow | What it covers | Limits |
|---|---|---|
| **Main:** send an alert | Choose the type by hand or by voice, set the location and go through the countdown. | Only the 9 defined emergency types. |
| **Secondary 1:** follow and close the alert | See who responded, message neighbours, notify those who have not answered and close the alert. | Only the person who sent the alert can close it. |
| **Secondary 2:** receive and respond | Answer “I am fine”, “I am on my way” or “I need help”, and message the sender. | The person who receives the alert cannot close it. |

[View the scope and flows (PDF)](Docs/Flujos/Flujos-Avisa_en.pdf)

### Design Conditions

When there is no mobile coverage, the proposal is to send alerts by satellite and through nearby phones. The communication technology, range and behaviour during interruptions require validation. The interface must distinguish confirmed receipt from the absence of confirmation.

Device receipt does not prove that a person has read the warning or will respond. Locations must indicate when they were updated and respect users’ sharing choices.

The application is intended to support neighbourhood coordination and existing channels, including VHF radio, bells and direct contact.

---

## 6. AI Feature

When the person presses and holds ALERTAR, they can say what is happening in their own words. The AI detects which of the 9 emergency types applies, shows it on screen and starts the countdown.

- **It improves** the first stage of the Customer Journey Map, when stress makes it hard to think calmly.
- **It does not guess:** if it does not understand, it sends nothing and offers to speak again or choose the type.
- **The person stays in control:** they can cancel within 5 seconds, and the menu works without AI.

We audited the feature with the 18 Human-AI Interaction guidelines by Amershi et al. (2019). After the corrections, 7 are met, 8 are partially met, 1 is not met and 2 are not applicable.

In the prototype, the AI is simulated.

[Read the summary](Docs/ArchivosReadme/FuncionalidadIA_en.md) or the [full AI report (PDF)](Docs/Funcionalidad-IA/FuncionalidadIA_en.pdf): autonomy contract, error matrix, HAI audit and evaluation plan.

---

## 7. Competitive Benchmark

The benchmark compares tools that provide references for communication without internet, location sharing and alerts. Its findings support Strategy and Scope decisions.

| Tool | Relevance to the project | Evidence used |
|---|---|---|
| Bridgefy | Communication between nearby phones without internet; partial overlap with the project scenario. | Exploration of Android 5.0.23, team screenshots and documentation. |
| Meshtastic | Decentralised communication through LoRa radios; an alternative requiring additional hardware. | Official documentation. |
| Life360 | Design reference for location sharing, groups of people and SOS alerts. | Official documentation. |

![Competitive Benchmark](Docs/Benchmark/benchmark.png)

The synthesis organises design decisions into four groups:

- **Increase:** strengthen clear navigation, location context and preparation before an emergency.
- **Include:** add preset and custom alerts, receipt states, location information, and practice and correction mechanisms.
- **Reduce:** decrease typing, setup during an emergency and uncertainty.
- **Remove:** exclude advertising from the critical flow, unexplained empty states and unsupported delivery claims.

Bridgefy observations included labelled navigation icons and organised settings, as well as advertising while connected and a conversations screen without an explanation of its empty state.

[View Bridgefy screenshots](Docs/Benchmark/screenshots/)

Offline delivery, individual confirmations and location updates require further testing. Documentation-based observations do not constitute hands-on validation.

### Sources

- [Bridgefy — Google Play](https://play.google.com/store/apps/details?id=me.bridgefy.main)
- [Meshtastic — Introduction](https://meshtastic.org/docs/introduction/)
- [Life360 — SOS Alerts](https://support.life360.com/hc/en-us/articles/23053474049687-SOS-Alerts)

---

## 8. Customer Journey Map

The map represents the journey of a neighbour trying to communicate an emergency when usual channels fail. It is organised into four stages:

1. **Emergency detection:** identify the risk and decide to warn others.
2. **Communication attempt:** call or send messages and encounter a lack of signal.
3. **Search for alternative channels:** use VHF radio, bells or direct contact.
4. **Confirmation and coordination:** try to establish who received the warning and contact those who did not respond.

The critical moment occurs when the neighbour needs to check the reach of the warning. Uncertainty remains even after transmitting it.

The map identifies opportunities to show confirmations, explain pending states and support coordination through other channels. It represents the scenario analysed by the team and requires validation with users.

![Customer Journey Map](Docs/Customer-journey/Customer.jpeg)

---

## 9. Low-fi and Wireframes

The first ideas were drawn on paper before the high-fidelity design.

![Low-fi sketches](Docs/Low-fi/low-fi-avisa.jpg)

[High-fidelity wireframes, Milestone 1 (PDF)](Docs/Wireframe%20HD/avisa-wireframes-hd.pdf)

---

## 10. Prototype

- [Stage 1 prototype (Figma)](https://www.figma.com/proto/UhAd125GLDAXLPrUNQG8Ys/Avisa--stage-1-?node-id=16-45&p=f&t=regFOcBtdvIZBm8F-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=16%3A3&show-proto-sidebar=1)
- [Current design (Figma)](https://www.figma.com/design/6XpdfYsHVRS0pW14QBO3e6/App-Emergencias-UX?node-id=0-1)

---

## 11. Changes since Milestone 1

We answered the feedback from Milestone 1 and added the AI feature. The main changes are:

- We defined what an emergency is, with 9 types and their criticality level.
- We reduced the steps to send an alert: it is now possible to hold a single button and speak.
- We added the scope, the navigation flows and the low-fi sketches to the repository.

[Read all the changes](Docs/ArchivosReadme/CambiosHito1_en.md)

---

## 12. AI Usage Log

The log shows where we used AI in both milestones, who used it, the main prompts and what the team decided.

[Read the AI Usage Log](Docs/ArchivosReadme/AIUsageLog_en.md)

---

## 13. Repository Contents

| Folder or file | Contents |
|---|---|
| [`Docs/Value-Proposition/`](Docs/Value-Proposition/) | Value Proposition Canvas. |
| [`Docs/UX-Persona/`](Docs/UX-Persona/) | Mateo, Valeria and Margarita’s profiles. |
| [`Docs/ArchivosReadme/`](Docs/ArchivosReadme/) | Markdown documents: emergency definition, AI feature, changes since Milestone 1 and AI Usage Log, in English and Spanish. |
| [`Docs/Definicion-Emergencia/`](Docs/Definicion-Emergencia/) | Emergency definition in PDF, in English and Spanish. |
| [`Docs/Flujos/`](Docs/Flujos/) | Scope and navigation flows in PDF, in English and Spanish. |
| [`Docs/Funcionalidad-IA/`](Docs/Funcionalidad-IA/) | AI feature report in PDF, in English and Spanish. |
| [`Docs/Benchmark/`](Docs/Benchmark/) | Visual benchmark synthesis. |
| [`Docs/Benchmark/screenshots/`](Docs/Benchmark/screenshots/) | Screenshots from the Bridgefy exploration. |
| [`Docs/Customer-journey/`](Docs/Customer-journey/) | Customer Journey Map. |
| [`Docs/Low-fi/`](Docs/Low-fi/) | Photo of the paper sketches. |
| [`Docs/Wireframe HD/`](Docs/Wireframe%20HD/) | High-fidelity wireframes from Milestone 1. |
| [`Docs/Uso-IA/`](Docs/Uso-IA/) | AI Usage Log from Milestone 1, with the original prompts. |

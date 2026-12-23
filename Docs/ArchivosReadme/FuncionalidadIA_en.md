# AI Feature

**English** | [Español](FuncionalidadIA_es.md)

This document summarizes **Avisa**'s AI feature. The full audit table, the screens and the details of the plan are in the PDF.

📄 **Full document:** [FuncionalidadIA_en.pdf](../Funcionalidad-IA/FuncionalidadIA_en.pdf)

## Contents

1. [What it does](#1-what-it-does)
2. [Why use AI](#2-why-use-ai)
3. [Autonomy contract](#3-autonomy-contract)
4. [Error matrix](#4-error-matrix)
5. [HAI audit](#5-hai-audit)
6. [Evaluation plan](#6-evaluation-plan)

---

## 1. What it does

While pressing and holding the ALERTAR button, the person says what is happening, for example *“My grandmother fell down”*. The AI detects which of the [9 emergency types](DefinicionEmergencia_en.md) applies, shows it on screen and starts a 5-second countdown. If the person does not cancel, the alert is sent.

- If the emergency is somewhere else, the app asks the person to mark where it is.
- If it does not understand, it sends nothing: it offers to speak again or to choose the type from the menu.
- It only listens when activated with the ALERTAR button.
- It does not decide who to alert: that is already defined for each emergency type.

**Which moment it improves:** the first stage of the Customer Journey Map, *“Emergency detection”*, when stress makes it hard to think calmly.

---

## 2. Why use AI

Each person describes an emergency differently. A menu forces people to classify it on their own, and a keyword list fails with unexpected phrases. AI can interpret what the person meant.

> In the prototype, the AI is simulated. The demo app uses keywords only to show how it would work.

---

## 3. Autonomy contract

| Level | What the AI does |
|---|---|
| Does it alone | Detects the emergency type and whether it is happening somewhere else. |
| Does it and notifies | Shows what it detected, starts the countdown and sends the alert. |
| Asks for permission | Uses a location other than the current one and the phone's microphone. |
| Never does | Listen without the person activating it, send an alert if it did not understand, or close an alert. |

---

## 4. Error matrix

| Error | Cost for the user | How the app responds |
|---|---|---|
| **E1:** detects another emergency type | High | Shows the type and who it will alert. The person can cancel and choose from the menu. |
| **E2:** does not understand what the person said | Medium | Sends nothing. Offers to speak again or to choose the type. |
| **E3:** detects an emergency that does not exist | High | Gives 5 seconds to cancel. Afterwards it can be closed as a false alarm. |
| **E4:** does not notice that the emergency is somewhere else | Very high | Shows the location. The person can cancel and mark the point. |

---

## 5. HAI audit

We evaluated the feature with the 18 guidelines by Amershi et al. (2019), corrected the most serious problems and evaluated it again.

| Judgment | Before | After |
|---|---|---|
| Meets | 4 | 7 |
| Partial | 9 | 8 |
| Does not meet | 3 | 1 |
| Not applicable | 2 | 2 |

**What changed in the design:**

- The countdown shows the location of the emergency (G4).
- The countdown has a *“Change type”* button to correct the AI (G9).
- The phrase the app heard is shown (G11 and G2).

The judgment for each guideline, its evidence and what is still pending are in the PDF.

---

## 6. Evaluation plan

We propose a Wizard of Oz test: the person uses the app and a team member simulates the AI's responses. Six people would take part, two for each UX Persona, in five situations: one with a correct response and one for each error in the matrix.

The measures and their goals are in the PDF.

---

## Reference

Amershi, S., et al. (2019). *Guidelines for Human-AI Interaction*. CHI '19. ACM. https://doi.org/10.1145/3290605.3300233

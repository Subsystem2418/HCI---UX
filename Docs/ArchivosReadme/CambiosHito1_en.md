# Changes since Milestone 1

**English** | [Español](CambiosHito1_es.md)

This document shows what changed in **Avisa** since Milestone 1: the feedback we received, what we did and what we added in Milestone 2.

## Contents

1. [Summary](#1-summary)
2. [Response to the feedback](#2-response-to-the-feedback)
3. [Sending an alert, before and after](#3-sending-an-alert-before-and-after)
4. [New in Milestone 2](#4-new-in-milestone-2)

---

## 1. Summary

| Milestone 1 feedback | What we did | Where to see it |
|---|---|---|
| There was no definition of what an emergency is or how critical it is. | We defined 9 types and their criticality level. | [Emergency definition](DefinicionEmergencia_en.md) |
| Sending an alert took too many steps. | It is now possible to send an alert by holding a single button and speaking. | [AI feature](FuncionalidadIA_en.md) |
| The scope was not divided into flows or related to the planes of UX Elements. | We defined one main flow and two secondary flows, with their limits and the planes. | [Scope and flows](../Flujos/Flujos-Avisa_en.pdf) |
| The navigation flow and the low-fi were not in the repository. | We added them. | [Flows](../Flujos/Flujos-Avisa_en.pdf) and [low-fi](../Low-fi/low-fi-avisa.jpg) |
| Spacing and buttons placed too low had to be reviewed. | We moved those buttons up and added the phone's navigation bar. | [Figma](https://www.figma.com/design/6XpdfYsHVRS0pW14QBO3e6/App-Emergencias-UX) |
| The AI Usage Log did not say who used Claude. | It now shows who used each tool and what the team decided. | [AI Usage Log](AIUsageLog_en.md) |

---

## 2. Response to the feedback

### 2.1. What an emergency is

**Before:** the app offered 6 options, and one was “General emergency”, which did not say what was happening. The countdown showed neighbours, Carabineros (police) and Bomberos (firefighters).

**Now:** there are 9 types, each with its own definition. They are divided into community and personal emergencies, and that level defines who is notified. For example, a fall at home notifies only SAMU (the ambulance service) and the emergency contact. If something is not an emergency, no alert is sent.

### 2.2. Fewer steps to send an alert

- We removed the preset alert, because it was sent without saying what was happening.
- Tapping ALERTAR opens the emergency menu.
- When pressing and holding ALERTAR, the person speaks and the AI detects the type.
- With voice, the location is only asked for if the emergency is somewhere else.

Registration did not change. It is done only once, when the app is installed, so it is not part of the steps to send an alert.

### 2.3. Scope, flows and low-fi

We divided the scope into one main flow, sending an alert, and two secondary flows: following and closing the alert, and receiving it and responding. Each one has its limits. The same document relates the deliverables to the planes of UX Elements.

We also uploaded the photo of the paper sketches that we showed in the Milestone 1 presentation.

### 2.4. Spacing and buttons

We added the phone's navigation bar at the bottom of the screens and moved up the buttons that were too low.

---

## 3. Sending an alert, before and after

| | Milestone 1 | Milestone 2 |
|---|---|---|
| **Tap ALERTAR** | Sent the preset alert. | Opens the menu to choose the emergency. |
| **Press and hold** | Opened the list of emergencies. | Activates listening and the AI detects the type. |
| **Emergency types** | 6, including “General emergency”. | 9, divided into community and personal. |
| **Actions to choose by hand** | 3: press and hold, choose the type and confirm the location. | 4: tap, choose the level, choose the type and confirm the location. |
| **Actions with voice** | Did not exist. | 1: press and hold, and speak. |
| **Who is notified** | Neighbours, Carabineros and Bomberos. | Depends on the emergency type. |
| **Countdown** | 5 seconds to cancel. | 5 seconds to cancel, and it also shows the location. |

Choosing by hand takes one more action, because community and personal emergencies are now separated. The shortest path is voice.

---

## 4. New in Milestone 2

- **AI feature:** it detects the emergency type from what the person says. The [report](FuncionalidadIA_en.md) includes the autonomy contract, the error matrix, the HAI audit and the evaluation plan.
- **Improvements from the HAI audit:** the app shows what it heard, the countdown shows the location and there is a “Change type” button to correct the AI. They are on the “Versión con auditoría HAI” page in Figma and in the demo app.
- **Microphone permission:** it was added to the permissions screen, because listening needs it.
- **Android demo app:** it lets people go through the app on a phone. The AI is simulated with rules and nobody is really notified.
- **Repository in two languages:** the README, the emergency definition, the AI feature, the flows, the AI Usage Log and this document are in Spanish and English.

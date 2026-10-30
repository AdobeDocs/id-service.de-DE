---
description: Häufig gestellte Fragen zu den Funktionen, der Funktionalität und den Problemen bezüglich anderer CX Enterprise-Lösungen mit dem Besucher-ID-Service.
keywords: Besucher-ID-Service
title: Häufig gestellte Fragen zu anderen CX Enterprise-Lösungen
exl-id: d1164951-01c9-4375-981a-f87d8a280e4b
TQID: https://experienceleague.adobe.com/fn7ZHenELGcFGr3PI8cQRr0xk4xEIEqB180kDWTe4KM
product_v2:
  - id: e1971122-7081-4556-9222-8a31bd71800c
    internal-label: Experience Cloud Services
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 09ee359440c122702a6ce83708c98af3862c9cc9
workflow-type: tm+mt
source-wordcount: 164
ht-degree: 7%

---

# Häufig gestellte Fragen zu anderen CX Enterprise-Lösungen{#faqs-for-other-experience-cloud-solutions}

Häufig gestellte Fragen zu den Funktionen, der Funktionalität und den Problemen bezüglich anderer CX Enterprise-Lösungen mit dem Besucher-ID-Service.

## Analytics und Audience Manager {#section-b3dd206d497041acb04554c6fb1c912a}

**Wird der Besuchsverlauf eines Benutzers aus Adobe Analytics nach Audience Manager exportiert, nachdem ich den Besucher-ID-Service implementiert habe?**

Hierbei gibt es zwei Möglichkeiten:

* Wenn ein(e) Benutzende(r) Besuchsaktivitäten durchführt, nachdem der Besucher-ID-Service implementiert wurde, werden der/die Besuchende und sein Verlauf in den Datenexport nach Audience Manager einbezogen.
* Wenn nach der Implementierung des Besucher-ID-Service keine Besucheraktivität vorhanden ist, werden der Besucher und sein Verlauf nicht in den Datenexport nach Audience Manager einbezogen. Da keine neue Aktivität vorhanden ist, können wir die Analytics-ID nicht mit der ECID verknüpfen.


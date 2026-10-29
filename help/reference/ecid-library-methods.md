---
title: Methoden für die ECID-Bibliothek in einer Safari-ITP-Umgebung
description: Dokumentation für die Adobe ECID-Bibliothek (Besucher-ID-Dienst).
exl-id: ac1d1ee1-2b5f-457a-a694-60bb4c960ae7
TQID: https://experienceleague.adobe.com/GwI5LkCBXGiKyfjGm6bOqbyGbHQ2GwW64PeyLIrl3Ck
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
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 09ee359440c122702a6ce83708c98af3862c9cc9
workflow-type: tm+mt
source-wordcount: 825
ht-degree: 75%

---

# Methoden für die ECID-Bibliothek in einer Safari-ITP-Umgebung

>[!NOTE]
>
>Es wurden Aktualisierungen vorgenommen, um die neuesten Änderungen an ITP widerzuspiegeln, die am 12. November 2020 als Teil der Big Sur OS-Version veröffentlicht wurden.

Da Safari per ITP das domänenübergreifende Tracking einschränkt, setzt Adobe für Bibliotheken Best Practices ein, die einerseits Kunden unterstützen und andererseits auch den Datenschutz und die Wahlfreiheit der Konsumenten berücksichtigen.

Seit dem 10. November 2020 ist der Ablauf aller persistenten First-Party-Cookies, die über die document.cookie-API, häufig als „Client-seitige“ Cookies bezeichnet, und Cookies, die über First-Party-CNAME-Implementierungen in Safari- und mobilen iOS-Browsern gesetzt werden, auf sieben Tage begrenzt. Drittanbieter-Cookies werden, wie in früheren Versionen von ITP beschrieben, weiterhin blockiert. Weitere Informationen zu ITP 2.1 und den Auswirkungen von Adobe-Lösungen finden Sie unter [Auswirkungen von Safari ITP 2.1 auf Adobe Experience Platform-Kunden](https://medium.com/adobetech/safari-itp-2-1-impact-on-adobe-experience-cloud-customers-9439cecb55ac).

## Änderungen, Methoden und Konfigurationen in Verbindung mit ITP

Wenn zusätzliche Methoden zum Tracking in Safari entwickelt werden, werden sie auf dieser Seite hinzugefügt.

>[!NOTE]
>
>Für die folgende Dokumentation gilt: *ECID* = *MID* = *MCID*.

Unten finden Sie weitere Informationen zu ITP und zur Nutzung der ECID-Bibliothek.

## Aktuelles Verhalten der ECID-Bibliothek mit ITP und dem WebKit von Apple

ITP 2.1 beeinträchtigt die Möglichkeit, clientseitige Cookies zu schreiben, wodurch Kunden keine präzisen Besucher-Trackinginformationen bereitgestellt werden können. Daher wird eine Änderung an den CNAME-Tracking-Servern von Adobe vorgenommen, um die ECID des Besuchers in einem Erstanbieter-Cookie zu speichern.

Diese Änderung ist nur für ECID-Kunden hilfreich, die einen Analytics-CNAME im Erstanbieterkontext verwenden. Wenn Sie Analytics-Kunde sind, der derzeit keinen CNAME verwendet, oder kein Analytics-Kunde sind, sind Sie dennoch zu einem CNAME-Eintrag berechtigt. Wenden Sie sich an die Kundenunterstützung oder Ihren Kundenbetreuer, um sich für einen [CNAME](https://experienceleague.adobe.com/docs/core-services/interface/ec-cookies/cookies-first-party.html?lang=de) zu registrieren.

Aktualisieren auf ECID Library v. 4.3.0 +, um diese Änderung zu nutzen.

Im Folgenden werden das Verhalten der ECID-Bibliothek mit ITP 2.1 und die neuesten Änderungen erläutert, die Apple im Rahmen der Big Sur-Version vorgenommen hat.

**Design**

Sobald eine ID-Anforderung an demdex.net gesendet und eine ECID abgerufen wird, wird eine ID-Anforderung an die Domain des Kunden gesendet, sofern ein Trackingserver in Ihrer ECID-Bibliothek eingerichtet ist. Dieser Endpunkt liest den ecid-Parameter aus der Abfragezeichenfolge und setzt ein neues [Cookie](/help/introduction/cookies.md), das nur die ECID und ein Ablaufdatum umfasst, das zwei Jahre in der Zukunft liegt. Jedes Mal, wenn dieser Endpunkt auf diese Weise aufgerufen wird, wird das `s_ecid`-Cookie mit einem Ablaufdatum von zwei Jahren ab dem Zeitpunkt dieses Aufrufs umgeschrieben. Die ECID-Bibliothek muss auf Version 4.3.0 aktualisiert werden, damit der Wert dieses Cookies abgerufen werden kann.

>[!IMPORTANT]
>
>Im Rahmen der Big Sur-Aktualisierungen wird ein über CNAME festgelegtes `s_ecid` Cookie auch sieben Tage bis zu seinem Ablauf gespeichert.

Dieses neue `s_ecid`-Cookie hat denselben Opt-out-Status wie das AMCV-Cookie. Wenn die ECID im `s_ecid`-Cookie gelesen wird, wird demdex sofort aufgerufen, um den aktuellen Opt-out-Status für diese ID abzufragen, und im AMCV-Cookie gespeichert.

Wenn sich Ihr Kunde per Opt-out vom Analytics-Tracking anhand dieser [Methode](https://experienceleague.adobe.com/docs/analytics/implementation/js/opt-out.html?lang=de) abgemeldet hat, wird dieses `s_ecid`-Cookie gelöscht.

Der Name des Trackingservers sollte der VisitorJS-Bibliothek unter Verwendung von `trackingServer` oder `trackingServerSecure` bereitgestellt werden, wenn die Bibliothek initialisiert wird. Dies sollte mit der `trackingServer`-Konfiguration in den Analytics-Konfigurationen übereinstimmen.

Wenn Sie sich gegen diese Methode entscheiden, fügen Sie Ihrer ECID-Bibliotheksimplementierung die folgende Konfiguration hinzu: `discardtrackingServerECID`. Wenn diese Konfiguration auf „true“ gesetzt ist, liest die Visitor-Bibliothek die vom Erstanbieter-Trackingserver festgelegte MID nicht.

![](assets/itp-proposal-v1.png)

## Verwendung der appendVisitorIDsTo-Methode für das domänenübergreifende Tracking (innerhalb der Domänen Ihres Unternehmens)

Mit dieser Funktion können Sie die ECID domänenübergreifend freigeben, wenn Browser Drittanbieter-Cookies blockieren. Um diese Funktion verwenden zu können, müssen Sie den Besucher-ID-Service implementiert haben und Eigentümer der Quell- und Ziel-Domains sein. Verfügbar in `VisitorAPI.js` Version 1.7.0 oder höher (aber nicht in Version 1.10.0).

**Design**

* Wenn ein Besucher zu Ihren anderen Domänen navigiert, gibt Visitor.appendVisitorIDsTo(url) eine URL zurück, bei der ECID als Abfrageparameter angehängt ist.

  Verwenden Sie diese URL zur Umleitung von der ursprünglichen Domain zur Zieldomäne.

* Der Besucher-ID-Dienst-Code in der Ziel-Domain extrahiert die ECID aus der URL, anstatt eine Anfrage für die ID dieses Besuchers an Adobe zu senden.

  Diese Anforderung schließt die Drittanbieter-Cookie-ID ein, die in diesem Fall nicht verfügbar ist.

* Der Besucher-ID-Dienst-Code auf der Zielseite verwendet die übergebene ECID, um den Besucher zu verfolgen.

  >[!NOTE]
  >Wenn die Zielseite bereits eine ECID aus vorherigen Besuchen hat, wird die Entscheidung zum Überschreiben des vorhandenen Cookies durch diese Konfiguration gesteuert: overwriteCrossDomainMCIDAndAID. Weitere Informationen zu dieser Konfiguration finden Sie unter [overwriteCrossDomainMCIDAndAID](/help/library/function-vars/overwrite-visitor-id.md).
  >
  >Weitere Informationen zu dieser Methode finden Sie auf der Seite [appendVisitorIDsTo (Cross Domain Tracking)](/help/library/get-set/appendvisitorid.md).


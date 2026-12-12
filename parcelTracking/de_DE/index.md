---
layout: default
title: Plugin „Sendungsverfolgung“ – Dokumentation
lang: de_DE
pluginId: parcelTracking
---

# Übersicht

Mit diesem Plugin können Sie Ihre Sendungen der wichtigsten französischen und internationalen Versanddienstleister (La Poste, Mondial Relay, Relais Colis, Colis Privé, Aliexpress, Shein, Amazon, eBay, FedEx, UPS, ...) über Ihr [**17Track**](https://www.17track.net/)-Konto verfolgen.

Mit dem kostenlosen 17Track-Konto können Sie bis zu **40 Pakete gleichzeitig** verfolgen, ohne monatliches Kontingent: Jedes archivierte Paket gibt einen Platz frei. Das Plugin archiviert Pakete automatisch 15 Tage nach ihrer Zustellung.

Einige Versanddienstleister (Mondial Relay, Colis Privé, ...) verlangen eine **Postleitzahl**, um die Sendungsverfolgung zu ermöglichen, was über das 17Track-Konto jedoch nicht übermittelt werden kann. Für diese Versanddienstleister kann das Plugin zusätzlich die API von [**Ship24**](https://www.ship24.com) nutzen (optional, kostenloses Kontingent von 10 Sendungen pro Monat).

> **Tipp**
>
> Die **Mindestversion von Jeedom**, die für den ordnungsgemäßen Betrieb des Plugins erforderlich ist, ist **Version 4.4**
> Das Plugin ist bereits mit der **Version 4.6** von Jeedom sowie den **Debian-12-Versionen** kompatibel.

# Installation

Das Plugin lässt sich wie jedes andere Plugin auf Jeedom über den Market installieren.

# Konfiguration

## 17track-Einstellungen

1. Erstellen Sie ein kostenloses Konto auf [www.17track.net](https://www.17track.net/) oder melden Sie sich mit Ihrem bestehenden Konto an
2. Geben Sie auf der Konfigurationsseite des Plugins die **E-Mail-Adresse** und das **Passwort** Ihres 17Track-Kontos ein.
3. Klicken Sie auf die Schaltfläche **Überprüfen**: Das Plugin testet die Verbindung und zeigt die Anzahl der derzeit in Ihrem Konto verfolgten Sendungen an (maximal 40).
4. Die **Liste der Transportunternehmen** stammt direkt von 17Track. Sie wird täglich im Rahmen des täglichen Cron-Jobs aktualisiert, und Sie können sie jederzeit über die entsprechende Schaltfläche aktualisieren.

## Ship24-Einstellungen (optional)

Ship24 wird nur für Versanddienstleister verwendet, die eine Postleitzahl verlangen (Mondial Relay, Colis Privé, ...). Alle anderen Sendungen werden weiterhin über 17Track verfolgt.

1. Erstellen Sie ein kostenloses Konto auf [www.ship24.com](https://www.ship24.com) und aktivieren Sie das kostenlose Angebot auf der Registerkarte **Tracking API** (10 Pakete pro Monat, API inklusive)
2. Kopieren Sie Ihren API-Schlüssel aus Ihrem [Ship24-Dashboard](https://dashboard.ship24.com/) und fügen Sie ihn in die Plugin-Konfiguration ein
3. Klicken Sie auf die Schaltfläche **Überprüfen**: Das Plugin überprüft den Schlüssel und zeigt die Anzahl der in diesem Monat genutzten Ship24-Sendungen an
4. Die **Liste der Ship24-Versanddienstleister** wird beim Speichern der Konfiguration automatisch geladen und anschließend täglich aktualisiert. Das Plugin ordnet ihr automatisch die 17Track-Versanddienstleister zu. Sie können sie jederzeit über die entsprechende Schaltfläche aktualisieren.

> **Tipp**
>
> Nur die Erstellung einer Sendungsverfolgung verbraucht das Ship24-Kontingent: Nachfolgende Aktualisierungen sind kostenlos. Wenn das monatliche Kontingent aufgebraucht ist, werden neue Pakete automatisch über 17Track verfolgt (ohne Postleitzahl besteht jedoch die Gefahr, dass die Sendungsverfolgung unvollständig ist).

## Optionale Einstellungen des Plugins

- **Standard-Übergeordnetes Objekt**: Automatisches Hinzufügen des angegebenen Objekts bei der Erstellung neuer Pakete
- **Lagerzeit der Geräte nach der Lieferung (in Tagen)**: Automatische Auslistung der Geräte X Tage nach ihrer Lieferung

## Benachrichtigungseinstellungen

Geben Sie diese Einstellungen ein, wenn Sie bei jedem neuen Ereignis bezüglich Ihrer Pakete benachrichtigt werden möchten.

- Die ersten beiden Zeilen beziehen sich auf das Versenden von Benachrichtigungen über einen Befehl vom Typ „Nachricht“

Option: Sie können die Nachricht mithilfe der folgenden Tags anpassen: `#name#`, `#trackingId#`, `#carrier#`, `#status#`, `#lastState#`, `#date#`, `#time#`, `#location#` und `#url#`

Sie können die ordnungsgemäße Funktion durch das Versenden einer Testbenachrichtigung überprüfen
- Die letzten beiden Zeilen beziehen sich auf das Versenden von Benachrichtigungen über ein Szenario

Sie können die folgenden Tags verwenden: `#name#`, `#object#`, `#trackingId#`, `#carrier#`, `#status#`, `#lastState#`, `#date#`, `#time#`, `#location#` und `#url#`

So funktionieren sie: `nomdusuivi=#name#`, wobei „nomdusuivi“ der Name des Tags und „#name#“ der Wert des Tags ist

## Widget-Einstellungen

4 mögliche Optionen:

- Kein Widget (Sie erhalten nur Benachrichtigungen)
- Ein Widget pro Paket
- Ein einziges Widget für alle Pakete
- Ein Widget pro Paket + das einzigartige Widget

Denken Sie daran, die Konfiguration **zu speichern**.

![Paketverfolgung konfigurieren](../images/config_parcelTracking.png)

> **Tipp**
>
> Um die Fernunterstützung zu erleichtern, wird empfohlen, die Protokolle auf den **Debug-Modus** einzustellen.

# Anwendung

1. Starten Sie das Plugin, das sich in der Kategorie **Organisation** des Menüs **Plugins** befindet
2. Fügen Sie ein Gerät hinzu, wie jedes andere Gerät in Jeedom, oder direkt über die Widgets (Symbol <img src="../images/plus-solid.svg" class="inline-img" width="15" height="15">)
3. Geben Sie den Namen Ihres Pakets, die Sendungsverfolgungsnummer und, falls bekannt, den Spediteur an. Um den Spediteur zu finden, geben Sie mindestens zwei Zeichen in das Suchfeld ein: Es wird eine Liste der entsprechenden Spediteure angezeigt (eine Stecknadel kennzeichnet Spediteure, für die eine zusätzliche Angabe erforderlich ist).
4. Wenn der Versanddienstleister eine Postleitzahl verlangt und ein Ship24-Schlüssel angegeben ist, erscheint das Feld **Postleitzahl**: Geben Sie die Postleitzahl des Empfängers ein
5. Vor der Erfassung zeigt Ihnen die Zeile **Sendungsverfolgung** an, über welchen Dienst das Paket verfolgt wird (17Track oder Ship24), und bei Ship24 die Anzahl der in diesem Monat bereits genutzten Pakete
6. Speichern Sie die Daten und starten Sie anschließend eine **Erfassung**, damit das Paket erfasst wird, und vergewissern Sie sich, dass dieser Vorgang erfolgreich war (grüne Benachrichtigung). Die Zeile **Aktuelle Quelle** gibt dann den Dienst an, der das Paket tatsächlich verfolgt

> **Tipp**
>
> Wenn der Versanddienstleister andere Angaben als die Postleitzahl verlangt (die letzten vier Ziffern der Telefonnummer, Versanddatum usw.) oder wenn kein Ship24-Schlüssel angegeben wurde, wird eine Warnmeldung angezeigt: Das Paket wird über 17Track verfolgt, und die Sendungsverfolgung funktioniert möglicherweise nicht.

> **Tipp**
>
> Wenn Sie nach der ersten **erfolgreichen** Registrierung den Spediteur ändern müssen, können Sie dies über die Schaltfläche „Aktualisieren“ tun. Wenn Sie die Postleitzahl hinzufügen oder ändern, starten Sie einfach eine **neue Registrierung**: Das Paket wird dann auf Ship24 umgestellt. Bitte beachten Sie, dass die Sendungsverfolgungsdaten nach einer Aktualisierung manchmal nicht sofort angezeigt werden. Warten Sie 1 bis 2 Stunden. Nach Ablauf dieser Zeit ist es ratsam, das Paket zu löschen und es **mit allen aktuellen Parametern bereits bei der ersten Registrierung** neu anzulegen.

![Eqt-Sendungsverfolgung](../images/eqt_parcelTracking.png)

# Steuerungen

Derzeit gibt es mehrere Befehle, die im Folgenden beschrieben werden.

> **Tipp**
>
> Wenn die Abfrage den Status „nicht verfügbar“ zurückgibt, bedeutet dies, dass die entsprechenden Informationen in der Sendungsverfolgung nicht vorhanden sind.

## Info

| Befehl | Beschreibung |
|---|---|
| **Sendungsstatus** | Sendungsstatus: NotFound (nicht gefunden), InfoReceived (angenommen), InTransit (unterwegs), OutForDelivery (wird zugestellt), AvailableForPickup (abholbereit), DeliveryFailure (Zustellung fehlgeschlagen), Delivered (zugestellt), Exception, Expired (abgelaufen) |
| **Spediteur** | Name des Hauptspediteurs |
| **Herkunft** | Herkunftsland des Pakets |
| **Bestimmungsort** | Bestimmungsland des Pakets |
| **Status** | Liste aller Lieferphasen |
| **Letztes Ereignis** | Datum und Uhrzeit des letzten vom Transportunternehmen gesendeten Ereignisses. Wird zum Versenden von Benachrichtigungen verwendet |
| **Aktueller Status** | Zuletzt vom Spediteur übermittelter Status. Wird für den Versand von Benachrichtigungen verwendet |
| **Lieferdatum** | nur verfügbar, wenn das Paket zugestellt wurde |
| **Sendungsverfolgung** | Dienst zur Sendungsverfolgung: 17track oder ship24 |

> **Tipp**
>
> Die Status **InfoReceived** und **OutForDelivery** werden nur für Sendungen bereitgestellt, die über Ship24 verfolgt werden. Das 17Track-Konto übermittelt diese Status nicht.

## Aktion

| Befehl | Beschreibung |
|---|---|
| **Aktualisieren** | aktualisiert alle Informationen zum Paket |

# Dashboard

Das Plugin enthält zwei benutzerdefinierte Widgets, mit denen alle Informationen zu den Paketen angezeigt werden können. Sie haben die Wahl zwischen:

- Ein Widget pro Paket: Spediteur, Route, Versand- und Liefertermine, Etappen und Fortschritt, letztes Ereignis und vollständiger Verlauf

![Widget](../images/widget.png)

- Ein einziges Widget für alle Pakete mit Filtern nach Status (in Bearbeitung, zur Abholung, Probleme, zugestellt)

![globales Widget](../images/widget_global.png)

- die oben genannten Widgets parallel

Bei jedem Widget öffnet das Logo des Sendungsverfolgungsdienstes (17Track oder Ship24) direkt dessen Dashboard. Beim Einzel-Widget wird dieses Logo zudem bei jedem Paket angezeigt.

In jedem Fall haben Sie die Möglichkeit, Pakete zu löschen (Symbol <img src="../images/trash-solid.svg" class="inline-img" width="15" height="15">) oder ein neues hinzuzufügen (Symbol <img src="../images/plus-solid.svg" class="inline-img" width="15" height="15">) direkt über die Widgets hinzuzufügen.

> **Achtung**
>
> Das einzigartige Widget ist auf der Seite „Geräte“ des Plugins sichtbar. Es darf unter keinen Umständen gelöscht werden. Sollte es versehentlich gelöscht werden, müssen Sie lediglich eine Neuinstallation des Plugins erzwingen (kein Datenverlust), woraufhin es wiederhergestellt wird.

# Aktualisierung

## Automatik

- Die Paketinformationen werden **alle 10 Minuten** aktualisiert
- Ein täglicher CRON-Job archiviert die in den letzten 15 Tagen zugestellten Pakete (17Track und Ship24), löscht die Pakete entsprechend der konfigurierten Aufbewahrungsdauer und aktualisiert die Spediteurlisten sowie die Zähler von 17Track und Ship24

## Handbuch

Sie können jederzeit den Befehl **Aktualisieren** verwenden, um die Paketinformationen zu aktualisieren.

# Roadmap & Support

Dieses Plugin wird im Laufe der Zeit entsprechend Ihren Anforderungen und den Möglichkeiten der APIs von 17Track und Ship24 weiterentwickelt.

> **Tipp**
>
> Sie können Ihren Verbesserungsvorschlag einreichen, indem Sie auf [GitHub](https://github.com/Xav-74/parcelTracking/issues/new) ein „Enhancement“-Issue erstellen.
> Zögern Sie auch nicht, sich in der Jeedom-Community über dieses Plugin auszutauschen!

Im Falle einer Störung können Sie direkt von der Hauptseite des Plugins aus ein Thema in der Community erstellen. Die relevanten Informationen zu Jeedom und dem Plugin werden automatisch hinzugefügt. Zögern Sie auch nicht, die parcelTracking-Protokolle (Debug-Modus) zu kopieren, um eine schnellere Lösung zu ermöglichen!

![Community](../images/community.png)

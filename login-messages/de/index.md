---
layout: default
lang: de
alt: /login-messages/
title: Login Messages – Hilfe
description: Hilfe zu Login Messages (Anmeldehinweise), einer Erweiterung für Microsoft Dynamics 365 Business Central von BC Nexus.
---

# Login Messages (Anmeldehinweise)

Hilfe zur Erweiterung für Microsoft Dynamics 365 Business Central
{: .subtitle}

Login Messages zeigt **beim Anmelden an Business Central ein Fenster mit Bild und/oder formatiertem Text** – nur im
eingerichteten Zeitraum.

- Weihnachtsgrüße, Wartungsfenster, Termine für den Periodenabschluss, neue Abläufe, Warnungen.
- Für **alle Benutzer** oder nur für bestimmte **Benutzer, Rollen oder Sicherheitsgruppen** – z. B. nur den Einkauf.
- Bilder in **Originalqualität**, auch **animierte GIFs**.
- Benutzer können das Fenster schließen oder **Nicht mehr anzeigen** wählen.
- **Sicher:** Schnittstellen, Webdienste, Aufgabenwarteschlange und Hintergrundsitzungen sind nicht betroffen, und die
  Anmeldung wird nie blockiert.

<div class="toc" markdown="1">
1. [Hinweis einrichten](#hinweis-einrichten)
2. [Bild und Text](#bild-und-text)
3. [Zeitraum und Häufigkeit](#zeitraum-und-häufigkeit)
4. [Empfänger](#empfänger)
5. [Was Benutzer sehen](#was-benutzer-sehen)
6. [Berechtigungen](#berechtigungen)
7. [Häufige Fragen](#häufige-fragen)
</div>

## Hinweis einrichten

1. Suchen Sie (**Alt+Q**) nach **Anmeldehinweise** und wählen Sie **Neu**.
2. Geben Sie einen **Code** (z. B. `XMAS2026`), eine **Beschreibung** (nur für Sie) und den **Titel** des Fensters ein
   (z. B. *Frohe Weihnachten*).
3. Fügen Sie ein **Bild** und/oder einen **Text** hinzu (siehe unten).
4. Geben Sie **Startdatum/-uhrzeit** und **Enddatum/-uhrzeit** ein.
5. Wählen Sie **Vorschau** – Sie sehen das Fenster genau so, wie die Benutzer es sehen.
6. Schalten Sie **Aktiv** ein.

Aktivieren geht nur mit Titel, Bild oder Text sowie einem Zeitraum, dessen Ende nach dem Start liegt.
Nichts ist fest programmiert: Für den nächsten Anlass legen Sie einfach einen neuen Hinweis an.

| Feld | Bedeutung |
|---|---|
| Code | Kennzeichnet den Hinweis. |
| Beschreibung | Interne Notiz, Benutzer sehen sie nicht. |
| Titel | Titel des Fensters. |
| Mandant | Leer = alle Mandanten, sonst nur in diesem Mandanten. |
| Zielgruppe | **Alle Benutzer** oder **Bestimmte Empfänger** (siehe [Empfänger](#empfänger)). |
| Anzeigen | Wie oft ein Benutzer den Hinweis sieht (siehe [Zeitraum und Häufigkeit](#zeitraum-und-häufigkeit)). |
| Aktiv | Nur aktive Hinweise werden angezeigt. |

## Bild und Text

- **Bild importieren**: JPG, PNG oder animiertes GIF, höchstens 3 MB. Gut sieht etwa 800 × 450 Pixel aus. Ein
  vorhandenes Bild wird ersetzt. **Bild löschen** entfernt es.
- **Text**: formatierter Text mit Fett, Aufzählungen, Farben und Links. Links öffnen sich in einem neuen Browser-Tab.
- Das Bild erscheint in voller Breite über dem Text.

Ändern Sie Bild oder Text eines aktiven Hinweises, fragt Login Messages, ob er allen Benutzern, die *Nicht mehr
anzeigen* gewählt haben, erneut angezeigt werden soll.

## Zeitraum und Häufigkeit

Der Hinweis erscheint von **Startdatum/-uhrzeit** bis **Enddatum/-uhrzeit**. Datum und Uhrzeit geben Sie in Ihrer
eigenen Zeitzone ein; für den ganzen letzten Tag 23:59 eintragen.

**Anzeigen** legt fest, wie oft ein Benutzer ihn sieht:

| Anzeigen | Bedeutung |
|---|---|
| Bei jeder Anmeldung (30 Minuten Pause) | Bei jeder Anmeldung, aber nicht erneut innerhalb von 30 Minuten. Ein Mandantenwechsel oder ein Link auf Business Central startet eine neue Sitzung – die Pause verhindert, dass das Fenster jedes Mal aufgeht. |
| Einmal pro Tag | Bei der ersten Anmeldung jedes Tages. |
| Nur einmal | Ein einziges Mal je Benutzer. |

Ein Hinweis gilt als gesehen, wenn der Benutzer das Fenster schließt.

Sind mehrere Hinweise gleichzeitig gültig, erscheint der mit dem **spätesten Start**.

**Für alle Benutzer wieder anzeigen** setzt *Nicht mehr anzeigen* und die Pause für alle Benutzer zurück.

## Empfänger

Bei **Zielgruppe = Bestimmte Empfänger** sehen nur die Benutzer aus der Liste **Empfänger** den Hinweis. Ein Benutzer
sieht ihn, wenn er zu **mindestens einer** Zeile passt:

| Art | Code |
|---|---|
| Benutzer | Benutzername |
| Rolle | Profil-ID der Rolle, z. B. *ORDER PROCESSOR* – die Rolle, mit der der Benutzer arbeitet |
| Sicherheitsgruppe | Code einer Sicherheitsgruppe (Gruppe in Microsoft Entra ID) |

## Was Benutzer sehen

Nach der Anmeldung öffnet sich ein Fenster mit Titel, Bild und Text:

- **Schließen** – das Fenster geht zu; der Hinweis kommt wieder gemäß *Anzeigen*.
- **Nicht mehr anzeigen** – dieser Benutzer sieht diesen Hinweis nicht mehr.

Das Fenster erscheint nur im Web-Client und in den Business-Central-Apps (Desktop, Tablet, Telefon).

## Berechtigungen

- **Anmeldehinweise - Admin** (`BNX LOGIN MSG ADMIN`): Hinweise einrichten.
- Alle anderen Benutzer sehen die Hinweise **ohne** Berechtigungssatz.

## Häufige Fragen

**Blockiert das Fenster die Anmeldung, wenn etwas schiefgeht?**
Nein. Fehler werden abgefangen; Business Central öffnet sich wie gewohnt.

**Bekommen Schnittstellen oder die Aufgabenwarteschlange das Fenster?**
Nein. Nur interaktive Anmeldungen im Web-Client und in den Apps.

**Warum hat ein Benutzer den Hinweis nach dem Mandantenwechsel nicht erneut gesehen?**
Bei *Bei jeder Anmeldung* gibt es nach dem Anzeigen 30 Minuten Pause.

**Kann ich eine Abteilung ansprechen?**
Verwenden Sie die Rolle (das Profil) der Abteilung oder eine Sicherheitsgruppe mit ihren Benutzern.

Fragen oder Probleme? Schreiben Sie an [support@bc-nexus.de](mailto:support@bc-nexus.de).

---
layout: default
lang: de
alt: /price-import/
title: Price Import – Hilfe
description: Hilfe zu Price Import (Preisimport), einer Erweiterung für Microsoft Dynamics 365 Business Central von BC Nexus.
---

# Price Import (Preisimport)

Hilfe zur Erweiterung für Microsoft Dynamics 365 Business Central
{: .subtitle}

Price Import lädt Lieferantenpreislisten und neue Verkaufspreise aus **Excel- oder CSV-Dateien** in die Preislisten
von Business Central – **erst prüfen, sehen was sich ändert, dann übernehmen und bei Bedarf zurücknehmen.**

- Jede Zeile wird geprüft, bevor sich etwas ändert.
- Eine Vorschau zeigt neue, ersetzte, geänderte und unveränderte Preise mit der Abweichung in Prozent.
- Bisherige Preise **enden am Vortag** des neuen Startdatums, statt überschrieben zu werden – die Preishistorie bleibt.
- Jede Änderung wird mit den alten Werten protokolliert; ein ganzer Import lässt sich zurücknehmen.

**Voraussetzung:** die neue Preisfindung mit Preislisten. In der **Funktionsverwaltung** muss
*Feature Update: Neue Verkaufspreisfunktion* eingeschaltet sein.

<div class="toc" markdown="1">
1. [Schnellstart mit den Beispielen](#schnellstart-mit-den-beispielen)
2. [Importvorlagen](#importvorlagen)
3. [Einen Import durchführen](#einen-import-durchführen)
4. [Prüfen und Vorschau](#prüfen-und-vorschau)
5. [Übernehmen](#übernehmen)
6. [Protokoll und Rückgängig](#protokoll-und-rückgängig)
7. [Berechtigungen](#berechtigungen)
8. [Häufige Fragen](#häufige-fragen)
</div>

## Schnellstart mit den Beispielen

1. Über die Suche (**Alt+Q**) **Preisimportvorlagen** öffnen und **Beispielvorlagen anlegen** wählen. Es entstehen drei
   Vorlagen:
   - **SAMPLE-SALES** – Verkaufspreise für alle Debitoren, Staffeln in Zeilen,
   - **SAMPLE-GROUP** – Preise für eine Debitorenpreisgruppe, Staffeln in Spalten,
   - **SAMPLE-PURCH** – Einkaufspreise je Kreditor mit Zeilenrabatt.
2. Eine Vorlage öffnen und **Beispieldatei herunterladen** wählen. Sie erhalten eine Excel-Datei mit den ersten
   Artikeln Ihres Mandanten, passend zur Vorlage.
3. An der Vorlage **Neuer Import** wählen und mit [Einen Import durchführen](#einen-import-durchführen) weitermachen.

## Importvorlagen

Eine Vorlage beschreibt die Datei und wohin die Preise gehen. Sie wird einmal je Dateiaufbau eingerichtet (z. B. je
Lieferant).

| Gruppe | Feld | Bedeutung |
|---|---|---|
| Allgemein | Preistyp | Verkauf oder Einkauf |
| | Ziel | **Feste Preisliste** (alle Zeilen in eine Preisliste) oder **Preisliste je Zeile** (Preisliste wird je Zuweisung gesucht oder angelegt) |
| | Preislistencode | die feste Preisliste |
| | Zuweisen zu Art | Alle Debitoren, Debitor, Debitorenpreisgruppe, Alle Kreditoren, Kreditor |
| | Nummernserie neue Preislisten | Nummernserie für Preislisten, die der Import anlegt (leer = aus der Einrichtung) |
| | Neue Zeilen aktivieren | neue Zeilen in aktiven Preislisten sind sofort aktiv; sonst Entwürfe, bis sie überprüft werden |
| | Preise inkl. MwSt. | muss zur Preisliste passen |
| Artikel | Artikelfindung | Artikelnr., Artikelreferenz oder Kreditor-Artikelnr. |
| | Artikelkategoriefilter | nur Artikel dieser Kategorien |
| Datei | Dateityp, Blattname, Zeilennr. Überschriften, Erste Datenzeile | Aufbau der Datei |
| | CSV-Feldtrennzeichen, CSV-Codepage | für CSV-Dateien |
| | Dezimaltrennzeichen, Datumsreihenfolge | wie Zahlen und Datumsangaben als Text gelesen werden |
| | Staffelformat | **Lang** (eine Zeile je Staffel) oder **Breit** (Menge 1 / Preis 1 … in Spalten) |
| | Vorgabe Währungscode, Vorgabe Einheit | gelten, wenn die Datei keinen Wert hat |
| Prüfungen | Preis 0 erlaubt | Preis 0 ist ein Fehler, außer er ist erlaubt |
| | Warnung ab Abweichung % | größere Abweichungen vom aktuellen Preis werden markiert |

**Spalten:** Für jeden Wert (Artikel, Variantencode, Einheitencode, Mindestmenge, Preis, Zeilenrabatt %, Währungscode,
Startdatum, Enddatum, Zuweisen zu Nr., Beschreibung, Staffelmenge, Staffelpreis) die **Spaltenüberschrift** oder den
**Spaltenbuchstaben** eintragen. Werte, die nicht in der Datei stehen, kommen aus den Vorgaben oder vom bisherigen
Preis.

## Einen Import durchführen

1. **Preisimporte** suchen und **Neu** wählen (oder an einer Vorlage **Neuer Import**).
2. Den **Vorlagencode** wählen. Optional **Vorgabe Startdatum** und **Vorgabe Enddatum** setzen – sie gelten für Preise
   ohne Datum in der Datei.
3. **Datei hochladen und einlesen** wählen und die Datei auswählen. Bei Excel-Dateien mit mehreren Blättern wählen Sie
   das Blatt. **Datei erneut einlesen** liest dieselbe Datei noch einmal, z. B. nach geänderten Vorgaben.

## Prüfen und Vorschau

**Prüfen** wählen. Jede Zeile bekommt einen **Status** (OK, Warnung, Fehler), eine **Meldung** und eine **Aktion**:

| Aktion | Bedeutung |
|---|---|
| Neu | für Artikel, Einheit, Mindestmenge und Zuweisung gibt es noch keinen Preis |
| Ersetzen (alten Preis beenden) | der aktuelle Preis endet am Vortag des neuen Startdatums, eine neue Zeile kommt hinzu |
| Ändern (gleiches Startdatum) | es gibt einen Preis mit demselben Startdatum, er wird geändert |
| Unverändert | der Preis ist gleich – es passiert nichts |
| Überspringen | die Zeile ist ausgeschlossen |

Zeilen mit **Fehlern** behalten die Aktion, die sie hätten, werden aber nicht übernommen.

Die **Übersicht** zeigt Anzahl Zeilen, neue, geänderte und unveränderte Preise, Preiserhöhungen und -senkungen, große
Abweichungen, Warnungen, Fehler und **Neue Preislisten**. In den Zeilen sehen Sie **Alter Preis**, **Neuer Preis** und
**Abweichung %**.

Zeilen können Sie direkt korrigieren oder **Ausgeschlossen** setzen; **Zeilen mit Fehlern ausschließen** schließt alle
fehlerhaften Zeilen auf einmal aus.

Typische Prüfungen: Artikel nicht gefunden oder gesperrt, unbekannte Einheit oder Währung, Datumsangaben, Preise unter 0,
Rabatte außerhalb 0–100, Zuweisung passt nicht zum Preistyp, Dubletten in der Datei und **mehrdeutige Zahlen** wie
„1.990“ ohne Dezimaltrennzeichen.

## Übernehmen

**Übernehmen** wählen. Eine Rückfrage zeigt die Zahlen noch einmal. Alles wird in **einer Transaktion** übernommen:

- bisherige Preise bekommen ein Enddatum einen Tag vor dem neuen Startdatum – gelöscht wird nichts,
- neue Zeilen kommen hinzu; fehlende Preislisten werden angelegt,
- Werte, die nicht in der Datei stehen (z. B. der Zeilenrabatt), werden vom bisherigen Preis übernommen.

Neue Zeilen in **aktiven** Preislisten sind Entwürfe, außer die Vorlage aktiviert sie. Nach dem Übernehmen werden Sie
gefragt, ob sie gleich überprüft werden sollen; später geht das mit **Preislisten überprüfen** am Import
(Standardfunktion *Zeilen überprüfen* für jede Preisliste des Imports). Vom Import angelegte Preislisten sind Entwürfe –
aktivieren Sie sie in der Preisliste.

## Protokoll und Rückgängig

**Protokoll** (unter *Zugehörig*) zeigt jede Änderung: Zeile eingefügt, Enddatum gesetzt, Zeile geändert, Preisliste
angelegt – mit alten und neuen Werten.

**Rückgängig** setzt den Import zurück: eingefügte Zeilen werden gelöscht, Enddaten und Preise zurückgesetzt, leere
vom Import angelegte Preislisten gelöscht.

- Zeilen, die **nach dem Import geändert** wurden (z. B. von Hand), bleiben unberührt; das Protokoll zeigt den Grund.
  Sie werden gefragt, ob der Rest zurückgesetzt werden soll.
- Aktive Zeilen löschen geht nur mit *Bearbeiten von aktiven Preisen zulassen* in der Preiseinrichtung – sonst steht
  eine Meldung im Protokoll.

## Berechtigungen

| Berechtigungssatz | Für wen |
|---|---|
| Preisimport - Benutzer (BNX PRICE IMP. USER) | alle, die mit vorhandenen Vorlagen Preise importieren |
| Preisimport - Admin (BNX PRICE IMP. ADMIN) | wer Vorlagen einrichtet (enthält die Benutzerrechte) |

Zusätzlich sind die **Standardrechte zum Bearbeiten von Preislisten** nötig, z. B. *D365 SALES PRICE, EDIT* oder
*D365 PURCH PRICE, EDIT*. Eine Lizenz brauchen nur die Benutzer, die mit Price Import arbeiten.

## Häufige Fragen

**Die Prüfung meldet „Zuweisen zu Nr. fehlt“.**
Die Vorlage weist Preise Debitoren, Debitorenpreisgruppen oder Kreditoren zu, die Zeile hat in der Spalte „Zuweisen zu
Nr.“ aber keinen Wert.

**Warum ist „1.990“ ein Fehler?**
Ohne Dezimaltrennzeichen kann das 1.990 oder 1,99 sein. Stellen Sie das **Dezimaltrennzeichen** in der Vorlage ein oder
verwenden Sie in Excel echte Zahlenzellen.

**Warum sind die neuen Preise nicht aktiv?**
Neue Zeilen in aktiven Preislisten sind Entwürfe (wie im Standard). Wählen Sie am Import **Preislisten überprüfen** oder
in der Preisliste *Zeilen überprüfen*.

**Kann ich in eine Preisliste ohne „Aktualisieren von Standardwerten zulassen“ importieren?**
Ja, als feste Preisliste – dann müssen Startdatum, Enddatum und Währung der Zeilen aber zum Preislistenkopf passen.

**Wie ist es mit großen Dateien?**
Price Import arbeitet im Vordergrund. Sehr große Dateien (Zehntausende Zeilen) dauern eine Weile.

---

Fragen oder Probleme? Schreiben Sie an [support@bc-nexus.de](mailto:support@bc-nexus.de).

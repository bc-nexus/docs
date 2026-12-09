---
layout: default
lang: de
alt: /stock-allotment/
title: Stock Allotment – Hilfe
description: Hilfe zu Stock Allotment (Bestandszuteilung), einer Erweiterung für Microsoft Dynamics 365 Business Central von BC Nexus.
---

# Stock Allotment (Bestandszuteilung)

Hilfe zur Erweiterung für Microsoft Dynamics 365 Business Central
{: .subtitle}

Die Bestandszuteilung beantwortet je Artikel eine Frage: **Wie viel darf ich einem einzelnen Kunden heute
und zu jedem kommenden Wareneingang zusagen, ohne die normalen Aufträge aller anderen Kunden bis zur
nächsten Lieferung zu gefährden?**

Dafür hält sie einen **Schutzbestand** zurück. Er beruht auf dem Normalverbrauch der Vergangenheit und reicht
bis zum nächsten Zugang. Jeder Kunde bekommt immer seine **Zuteilungsmenge**, also die Menge eines normalen
Auftrags. Was darüber hinaus frei ist, kann in größeren Mengen verkauft werden.

Zusätzlich zeigt eine **Express-Sicht**, wie viel mehr möglich ist, wenn offene Bestellungen z. B. von See-
auf Luftfracht umgestellt werden.

| Begriff | Bedeutung |
|---|---|
| **Zuteilungsmenge** | Menge, die jeder Kunde pro Auftrag immer bekommen soll (Feld am Artikel) |
| **Normalverbrauch je Tag** | Verkäufe der Vergangenheit – nur Posten bis zur Zuteilungsmenge – geteilt durch die Tage. Große Einzelaufträge verfälschen den Wert nicht. |
| **Schutzbestand** | Normalverbrauch je Tag × Tage bis zum nächsten Zugang: Diese Menge bleibt für die normalen Aufträge aller Kunden zurück. |
| **Zuteilbar je Kunde** | Überschuss über den Schutzbestand plus Zuteilungsmenge, höchstens der freie Bestand |
| **Express** | dieselbe Rechnung, aber umstellbare Bestellungen kommen früher |

<div class="toc" markdown="1">
1. [Einrichtung](#einrichtung)
2. [Bestandszuteilung öffnen](#bestandszuteilung-öffnen)
3. [Das Ergebnis lesen](#das-ergebnis-lesen)
4. [Ereignisse](#ereignisse)
5. [Berechtigungen](#berechtigungen)
6. [Häufige Fragen](#häufige-fragen)
</div>

## Einrichtung

Die Einrichtung macht einmalig eine Person aus IT oder Logistik mit dem Berechtigungssatz
**Bestandszuteilung - Admin**.

1. Über die Suche (**Alt+Q**) **Einrichtung Bestandszuteilung** öffnen.
2. **Zuteilungsmenge:** Feld leer lassen, dann gilt das neue Feld **Zuteilungsmenge** auf der Artikelkarte
   (unter Sicherheitsbestand). Wenn Sie schon ein eigenes Artikelfeld dafür pflegen (Ganzzahl oder Dezimal),
   wählen Sie es mit „…“ aus.
3. **Normalverbrauch:**
   - **Mindestrückblick (Tage)**: so viele Tage Vergangenheit werden mindestens ausgewertet (Vorgabe 90).
     Ist die Beschaffungszeit länger, gilt die Beschaffungszeit.
   - **Verbrauch im Normalverbrauch berücksichtigen**: Wenn eingeschaltet, zählt neben Verkäufen auch der
     Verbrauch durch Fertigungsaufträge.
4. **Zusätzliche Ereignisse** (optional): Verkaufsrahmenaufträge als Bedarf, Rahmenbestellungen als Zugang
   (jeweils nur die noch nicht abgerufene Menge).
5. **Lagerorte:** alle Lagerorte eintragen, deren Bestand zählt. Einen Lagerort markieren und darunter die
   **ausgeschlossenen Lagerplätze** eintragen (z. B. Wareneingang oder Qualitätsprüfung) – deren Bestand gilt
   nicht als verfügbar.
6. **Express-Regeln** (optional): eine Zeile je Lieferbedingung, die auf Expressfracht umgestellt werden kann:

| Feld | Beispiel | Bedeutung |
|---|---|---|
| Lieferbedingung Standard | SEE | Lieferbedingung im Bestellkopf, die umgestellt werden kann |
| Lagerortcode, Kreditorennr. | leer | Regel nur für diesen Lagerort/Kreditor; leer = alle. Die genaueste Regel gewinnt. |
| Lieferbedingung Express | LUFT | nur zur Information |
| Umstellfrist | 10T | Umstellbar ist eine Bestellung, deren erwarteter Wareneingang am oder nach Arbeitsdatum + 10 Tage liegt. |
| Laufzeit Express | 5T | Express-Eingang = Arbeitsdatum + 5 Tage. Ohne Laufzeit wird die Regel ignoriert. |

> Der **Lieferbedingungscode** einer Einkaufsbestellung steht im Inforegister **Rechnungsdetails**, nicht
> unter Lieferung. Ist er leer, ist die Bestellung nicht umstellbar.

7. An den Artikeln die **Zuteilungsmenge** pflegen. Ohne Zuteilungsmenge rechnet die Seite mit 0: Dann ist
   nur der Überschuss über dem Schutzbestand zuteilbar.
8. Jeder Artikel braucht eine **Beschaffungszeit** (Artikelkarte oder Lagerhaltungsdaten), sonst bricht die
   Bestandszuteilung mit einer Meldung ab.

## Bestandszuteilung öffnen

- Auf der **Artikelkarte** oder **Artikelübersicht** **Artikelverfügbarkeit nach** → **Bestandszuteilung**,
- auf einer **Verkaufsauftragszeile** **Artikelverfügbarkeit nach** → **Bestandszuteilung**, oder
- über die Suche **Bestandszuteilung** öffnen und oben die Artikelnummer eingeben.

Der Kopf zeigt:

| Feld | Inhalt |
|---|---|
| Zuteilungsmenge | aus dem Artikel (bzw. dem Feld aus der Einrichtung) |
| Beschaffungszeit, Ende Beschaffungszeit | aus den Lagerhaltungsdaten, wenn genau ein Lagerort eingerichtet ist, sonst vom Artikel; Ende = Arbeitsdatum + Beschaffungszeit |
| Normalverbrauch je Tag, Normalverbrauch aus | der Tageswert und woraus er berechnet ist (z. B. „Verkäufe der letzten 90 Tage“) |
| Verfügbarer Bestand | Bestand am Arbeitsdatum in den eingerichteten Lagerorten, ohne ausgeschlossene Lagerplätze |

## Das Ergebnis lesen

Eine Zeile für das Arbeitsdatum und eine für jeden Zugang bis zum Ende der Beschaffungszeit.

| Spalte | Bedeutung |
|---|---|
| Datum, Beschreibung | Arbeitsdatum bzw. Datum des Zugangs, mit den Belegen |
| Zugang (Standard) | Menge, die an diesem Tag eintrifft; am Arbeitsdatum der verfügbare Bestand plus überfällige Zugänge |
| Schutzbestand | bleibt bis zum nächsten Zugang für die normalen Aufträge zurück |
| **Zuteilbar je Kunde (Standard)** | **so viel kann ein einzelner Kunde ab diesem Datum bekommen** |
| Frei gesamt (Standard) | Bestand ohne Schutzbestand (Zugänge minus alle offenen Bedarfe) |
| Zugang / Zuteilbar je Kunde / Frei gesamt (Express) | dasselbe, wenn alle umstellbaren Bestellungen auf Express umgestellt werden |
| Ohne Zuschlag | so viel bekommt der Kunde ohne Expresszuschlag. Schafft der Standard die Zuteilungsmenge nicht, Express aber schon, steht hier die Zuteilungsmenge: Die Expresskosten trägt dann das Unternehmen. |
| Zusätzlich mit Zuschlag | Mehrmenge, wenn der Kunde den Expresszuschlag bezahlt |
| Zuteilungsmenge erreicht | ob ein Kunde an diesem Datum im Standard mindestens die Zuteilungsmenge bekommt |

### Beispiel

Zuteilungsmenge 10, Normalverbrauch 1 Stück je Tag, heute 20 Stück verfügbar, in 20 Tagen kommen 50.
Bis zum Zugang bleiben 20 Stück als Schutzbestand zurück (1 × 20 Tage). Ein einzelner Kunde bekommt heute
trotzdem seine **10**, mehr nicht. Ab dem Zugang in 20 Tagen ist mehr zuteilbar.

### Aktionen

- **Neu berechnen**: mit den aktuellen Daten neu rechnen.
- **Ereignisse**: siehe unten.
- **Artikelkarte**, **Einrichtung**.

## Ereignisse

**Ereignisse** listet alle Zugänge und Bedarfe, auf denen die Rechnung beruht.

| Spalte | Inhalt |
|---|---|
| Ursprüngliches Datum, Datum (Standard), Datum (Express) | Datum des Belegs und das in der Rechnung verwendete Datum; bei umstellbaren Bestellungen das Express-Datum |
| Art, Beschreibung, Belegnr., Herkunft, Lagerortcode | das Ereignis und sein Beleg |
| Menge | Zugang positiv, Bedarf negativ |
| Über Zuteilungsmenge | Bedarf größer als die Zuteilungsmenge – zählt voll |
| Auf Express umstellbar | eine Express-Regel passt und die Umstellfrist ist eingehalten |
| Nach Wiederbeschaffungszeit | das Ereignis liegt nach dem Ende der Beschaffungszeit und wird nicht verwendet |
| Lieferbedingungscode | bei Bestellungen die Lieferbedingung aus dem Bestellkopf – zeigt, warum eine Bestellung umstellbar ist oder nicht |

**Beleg anzeigen** öffnet den markierten Beleg.

## Berechtigungen

| Berechtigungssatz | Für wen |
|---|---|
| Bestandszuteilung - Benutzer (BNX ALLOTMENT USER) | Alle, die die Bestandszuteilung ansehen |
| Bestandszuteilung - Admin (BNX ALLOTMENT ADMIN) | Wer die Einrichtung pflegt (enthält die Benutzerrechte) |

Eine Lizenz brauchen nur die Benutzer, die mit Stock Allotment arbeiten.

Zusätzlich sind **Leserechte auf die Standarddaten** nötig, die ausgewertet werden: Artikel und
Lagerhaltungsdaten, Artikelposten (für den Normalverbrauch), Lagerplatzposten (für den Anfangsbestand) und die
Belege der Standard-Verfügbarkeitsberechnung. Das Feld **Zuteilungsmenge** an der Artikelkarte pflegt, wer
Artikel ändern darf.

## Häufige Fragen

**Warum ist „Zuteilbar je Kunde“ heute so klein, obwohl Bestand da ist?**
Weil der Schutzbestand bis zum nächsten Zugang für die normalen Aufträge zurückbleibt. **Ereignisse** und die
Spalte **Schutzbestand** zeigen, woraus er sich ergibt.

**Ein großer Auftrag senkt den Normalverbrauch nicht?**
Richtig: Posten über der Zuteilungsmenge zählen nicht zum Normalverbrauch. Als offener Bedarf zählen große
Aufträge aber voll.

**Eine Bestellung ist nicht „Auf Express umstellbar“.**
Prüfen Sie in den Ereignissen die Spalte **Lieferbedingungscode** (in der Bestellung steht er im Inforegister
**Rechnungsdetails**), ob es eine passende Express-Regel gibt und ob der erwartete Wareneingang weit genug in
der Zukunft liegt (Umstellfrist).

**Die Meldung „Artikel … hat keine Beschaffungszeit“ erscheint.**
Am Artikel oder in den Lagerhaltungsdaten eine Beschaffungszeit eintragen, z. B. 30T.

**Die Meldung „Für die Bestandszuteilung sind keine Lagerorte eingerichtet.“ erscheint.**
**Einrichtung Bestandszuteilung** öffnen und mindestens einen Lagerort eintragen.

**Der Artikel hat noch keine Verkäufe.**
Dann ergibt sich der Normalverbrauch aus Meldebestand geteilt durch Beschaffungszeit („Meldebestand /
Beschaffungszeit (keine Verkaufshistorie)“). Ohne Meldebestand ist der Normalverbrauch 0, und es wird kein
Schutzbestand zurückgehalten.

**Welches Datum ist „heute“?**
Das Arbeitsdatum (Meine Einstellungen).

**Was zählt noch nicht?**
Varianten werden zusammen gerechnet (kein Variantenfilter). Die Lagerdurchlaufzeit wird beim Express-Datum noch
nicht addiert.

---

Fragen oder Probleme? Schreiben Sie an [support@bc-nexus.de](mailto:support@bc-nexus.de).

---
layout: default
lang: de
alt: /stock-timeline/
title: Stock Timeline – Hilfe
description: Hilfe zu Stock Timeline (Bestandszeitachse) für Microsoft Dynamics 365 Business Central.
---

# Stock Timeline

Hilfe zur Erweiterung für Microsoft Dynamics 365 Business Central · in der deutschen Oberfläche „Bestandszeitachse“
{: .subtitle}

Stock Timeline zeigt, wie sich der Bestand eines Artikels in den nächsten Tagen und Wochen
voraussichtlich entwickelt – als Wasserfall-Diagramm mit echter Zeitachse und als Liste aller Zugänge
und Bedarfe.

Der Unterschied zu den Standardseiten: Der **Anfangsbestand zählt nur Ware auf Lagerplätzen, die
wirklich verfügbar sind.** Bestand auf Plätzen wie Wareneingang, Qualitätsprüfung, Sperrlager oder
Warenausgang kann je Lagerort ausgeschlossen werden. So sehen Sie früher, wann es eng wird.

<div class="toc" markdown="1">
1. [Einrichtung](#einrichtung)
2. [Bestandszeitachse öffnen](#bestandszeitachse-öffnen)
3. [Das Diagramm lesen](#das-diagramm-lesen)
4. [Die Liste unter dem Diagramm](#die-liste-unter-dem-diagramm)
5. [Was wird berücksichtigt?](#was-wird-berücksichtigt)
6. [Engpassliste](#engpassliste)
7. [Berechtigungen](#berechtigungen)
8. [Häufige Fragen](#häufige-fragen)
</div>

## Einrichtung

Die Einrichtung erledigt einmalig eine Person aus IT oder Logistik mit dem Berechtigungssatz
**Bestandszeitachse - Admin**.

1. Über die Suche (**Alt+Q**) **Einrichtung Bestandszeitachse** öffnen.
2. Unter **Lagerorte** alle Lagerorte eintragen, deren Bestand zählen soll.
3. Einen Lagerort markieren und darunter bei **Ausgeschlossene und markierte Lagerplätze des markierten
   Lagerorts** Plätze mit besonderer Behandlung eintragen:
   - **Ausschließen**: Die Ware gilt **nicht** als verfügbar (z. B. Sperrlager, Warenausgang).
   - **Mitzählen und gelb markieren**: Die Ware zählt zum Anfangsbestand, wird aber **gelb** im unteren Teil
     des Anfangsbalkens gezeigt (z. B. Wareneingang, Wareneingangsprüfung – die Ware ist da, aber noch nicht
     eingelagert).

   Das geht nur bei Lagerorten mit **Lagerplatz obligatorisch**; bei Lagerorten ohne Lagerplätze wird der
   Bestand aus den Artikelposten berechnet.
4. Optional unter **Zusätzliche Ereignisse** festlegen, was außer normalen Belegen mitzählt:

| Option | Wirkung |
|---|---|
| Verkaufsrahmenaufträge einbeziehen | Noch nicht abgerufene Mengen aus Verkaufsrahmenaufträgen zählen als Bedarf. |
| Rahmenbestellungen einbeziehen | Noch nicht gelieferte und nicht abgerufene Mengen aus Rahmenbestellungen zählen als Zugang (zum erwarteten Wareneingangsdatum). |
| Absatzplanung | Die gewählte Absatzplanung zählt als Bedarf – nur der Teil, der noch nicht durch Aufträge gedeckt ist. |
| Planungsvorschläge einbeziehen | Zeilen aus dem Planungsvorschlag (neue Aufträge, Änderungen, Stornos) werden mitgerechnet. |

Ohne diese Optionen rechnet Stock Timeline nur mit echten Belegen. Abgerufene Aufträge werden nicht
doppelt gezählt.

5. Optional unter **Anzeige**:

| Feld | Wirkung |
|---|---|
| Zusätzliches Artikelfeld | Ein beliebiges normales Feld der Artikeltabelle – auch aus anderen Erweiterungen, z. B. ein Servicegrad. Sein Wert erscheint mit der Feldbezeichnung oben auf der Bestandszeitachse. |
| Sicherheitsbestand ausblenden | Blendet Feld und Linie für den Sicherheitsbestand aus. |
| Codeunit weitere Verfügbarkeit | Eine Codeunit mit `TableNo = Item`, z. B. aus einer eigenen Erweiterung. Auf der Bestandszeitachse erscheint dann eine Aktion, die diese Codeunit für den aktuellen Artikel startet. |
| Bezeichnung Aktion weitere Verfügbarkeit | Name dieser Aktion: „Weitere Verfügbarkeit“, „Service Level“ oder „Zuteilung“. |

Nach einer Änderung der Einrichtung die Bestandszeitachse neu öffnen.

## Bestandszeitachse öffnen

- **Artikelkarte** oder **Artikelübersicht** → **Artikelverfügbarkeit nach** → **Bestandszeitachse**, oder
- über die Suche **Bestandszeitachse** und oben die Artikelnummer eingeben.

Im Kopf stehen:

| Feld | Inhalt |
|---|---|
| Artikelnr., Beschreibung | der gewählte Artikel |
| Sicherheitsbestand, Meldebestand | aus den Lagerhaltungsdaten, wenn die Zeitachse genau einen Lagerort umfasst und es dafür Lagerhaltungsdaten gibt – sonst von der Artikelkarte |
| Beschaffungszeit | nach derselben Regel aus Lagerhaltungsdaten oder Artikelkarte |
| Zusätzliches Artikelfeld | nur, wenn in der Einrichtung gewählt |
| Variantenfilter | nur bei Artikeln mit Varianten: Zeitachse für eine oder einige Varianten; leer = alle |

## Das Diagramm lesen

| Element | Bedeutung |
|---|---|
| **Grauer Balken** am Anfang | Verfügbarer Anfangsbestand am Arbeitsdatum, ohne ausgeschlossene Lagerplätze |
| **Gelber Teil** des Anfangsbalkens | Teil des Anfangsbestands auf Plätzen mit der Behandlung **Mitzählen und gelb markieren** (auch in Legende und Tooltip) |
| **Grüner Balken** | Zugang (z. B. Bestellung, Fertigungsauftrag, Umlagerung) – der Bestand steigt |
| **Roter Balken** | Bedarf (z. B. Verkaufsauftrag, Komponentenbedarf) – der Bestand sinkt |
| **Balken mit gestricheltem Rand** am Arbeitsdatum | **Überfällig**: alle Zugänge bzw. Bedarfe mit Datum in der Vergangenheit, zu je einem Balken zusammengefasst |
| **Dunkle Linie** | Voraussichtlicher Bestand zwischen den Ereignissen |
| **Rot hinterlegter Bereich** | Bestand unter null – hier fehlt Ware |
| **Gestrichelte Linie orange** (waagerecht) | Meldebestand |
| **Gestrichelte Linie rot** (waagerecht) | Sicherheitsbestand |
| **Gestrichelte Linie lila** (senkrecht), „WBZ“ | Arbeitsdatum plus Beschaffungszeit. Was links davon fehlt, lässt sich mit einer neuen Bestellung nicht mehr rechtzeitig decken. |

- Mehrere Ereignisse am selben Tag stehen als Stufen nebeneinander.
- Die Zeitachse ist maßstabsgetreu: Weiter auseinanderliegende Termine haben mehr Abstand.
- **Maus über einen Balken:** Datum, Herkunft, Beleg, Auftragsnr., Menge und Bestand danach.
  Beim Überfällig-Balken: Anzahl der Ereignisse, Zeitraum und Summe.
- **Klick auf einen Balken** öffnet den Beleg (nicht beim Überfällig-Balken – die einzelnen
  Belege stehen in der Liste).

### Zoomen

1. Im Diagramm mit gedrückter linker Maustaste einen **Zeitraum aufziehen**.
2. Das Diagramm zeigt nur noch diesen Zeitraum, die Bestandsachse passt sich an. Sie können im
   vergrößerten Bild erneut aufziehen.
3. Zurück: **Alles anzeigen** oder **Doppelklick** ins Diagramm.

Die Liste unter dem Diagramm bleibt beim Zoomen vollständig.

## Die Liste unter dem Diagramm

Jede Zeile ist ein Ereignis, die erste Zeile ist der Anfangsbestand.

| Spalte | Inhalt |
|---|---|
| Datum | Termin des Ereignisses (bei überfälligen das ursprüngliche Datum) |
| Beschreibung | Debitor, Kreditor oder Text |
| Art | Verkauf, Einkauf, Umlagerung, Fertigung, Komponente, Rahmenauftrag … |
| Belegnr. | Nummer des Belegs |
| Auftragsnr. | Bei Fertigungsaufträgen und ihren Komponenten der zugehörige Verkaufsauftrag (aus der Herkunft des Fertigungsauftrags oder über Reservierung/Auftragsverfolgung; mehrere durch Komma getrennt) |
| Zugewiesene Benutzer-ID | Benutzer, der dem Beleg zugewiesen ist – leer bei Planungsvorschlag und Absatzplanung |
| Herkunft | Belegart |
| Menge | Zugang positiv, Bedarf negativ (in Basiseinheit) |
| Voraussichtlicher Lagerbestand | Bestand nach diesem Ereignis – **rot**, wenn negativ |
| Davon auf markierten Lagerplätzen | Nur in der Zeile Anfangsbestand: der Teil auf Plätzen mit der Behandlung Mitzählen und gelb markieren |

Aktionen: **Aktualisieren** (neu berechnen), **Beleg anzeigen** (markierte Zeile öffnen),
**Einrichtung** und – wenn eingerichtet – die Aktion für die weitere Verfügbarkeit.

## Was wird berücksichtigt?

**Immer:** Einkaufs- und Verkaufsaufträge einschließlich Reklamationen, Umlagerungsaufträge,
Fertigungsaufträge (geplant, fest geplant, freigegeben) mit Komponenten, Montageaufträge,
Serviceaufträge und Projekte – wie in der Standardseite **Artikelverfügbarkeit nach Ereignis**, nur mit
dem lagerplatzgenauen Anfangsbestand.

**Nur wenn eingeschaltet:** Verkaufsrahmenaufträge, Rahmenbestellungen, Absatzplanung und Planungsvorschläge.

**Nicht berücksichtigt:** Direktlieferungen.

## Engpassliste

Die Engpassliste zeigt **alle Bedarfe, die innerhalb der Beschaffungszeit nicht gedeckt sind** – über alle
Artikel, mit einem Terminvorschlag.

**Öffnen:** über die Suche **Engpassliste**. **Berechnen** erstellt die Liste neu und ersetzt das alte
Ergebnis. Die Liste bleibt bis zur nächsten Berechnung gespeichert; die Spalte **Berechnet am** zeigt, von
wann sie ist.

**Was steht drin?** Jeder Bedarf, nach dem der voraussichtliche Bestand unter null fällt – vom Überfälligen
bis **Arbeitsdatum + Beschaffungszeit** (wie die WBZ-Linie der Bestandszeitachse) – aber nur

- Zeilen aus **freigegebenen Verkaufsaufträgen** und
- **Komponenten von Fertigungsaufträgen**, die zu einem freigegebenen Verkaufsauftrag gehören oder zu gar
  keinem (Lagerfertigung).

Alle anderen Belege zählen im Bestand mit, erscheinen aber nicht in der Liste. Gerechnet wird wie in der
Bestandszeitachse (gleiche Lagerorte, Lagerplätze und Optionen der Einrichtung). Artikel mit Varianten
werden je Variante geprüft.

| Spalte | Inhalt |
|---|---|
| Bedarfsdatum | Termin des Bedarfs – **rot**, wenn überfällig |
| Artikelnr., Beschreibung, Art, Belegnr., Auftragsnr., Herkunft | wie in der Bestandszeitachse |
| Zugewiesene Benutzer-ID | wie in der Bestandszeitachse |
| Bedarfsmenge | Menge des Bedarfs |
| **Fehlmenge** | Der Teil des Bedarfs, der nicht gedeckt ist |
| Nächster Zugang am | Datum des nächsten Zugangs nach dem Bedarf (Beleg einblendbar) |
| **Terminvorschlag** | Frühester Tag, ab dem der Bestand für diesen Bedarf reicht und bis zum Ende der Beschaffungszeit nicht mehr unter null fällt – frühestens das Arbeitsdatum. **Leer**, wenn die bekannten Zugänge innerhalb der Beschaffungszeit nicht reichen. |

**Aktionen:** **Beleg anzeigen**, **Bestandszeitachse** (des Artikels), **Nur meine Zeilen** / **Alle
Zeilen** (Filter auf die zugewiesene Benutzer-ID), **Einrichtung**.

**Einrichtung, Gruppe Engpassliste:**

- **Artikelfilter**: Feld auswählen und festlegen, welche Artikel geprüft werden (z. B. nach
  Artikelkategorie oder Lagerbuchungsgruppe). Leer = alle Lagerartikel.
- **Zeitraum Engpassliste ohne Beschaffungszeit**: gilt für Artikel ohne Beschaffungszeit, z. B. 4W.
  Leer = alle künftigen Bedarfe dieser Artikel.

### Automatische Berechnung

**Automatische Berechnung** öffnet den Aufgabenwarteschlangenposten der Engpassliste. Beim ersten Mal wird
er angelegt: Montag bis Freitag um 05:00, Status **Angehalten**. Zeiten prüfen und den Status auf
**Bereit** setzen – dann ist die Liste morgens fertig. Während der Berechnung bleibt die bisherige Liste
lesbar; das neue Ergebnis ersetzt sie am Ende.

## Berechtigungen

| Berechtigungssatz | Für wen |
|---|---|
| Bestandszeitachse - Benutzer (BNX TIMELINE USER) | Alle, die die Bestandszeitachse ansehen |
| Bestandszeitachse - Admin (BNX TIMELINE ADMIN) | Wer die Einrichtung pflegt (enthält die Benutzerrechte) |

Lizenzen brauchen nur die Benutzer, die mit Stock Timeline arbeiten.

Zusätzlich sind **Leserechte auf die Standarddaten** nötig, die ausgewertet werden. Die
Bestandszeitachse zeigt nur, was der Benutzer auch sonst sehen darf:

- Artikel, Varianten und Lagerhaltungsdaten,
- **Lagerplatzposten** (für den Anfangsbestand),
- die Belege aus der Standard-Verfügbarkeitsberechnung: Einkauf, Verkauf, Umlagerung, Fertigung,
  Montage, Service und Projekte,
- je nach Einrichtung Rahmenaufträge, Rahmenbestellungen, Absatzplanung und Planungsvorschlag.

Zum Berechnen der Engpassliste genügt **Bestandszeitachse - Benutzer**. Für die automatische Berechnung
braucht man zusätzlich die üblichen Rechte für die Aufgabenwarteschlange.

Faustregel: Wer schon **Artikelverfügbarkeit nach Ereignis** öffnen kann, dem fehlt meist höchstens
das Leserecht auf die Lagerplatzposten. Für **Beleg anzeigen** braucht der Benutzer außerdem das Recht,
die jeweilige Belegseite zu öffnen. Für die Aktion der weiteren Verfügbarkeit braucht er das
Ausführungsrecht auf die eingerichtete Codeunit – das regelt die Erweiterung, aus der sie stammt.

## Häufige Fragen

**Warum ist der Anfangsbestand kleiner als der Lagerbestand auf der Artikelkarte?**
Ware auf ausgeschlossenen Lagerplätzen und an nicht eingerichteten Lagerorten zählt nicht. Ware auf
markierten Lagerplätzen zählt mit – sie ist der gelbe Teil des Anfangsbalkens.

**Was bedeutet der Balken mit gestricheltem Rand?**
Belege, deren Termin schon vorbei ist. Sie zählen ab dem Arbeitsdatum, sind im Diagramm
zusammengefasst und stehen einzeln in der Liste.

**Es erscheint „Für die Bestandszeitachse sind keine Lagerorte eingerichtet“.**
Auf **Einrichtung öffnen** klicken und mindestens einen Lagerort eintragen.

**Die Linie für Sicherheits- oder Meldebestand fehlt.**
Die Linien erscheinen nur bei einem Wert größer als null (in den Lagerhaltungsdaten bzw. auf der
Artikelkarte, siehe oben). Der Sicherheitsbestand kann außerdem in der Einrichtung ausgeblendet sein.

**Die WBZ-Linie fehlt.**
Für den Artikel bzw. in den Lagerhaltungsdaten ist keine Beschaffungszeit gepflegt.

**Welches Datum ist „heute“?**
Das Arbeitsdatum (Meine Einstellungen).

---

Fragen oder Probleme? Schreiben Sie an [support@bc-nexus.de](mailto:support@bc-nexus.de).

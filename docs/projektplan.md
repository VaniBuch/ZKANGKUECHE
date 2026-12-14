# Projektplan ZKANGKUECHE · Restaurant-Planspiel

Planungsstand 14.12.2026 · Zeitraum 14.12.2026 bis 12.02.2027 · SAP EAD · ABAP

**Ziel:** Jens soll einen Restaurantabend selbst im SAP-System durchspielen können. Florian, Vanessa und Ali entwickeln in sieben Phasen jeweils parallel und prüfen die Übergaben gemeinsam.

## So arbeiten wir

- Jeder arbeitet seine Aufgaben selbstständig ab und hakt sie in dieser Datei ab (aus [ ] wird [x]).
- Jede Woche zeigen wir Jens in 30 Minuten den aktuellen Stand. Andere Kundenaufträge haben Vorrang.
- Florian verantwortet Einkauf und Lager, Vanessa Service und Bestellung, Ali Formulare und Projektleitung.
- Testring: Florian prüft Vanessa, Vanessa prüft Ali, Ali prüft Florian.

| Priorität | Bedeutung |
|---|---|
| **P1** Kritisch | Voraussetzung für andere Aufgaben oder für die Abnahme |
| **P2** Wichtig | Für die vollständigen Kundenanforderungen vorgesehen |
| **P3** Optional | Erweiterung bei freier Kapazität nach den Pflichtaufgaben |

## Phasen

| Phase | Zeitraum | Gemeinsames Ergebnis |
|---|---|---|
| 01 | 14.–18.12.2026 | Erster gemeinsamer Geschäftsvorfall |
| – | 21.12.26–03.01.27 | Weihnachtspause |
| 02 | 04.–08.01.2027 | Stammdaten und erster Einkauf |
| 03 | 11.–15.01.2027 | Tischbestellung bis zur Bezahlung |
| 04 | 18.–22.01.2027 | Firmenkunden, Mahnwesen und Inventur |
| 05 | 25.–29.01.2027 | Cockpit und vollständiger Restaurantabend |
| 06 | 01.–05.02.2027 | Geprüftes System und zwei Generalproben |
| 07 | 08.–12.02.2027 | Live-Abnahme und Abschlussprotokoll |

## Vor dem Start bestätigen

Die Zuordnung von Rezepturen und Cockpit-Oberfläche zu Vanessa sowie von Kundenstammdaten zu Ali ist ein Vorschlag. Die Lieferantenrechnungsprüfung bleibt bis zur Klärung mit Jens außerhalb des Plans. Die bestehende TSE-Kasse bleibt im Einsatz.

---

## Phase 01 · 14.–18.12.2026 · Grundlagen und erster Geschäftsvorfall

Wir erfassen Tisch 4 einmal und nutzen die Bestellung für den Warenverbrauch und den Rechnungsentwurf.

**Florian · Einkauf und Lager**
- [ ] P1 Technische Voraussetzungen im EAD prüfen
- [ ] P1 Materialstamm und Mengeneinheiten definieren
- [ ] P1 Beispielmaterialien bereitstellen
- [ ] P1 Testbestand anlegen
- [ ] P1 Schnittstelle für den Warenverbrauch festlegen
- [ ] P2 Erste Verbrauchslogik entwickeln

**Vanessa · Service und Bestellung**
- [ ] P1 Bestellkopf und Bestellpositionen definieren
- [ ] P1 Struktur der Speisekarte festlegen
- [ ] P1 Beispielgerichte anlegen
- [ ] P1 Rezepturen definieren
- [ ] P1 Erste Tischbestellung entwickeln
- [ ] P1 Datenübergabe an Florian und Ali vorbereiten
- [ ] P2 Erste Benutzeroberfläche erstellen

**Ali · Formulare und Projektleitung**
- [ ] P1 Benötigte Formulare identifizieren
- [ ] P1 Formulartechnologie im EAD prüfen
- [ ] P1 Benötigte Rechnungsdaten definieren
- [ ] P1 Rechnungsstruktur erstellen
- [ ] P1 Rechnungsentwurf mit Testdaten entwickeln
- [ ] P1 Gemeinsame Schnittstellen dokumentieren
- [ ] P2 Einheitliches Formularlayout entwickeln

**Abstimmung im Team:** Alle starten mit T4-001. Vanessa übergibt Florian die Zutatenmengen und Ali die Verkaufspositionen. Bis die Übergabe funktioniert, nutzt jeder dieselben Testwerte.

**Gemeinsames Ergebnis:** Zwei Lachsgerichte und ein Riesling ergeben 52,20 €. Von 8.000 g Lachs bleiben 7.640 g. Ein zweiter Klick darf den Bestand nicht erneut senken. Simulationen bleiben als solche gekennzeichnet.

---

## Phase 02 · 04.–08.01.2027 · Stammdaten und Beschaffung

Wir stellen die Grunddaten für den Restaurantbetrieb bereit und testen den Weg von der Bestellung beim Lieferanten bis zur Wareneingangsbuchung.

**Florian · Einkauf und Lager**
- [ ] P1 Lieferantenstammdaten anlegen
- [ ] P1 Materialstammdaten vervollständigen
- [ ] P1 Einkaufspreise und Bestelleinheiten pflegen
- [ ] P1 Lieferantenbestellung entwickeln
- [ ] P1 Wareneingang entwickeln
- [ ] P2 Mindestbestände definieren
- [ ] P2 Bestellvorschläge entwickeln
- [ ] P1 Lieferantenbestellung versenden

**Vanessa · Service und Bestellung**
- [ ] P1 Speisekartenverwaltung entwickeln
- [ ] P1 Rezepturen mit Materialien verbinden
- [ ] P1 Tischverwaltung entwickeln
- [ ] P1 Preise und Artikelarten verwalten
- [ ] P1 Küchenansicht vorbereiten
- [ ] P2 Firmenbestellungen vorbereiten
- [ ] P2 Tageskartenverwaltung entwickeln

**Ali · Formulare und Projektleitung**
- [ ] P1 Kundenstammdaten konzipieren und anlegen
- [ ] P1 Firmenkundenverwaltung vorbereiten
- [ ] P1 Steuerlogik prüfen und entwickeln
- [ ] P1 Rechnungsformular vervollständigen
- [ ] P1 Formularschnittstellen bereitstellen
- [ ] P2 Bei Bedarf ein Bestellformular für Florian entwickeln
- [ ] P2 Wiederverwendbare Formularkomponenten erstellen

**Abstimmung im Team:** Florian liefert die Materialnummern für Vanessas Rezepte. Ali und Vanessa stimmen die Firmen-ID ab. Den Versandweg klärt Florian mit Jens.

**Gemeinsames Ergebnis:** Lieferanten, Materialien, Kunden, Gerichte und Preise sind verfügbar. Von 7 kg bestelltem Lachs kommen 6,8 kg an. Aus 1,2 kg Anfangsbestand werden 8 kg.

---

## Phase 03 · 11.–15.01.2027 · Restaurantbetrieb und Integration

Ein Gast bestellt. Die Küche sieht den Auftrag, das Lager bucht den Verbrauch und der Gast erhält eine Rechnung.

**Florian · Einkauf und Lager**
- [ ] P1 Bestandsprüfung bereitstellen
- [ ] P1 Automatische Warenentnahme entwickeln
- [ ] P1 Rezepturverbrauch integrieren
- [ ] P1 Stornobuchungen ermöglichen
- [ ] P1 Doppelte Warenbewegungen verhindern
- [ ] P2 Bestandsübersicht vervollständigen

**Vanessa · Service und Bestellung**
- [ ] P1 Tischbestellung vervollständigen
- [ ] P1 Bestellung an die Küche übergeben
- [ ] P1 Warenverbrauch auslösen
- [ ] P1 Bestellstatus verwalten
- [ ] P1 Bestellung an die Abrechnung übergeben
- [ ] P1 Rechnungsteilung ermöglichen
- [ ] P2 Bestelländerungen und Stornierungen ermöglichen

**Ali · Formulare und Projektleitung**
- [ ] P1 Bestelldaten von Vanessa empfangen
- [ ] P1 Rechnungsnummer vergeben
- [ ] P1 Rechnungspositionen berechnen
- [ ] P1 Steuern je Position berechnen
- [ ] P1 Rechnungs-PDF erzeugen
- [ ] P1 Teilrechnungen erstellen
- [ ] P1 Zahlungsstatus verwalten
- [ ] P2 Rechnungsnachdruck ermöglichen

**Abstimmung im Team:** Vanessa verknüpft die Bestellnummer mit Florians Warenbewegung und Alis Rechnung. Ali klärt mit Jens, wie die bestehende Kasse den Zahlungsstatus übergibt.

**Gemeinsames Ergebnis:** Tisch 4 wird vollständig abgerechnet. Die Teilbeträge 29,70 € und 22,50 € ergeben 52,20 €. Nach beiden Zahlungen bleibt kein Restbetrag offen.

---

## Phase 04 · 18.–22.01.2027 · Erweiterte Geschäftsprozesse

Wir bearbeiten Firmenfeiern, Catering und überfällige Rechnungen. Parallel sichern wir Inventur, Teillieferungen und Bestandswarnungen ab.

**Florian · Einkauf und Lager**
- [ ] P1 Inventur entwickeln
- [ ] P1 Inventurdifferenzen anzeigen
- [ ] P1 Teillieferungen verarbeiten
- [ ] P1 Bestandswarnungen vervollständigen
- [ ] P1 Warenbewertung und Wareneinsatz berechnen
- [ ] P3 Verderb und Ausschuss verwalten
- [ ] P3 Lieferantenreklamationen bearbeiten

**Vanessa · Service und Bestellung**
- [ ] P1 Firmenkundenbestellungen integrieren
- [ ] P1 Catering-Aufträge ermöglichen
- [ ] P1 Veranstaltungen und Feiern ermöglichen
- [ ] P1 Kundenbezug an Ali übergeben
- [ ] P1 Verkaufsstatistiken vorbereiten
- [ ] P2 Bestellhistorie entwickeln
- [ ] P3 Komfortfunktionen für den Service ergänzen

**Ali · Formulare und Projektleitung**
- [ ] P1 Firmenkundenrechnung entwickeln
- [ ] P1 Offene Posten verwalten
- [ ] P1 Zahlungsziele und Fälligkeiten berechnen
- [ ] P1 Zahlungseingänge verarbeiten
- [ ] P1 Zahlungserinnerung als PDF entwickeln
- [ ] P1 Mahnung als PDF entwickeln
- [ ] P1 Mahnfristen und Gebühren konfigurierbar machen
- [ ] P2 Teilzahlungen verarbeiten
- [ ] P2 Rechnungskorrekturen ermöglichen

**Abstimmung im Team:** Vanessa liefert die bestätigte Leistung und Firmen-ID. Ali prüft vor jedem Schreiben den Restbetrag, die Fälligkeit und die bisherige Mahnstufe.

**Gemeinsames Ergebnis:** Die Kanzlei Meier erhält eine Rechnung mit 14 Tagen Zahlungsziel. Bleibt die Zahlung aus, folgen Erinnerung und nach der vereinbarten Frist Mahnung als PDF. Eine vollständige Zahlung stoppt den Ablauf.

---

## Phase 05 · 25.–29.01.2027 · Cockpit und Gesamtintegration

Jens kann Umsatz, Wareneinsatz und Nachfrage nach Gerichten direkt im System nachvollziehen.

**Florian · Einkauf und Lager**
- [ ] P1 Wareneinsatz bereitstellen
- [ ] P1 Materialkosten je Gericht liefern
- [ ] P2 Lagerkennzahlen bereitstellen
- [ ] P3 Einkaufsstatistiken entwickeln

**Vanessa · Service und Bestellung**
- [ ] P1 Cockpit-Oberfläche entwickeln
- [ ] P1 Meistverkaufte Gerichte anzeigen
- [ ] P1 Wenig verkaufte Gerichte anzeigen
- [ ] P1 Gemeinsame Starttransaktion fertigstellen
- [ ] P2 Benutzerfreundlichkeit verbessern
- [ ] P3 Mobile Darstellung ermöglichen

**Ali · Formulare und Projektleitung**
- [ ] P1 Tagesumsatz berechnen
- [ ] P1 Wochenumsatz berechnen
- [ ] P1 Monatsumsatz berechnen
- [ ] P1 Wareneinsatzquote mit Florian berechnen
- [ ] P2 Offene Forderungen bereitstellen
- [ ] P1 Gesamten Geschäftsprozess koordinieren
- [ ] P1 Vollständigkeit der Kundenanforderungen prüfen

**Abstimmung im Team:** Florian liefert Kosten, Vanessa die verkauften Mengen und Ali die Umsätze. Alle verwenden dieselben Zeiträume und prüfen die Zahlen anhand der Belege.

**Gemeinsames Ergebnis:** Alle sechs Schritte laufen zusammen. Jens bestellt Lachs nach, erfasst Tisch 4, prüft Küche und Bestand, rechnet ab, bearbeitet die Kanzlei und öffnet das Cockpit.

---

## Phase 06 · 01.–05.02.2027 · Tests und Qualitätssicherung

Wir bereiten die Abnahme vor. Jeder prüft einen fremden Bereich und kann den Ablauf der beiden anderen erklären.

**Florian · Einkauf und Lager**
- [ ] P1 Vanessas Entwicklung testen
- [ ] P1 Bestellprozesse prüfen
- [ ] P1 Küchenprozesse prüfen
- [ ] P1 Servicefehler dokumentieren
- [ ] P1 Eigene Fehler beheben
- [ ] P1 Technische Dokumentation abschließen

**Vanessa · Service und Bestellung**
- [ ] P1 Alis Entwicklung testen
- [ ] P1 Rechnungen prüfen
- [ ] P1 Mahnwesen prüfen
- [ ] P1 Formulare kontrollieren
- [ ] P1 Eigene Fehler beheben
- [ ] P1 Bedienungsdokumentation abschließen

**Ali · Formulare und Projektleitung**
- [ ] P1 Florians Entwicklung testen
- [ ] P1 Einkauf prüfen
- [ ] P1 Lagerbestände prüfen
- [ ] P1 Warenbewegungen prüfen
- [ ] P1 Eigene Fehler beheben
- [ ] P1 Test- und Projektdokumentation abschließen

**Abstimmung im Team:** Pro Test halten wir Entwickler, Prüfer, Testdatum, Sollwert, Istwert und Beleg fest. Der Entwickler behebt den Fehler. Der ursprüngliche Prüfer wiederholt den Test.

**Gemeinsames Ergebnis:** Alle kritischen Fehler sind behoben und nachgetestet. Die Testnachweise liegen vor. Jeder kann die fremden Bereiche erklären. Zwei vollständige Generalproben gelingen ohne Eingriff im Hintergrund.

---

## Phase 07 · 08.–12.02.2027 · Kundenabnahme und Projektabschluss

Jens bedient das System selbst. Das Team beobachtet, beantwortet Fragen und dokumentiert seine Entscheidungen.

**Florian · Einkauf und Lager**
- [ ] P1 Lagerbestand vorbereiten
- [ ] P1 Lieferantendaten prüfen
- [ ] P1 Testmaterialien bereitstellen
- [ ] P1 Einkaufsprozess erklären
- [ ] P1 Technische Übergabe durchführen

**Vanessa · Service und Bestellung**
- [ ] P1 Benutzerzugang prüfen
- [ ] P1 Oberfläche prüfen
- [ ] P1 Restaurantablauf vorbereiten
- [ ] P1 Serviceprozess erklären
- [ ] P1 Bedienung an Jens übergeben

**Ali · Formulare und Projektleitung**
- [ ] P1 Abnahme koordinieren
- [ ] P1 Rechnungsdaten prüfen
- [ ] P1 Mahnfälle vorbereiten
- [ ] P1 Abrechnung erklären
- [ ] P1 Projektabschluss dokumentieren

**Abstimmung im Team:** Vor dem Termin prüfen wir den Testbestand und den Kundenzugang. Vorbereitete Fälle mit unterschiedlichen Fälligkeiten erklären wir Jens vorab.

**Gemeinsames Ergebnis:** Jens bewertet alle sechs Schritte. Wir halten die tatsächliche Abnahmeentscheidung, Feedback, offene Punkte, Restaufwand und gegebenenfalls Termine für Nachtests fest.

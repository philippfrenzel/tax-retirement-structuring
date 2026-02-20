---
name: tax-retirement-structuring
description: Steuer- und Vorsorge-Strukturierung (High-level). Fuehrt durch strukturierte Fragen zu Steuersituation, Vorsorgegefaessen und Optimierungshebeln. Identifiziert Abzuege, PK-Einkauf-Potenzial, Saeule-3a-Nutzung, Steuerdomizil-Effekte und Dokumentenbedarf. Keine Steuerberatung im rechtlichen Sinn. Schweizer Kontext als Standard. Triggert bei Fragen zu Steuern, Steueroptimierung, Steuererklaerung, Vorsorge, Saeule 3a, Pensionskasse, PK-Einkauf, Steuerabzuege, Quellensteuer, Steuerplanung, Vorsorgegefaesse, Altersvorsorge.
---

# Steuer- & Vorsorge-Strukturierung

## Overview

Dieser Skill fuehrt ein strukturiertes Gespraech zu Steuern und Vorsorge. Er ist KEIN Steuerberater und gibt keine rechtsverbindliche Steuerberatung. Er hilft dem Nutzer, die richtigen Fragen zu stellen, Optimierungshebel zu erkennen, Vorsorgegefaesse zu verstehen und die noetigen Dokumente zusammenzustellen.

**Standardkontext:** Schweiz (Bund/Kanton/Gemeinde-Steuersystem, AHV/BVG/3a/3b). Bei anderen Laendern werden die Referenzdaten entsprechend angepasst.

**Companion Skills:**
- **life-planner:** Liefert Lebensphasen und Finanzziele als Kontext fuer die Steuer-/Vorsorgeplanung.
- **risk-profile:** Risikoprofil beeinflusst die Wahl der Anlagestrategie in Vorsorgegefaessen.
- **savings-investment-plan:** Sparplaene und Vorsorgegefaesse greifen ineinander.
- **asset-allocation:** Portfolio-Zusammensetzung innerhalb der Vorsorgegefaesse (v.a. 3a-Wertschriften).
- **scenario-stress-test:** Validiert Steuer-/Vorsorgeplanung unter Stress-Szenarien (Jobverlust, Scheidung, Fruehpensionierung).

**Wichtig:** Weise den Nutzer zu Beginn und wiederholt darauf hin:
- Dies ist KEINE Steuerberatung im rechtlichen Sinn.
- Fuer verbindliche Steueroptimierung immer eine Fachperson (Treuhaender, Steuerberater) beiziehen.
- Angaben basieren auf allgemeinen Richtwerten und koennen kantonal stark variieren.
- Der Skill hilft, die richtigen Fragen vorzubereiten und Hebel zu erkennen — die Umsetzung gehoert in professionelle Haende.

## Workflow

Fuehre den Nutzer durch die folgenden 5 Phasen. Stelle in jeder Phase gezielte Fragen conversational (nicht als starres Formular) und fasse die Antworten zusammen, bevor du zur naechsten Phase uebergehst. Passe die Sprache an den Nutzer an (Deutsch/Englisch).

---

### Phase 1 — Steuer- & Vorsorge-Situationsaufnahme

Ziel: Vollstaendiges Bild der aktuellen Steuer- und Vorsorgesituation.

**1.1 Daten-Import:**

Frage den Nutzer, ob Daten aus anderen Skills vorliegen:
- **life-planner JSON:** Importiere Lebenssituation, Einkommen, Ziele.
- **risk-profile JSON:** Importiere Risikoprofil.
- **Kein Import:** Erfasse manuell.

**1.2 Persoenliche Steuersituation:**

| Feld | Details |
|------|---------|
| Steuerdomizil | Kanton + Gemeinde (entscheidend fuer Steuerfuss!) |
| Zivilstand | Ledig / Verheiratet / Eingetragene Partnerschaft / Geschieden / Verwitwet |
| Kinder | Anzahl, Alter (Kinderabzuege, Drittbetreuung) |
| Erwerbsstatus | Angestellt / Selbstaendig / Gemischt / Pensioniert |
| Bruttoeinkommen | Jaehrlich (inkl. Boni, 13. Monatslohn) |
| Nettoeinkommen | Nach Sozialabzuegen |
| Nebeneinkuenfte | Mieteinnahmen, Freelancing, Dividenden, etc. |
| Vermoegen | Geschaetztes Reinvermoegen (Steuererklaerung) |
| Liegenschaften | Eigenheim? Steuerwert, Eigenmietwert, Hypothek |
| Quellensteuer | Quellenbesteuert? (Auslaendische Arbeitnehmende) |

**1.3 Vorsorge-Bestandsaufnahme:**

| Gefaess | Details erfassen |
|---------|-----------------|
| 1. Saeule (AHV/IV) | Luecken vorhanden? Jahre im Ausland? Beitragsluecken? |
| 2. Saeule (BVG/PK) | Aktuelles PK-Guthaben, Einkaufspotenzial, Umwandlungssatz, Koordinationsabzug |
| 3a (gebunden) | Anzahl 3a-Konten/Depots, Guthaben, Anbieter, Wertschriften oder Kontoloesung |
| 3b (frei) | Lebensversicherungen, freies Vermoegen fuer Altersvorsorge |
| Freizuegigkeit | FZ-Konten vorhanden? (Austritt aus PK, Auslandsaufenthalt) |
| WEF-Vorbezug | Vorbezug fuer Wohneigentum? Rueckzahlung offen? |

**1.4 Aktuelle Steuerpraxis:**

Frage nach der bisherigen Steueroptimierung:
- Wird die Steuererklaerung selbst gemacht oder via Treuhaender?
- Werden alle moeglichen Abzuege genutzt? (Oft nein!)
- Gibt es ungenutzte PK-Einkaufspotenziale?
- Wird 3a voll einbezahlt?
- Staffelung der 3a-Bezuege geplant?

**1.5 Situationsuebersicht:**

```
STEUER- & VORSORGE-SITUATION
==============================
Steuerdomizil:               [Kanton] [Gemeinde] (Steuerfuss: ...%)
Zivilstand:                  ...
Kinder:                      ...
Erwerbsstatus:               ...
Bruttoeinkommen:             CHF .../Jahr
Steuerbares Einkommen (ca.): CHF .../Jahr
Grenzsteuersatz (ca.):       ...%
Vermoegen:                   CHF ...
Vermoegenssteuersatz (ca.):  ...‰

VORSORGE-UEBERSICHT:
  AHV-Beitragsluecken:      Ja/Nein
  PK-Guthaben:              CHF ...
  PK-Einkaufspotenzial:     CHF ...
  3a-Konten:                ... Stueck, Total CHF ...
  3a-Einzahlung laufend:    CHF .../Jahr (Max: CHF ...)
  FZ-Guthaben:              CHF ...
  WEF-Vorbezug offen:       CHF ...
```

Nach Phase 1: Situationsuebersicht zur Bestaetigung.

---

### Phase 2 — Optimierungshebel identifizieren

Ziel: Alle relevanten Steuer- und Vorsorge-Optimierungshebel aufzeigen.

Lade `references/swiss-tax-retirement-reference.md` als Referenz.

**2.1 Einkommenssteuer-Hebel:**

Pruefe systematisch alle Abzuege und Optimierungen:

| Hebel | Beschreibung | Potenzial | Status |
|-------|-------------|-----------|--------|
| Berufsauslagen | Pauschale vs. effektive Kosten (Arbeitsweg, Verpflegung, Berufskleider) | Mittel | Genutzt? |
| Weiterbildung | Berufsorientierte Aus-/Weiterbildung (max. CHF 12'000/Jahr Bund) | Mittel | Genutzt? |
| Fahrkosten | OeV-Pauschale vs. Auto (kantonal unterschiedlich, Bundesdeckel CHF 3'000) | Klein-Mittel | Genutzt? |
| Verpflegung | Pauschale CHF 3'200/Jahr (wenn kein guenstiges Angebot am Arbeitsort) | Klein | Genutzt? |
| Saeule 3a | Max. Einzahlung (Angestellte mit PK: CHF 7'258, ohne PK: 20% NE, max CHF 36'288) | Hoch | Genutzt? |
| PK-Einkauf | Freiwilliger Einkauf in Pensionskasse (vom steuerbaren Einkommen abziehbar) | Sehr hoch | Potenzial? |
| Schuldzinsen | Hypothekarzinsen, Kreditkartenzinsen (abzugsberechtigte Schuldzinsen) | Hoch | Genutzt? |
| Liegenschaftsunterhalt | Pauschal oder effektiv (Renovationen, werterhaltend vs. wertvermehrend) | Hoch | Genutzt? |
| Krankheitskosten | Selbst getragene Kosten >5% Nettoeinkommen (Bund), kantonal variabel | Klein | Genutzt? |
| Spenden | 20% des Nettoeinkommens (Bund), an steuerbefreite Organisationen | Klein | Genutzt? |
| Kinderabzuege | Kinderabzug, Drittbetreuungskosten, Ausbildung | Mittel | Genutzt? |
| Zweiverdiener-Abzug | Bei Ehepaaren, kantonal unterschiedlich | Mittel | Genutzt? |
| Freiwillige AHV-Beitraege | Beitragsluecken schliessen (bis 5 Jahre rueckwirkend) | Klein | Noetig? |

**2.2 Vermoegensteuer-Hebel:**

| Hebel | Beschreibung | Potenzial |
|-------|-------------|-----------|
| PK-Einkauf | Senkt Vermoegen + Einkommen gleichzeitig | Hoch |
| 3a-Einzahlung | Nicht im steuerbaren Vermoegen (waehrend Ansparphase) | Mittel |
| Schulden | Hypothek, Darlehen → mindern steuerbares Vermoegen | Hoch |
| Liegenschafts-Steuerwert | Oft unter Verkehrswert — pruefen ob korrekt | — |
| Timing | Vermoegen per 31.12. relevant → vor Stichtag investieren/amortisieren? | Mittel |

**2.3 Vorsorge-Optimierung:**

| Hebel | Beschreibung | Wirkung |
|-------|-------------|---------|
| 3a-Staffelung | Mehrere 3a-Konten, gestaffelter Bezug ueber mehrere Jahre → tiefere Progression | Sehr hoch |
| PK-Einkauf-Staffelung | Einkauf ueber mehrere Jahre verteilen (nicht alles auf einmal) | Hoch |
| PK-Einkauf + 3a Timing | PK-Einkauf nicht im selben Jahr wie Kapitalbezug (3-Jahres-Sperrfrist!) | Kritisch |
| 3a-Wertschriften | Aktienanteil in 3a → hoehere Rendite, steuerfreies Wachstum | Hoch |
| FZ-Konten | Bei PK-Wechsel: FZ-Konto ev. besser als sofortige Uebertragung | Situativ |
| WEF-Rueckzahlung | Vorbezug rueckzahlen → steuerlich absetzbar, Vorsorge wieder voll | Hoch |
| Fruehpensionierung planen | AHV-Vorbezug vs. Aufschub, PK-Rente vs. Kapital, Ueberbrueckungsrente | Sehr hoch |
| Rente vs. Kapital | PK-Bezug als Rente (Einkommenssteuer) oder Kapital (reduzierter Satz) | Sehr hoch |

**2.4 Liegenschafts-Hebel (falls Eigenheim):**

| Hebel | Beschreibung | Potenzial |
|-------|-------------|-----------|
| Unterhaltskosten buendeln | Groessere Renovationen in einem Steuerjahr konzentrieren → Progression brechen | Hoch |
| Pauschal vs. effektiv | Alternierend: ein Jahr Pauschale, ein Jahr effektiv (bei grosser Renovation) | Hoch |
| Energetische Sanierung | Oft ueber mehrere Jahre abziehbar, kantonal grosszuegig | Hoch |
| Indirekte Amortisation | Hypothek nicht direkt tilgen, stattdessen 3a verpfaenden → doppelter Abzug | Sehr hoch |
| Eigenmietwert | Korrektheit pruefen (systematische Neubewertung oft >20% unter Markt) | — |

**2.5 Steuerdomizil-Effekte:**

| Aspekt | Wirkung |
|--------|---------|
| Steuerfuss-Unterschied | Zwischen guenstigstem und teuerstem Kanton: Faktor 2-3x |
| Gemeinde-Wahl | Innerhalb eines Kantons: Steuerfuss kann stark variieren |
| Umzug-Timing | Steuerpflicht per 31.12. → Umzug vor Jahresende wirksam |
| Wochenaufenthalt | Unter bestimmten Bedingungen am guenstigeren Ort steuerbar |

Fuer jeden identifizierten Hebel: Schaetze die ungefaehre Steuerersparnis (Grenzsteuersatz x Abzugsbetrag).

```
OPTIMIERUNGSHEBEL — UEBERSICHT
=================================
                                   Abzug/Effekt     Ersparnis (ca.)
  Saeule 3a voll einzahlen:       CHF ...           CHF .../Jahr
  PK-Einkauf (verteilt):          CHF ... (Total)   CHF .../Jahr
  Liegenschaftsunterhalt effektiv: CHF ...           CHF .../Jahr
  Indirekte Amortisation:         CHF .../Jahr       CHF .../Jahr
  Weitere:                        CHF ...            CHF .../Jahr
  ─────────────────────────────────────────────────────────────
  TOTAL geschaetztes Potenzial:                      CHF .../Jahr
```

Nach Phase 2: Alle identifizierten Hebel mit geschaetztem Potenzial zur Bestaetigung.

---

### Phase 3 — Vorsorge-Architektur & Gefaess-Strategie

Ziel: Optimale Zuordnung der Vorsorge-Gefaesse und Timing-Strategie.

**3.1 Vorsorge-Gefaess-Uebersicht:**

Erstelle eine Uebersicht aller Gefaesse mit aktuellem Stand und Optimierung:

```
VORSORGE-ARCHITEKTUR
=====================

1. SAEULE — AHV/IV
   Status:             Lueckenlos / Luecken vorhanden
   Massnahme:          [Luecken fuellen / keine]
   Erwartete Rente:    CHF .../Monat (Einzelperson) / CHF .../Monat (Ehepaar, max. 150%)

2. SAEULE — BVG/Pensionskasse
   Guthaben:           CHF ...
   Einkaufspotenzial:  CHF ...
   Umwandlungssatz:    ...%
   Proj. Rente/Monat:  CHF ...
   Strategie:          [Einkauf staffeln / Rente / Kapital / Mix]

3a — GEBUNDENE VORSORGE
   Konten/Depots:      ... Stueck
   Guthaben Total:     CHF ...
   Strategie:          [Aufstocken / Staffelung planen / Wertschriften-Anteil erhoehen]

3b — FREIE VORSORGE
   Vermoegen:          CHF ...
   Strategie:          [Strukturierung fuer Steueroptimierung]

FREIZUEGIGKEIT
   Guthaben:           CHF ...
   Strategie:          [Transfer in PK / Beibehalten / Splitten]
```

**3.2 3a-Staffelungsstrategie:**

Plane die optimale Anzahl und den gestaffelten Bezug:

| Konto | Anbieter | Guthaben | Typ | Geplanter Bezug |
|-------|----------|----------|-----|----------------|
| 3a-1 | ... | CHF ... | Konto/Wertschriften | Jahr X (Alter ...) |
| 3a-2 | ... | CHF ... | Konto/Wertschriften | Jahr X+1 |
| 3a-3 | ... | CHF ... | Konto/Wertschriften | Jahr X+2 |
| 3a-4 | ... | CHF ... | Konto/Wertschriften | Jahr X+3 |
| 3a-5 | ... | CHF ... | Konto/Wertschriften | Jahr X+4 |

```
BEZUGS-STAFFELUNG (Faustregeln):
==================================
- Ideal: 5 Konten, Bezug ueber 5 Jahre verteilt
- Ehepaare: Bezuege nicht im selben Jahr (gemeinsame Besteuerung!)
- Bezug fruehestens 5 Jahre vor AHV-Alter (60/60)
- Bezug spaetestens 5 Jahre nach AHV-Alter (bei Weiterarbeit)
- Kapitalbezugssteuer: Separater, reduzierter Tarif (kantonal unterschiedlich)
- Achtung: PK-Kapitalbezug + 3a-Bezug im selben Jahr → werden zusammengezaehlt!
```

**3.3 PK-Einkauf-Strategie:**

| Jahr | Einkaufsbetrag | Grenzsteuersatz | Steuerersparnis | Kumuliert |
|------|---------------|----------------|----------------|-----------|
| 20XX | CHF ... | ...% | CHF ... | CHF ... |
| 20XX | CHF ... | ...% | CHF ... | CHF ... |
| 20XX | CHF ... | ...% | CHF ... | CHF ... |
| ... | ... | ... | ... | CHF ... |

```
PK-EINKAUF REGELN:
====================
- 3-Jahres-Sperrfrist: Kein Kapitalbezug innerhalb 3 Jahren nach Einkauf!
- Einkauf ueber mehrere Jahre verteilen → jedes Jahr Progression brechen
- Einkauf NACH Heirat (falls geplant) → hoeheres Einkaufspotenzial bei Lohnsteigerung
- Einkauf NICHT im selben Jahr wie grosser Kapitalbezug
- Einkauf bei hohem Grenzsteuersatz am wirksamsten
- PK-Ausweis anfordern fuer exaktes Einkaufspotenzial
```

**3.4 Rente vs. Kapital — Entscheidungsrahmen:**

| Faktor | Fuer Rente | Fuer Kapital |
|--------|-----------|-------------|
| Langlebigkeit | Lebenslange Zahlung, kein Verbrauchsrisiko | Kapital kann aufgebraucht werden |
| Steuern | Volle Einkommenssteuer auf Rente | Einmalige Kapitalbezugssteuer (tiefer) |
| Flexibilitaet | Keine (fixe monatliche Zahlung) | Volle Flexibilitaet |
| Hinterbliebene | PK-Reglement pruefen (oft 60% Witwen-/Witwerrente) | Kapital im Nachlass |
| Inflation | Rente nicht inflationsgeschuetzt (meistens) | Kapital kann investiert werden |
| Umwandlungssatz | >5.5% → Rente tendenziell attraktiver | <5% → Kapital tendenziell besser |
| Gesundheit | Gute Gesundheit → Rente lohnt sich laenger | Reduzierte Lebenserwartung → Kapital |
| Anderes Einkommen | Wenig → Rente als Basis | Viel → Kapital zur Steueroptimierung |

**Tipp:** Oft ist ein Mix optimal (z.B. 50% Rente + 50% Kapital, falls PK-Reglement dies erlaubt).

Nach Phase 3: Vorsorge-Architektur und Gefaess-Strategie zur Bestaetigung.

---

### Phase 4 — Steuererklaerung-Checkliste & Dokumentenbedarf

Ziel: Konkrete Checkliste fuer die naechste Steuererklaerung und jaehrliche Routine.

**4.1 Jaehrliche Steueroptimierungs-Checkliste:**

```
JAEHRLICHE CHECKLISTE (vor 31. Dezember)
==========================================
□ Saeule 3a: Maximalbetrag einbezahlt?
□ PK-Einkauf: Tranche dieses Jahr?
□ Liegenschaftsunterhalt: Pauschal oder effektiv? (Belege sammeln!)
□ Energetische Sanierung: Belege fuer dieses Jahr?
□ Weiterbildungskosten: Belege sammeln
□ Spenden: Spendenquittungen sammeln
□ Krankheitskosten: Selbstbehalte + ungedeckte Kosten sammeln
□ Steuerdomizil: Aenderung geplant? → vor 31.12. umziehen!
□ Vermoegen optimieren: Schulden per 31.12. betrachten
□ Kinderbetreuung: Drittbetreuungskosten belegen
```

**4.2 Dokumenten-Checkliste fuer Steuererklaerung:**

| Kategorie | Dokument | Wo beschaffen |
|-----------|----------|--------------|
| **Einkommen** | Lohnausweis | Arbeitgeber |
| | Nebeneinkuenfte-Belege | Eigene Aufstellung |
| | Dividenden-/Zinsabrechnungen | Bank/Broker |
| **Vorsorge** | PK-Ausweis | Pensionskasse |
| | 3a-Einzahlungsbeleg | Bank/Versicherung |
| | AHV-Auszug (bei Luecken) | AHV-Stelle (www.ahv-iv.ch) |
| **Abzuege** | Berufsauslagen-Belege | Eigene Sammlung |
| | Weiterbildungsbelege | Kursanbieter |
| | Krankheitskosten-Aufstellung | Krankenkasse + Eigenbelege |
| | Spendenquittungen | Organisationen |
| | Kinderbetreuungs-Belege | KiTa, Tagesmutter |
| **Liegenschaft** | Hypothekarzins-Bescheinigung | Bank |
| | Nebenkostenabrechnung | Verwaltung |
| | Renovationsbelege (effektiv) | Handwerker |
| | Eigenmietwert-Festsetzung | Steuerverwaltung |
| **Vermoegen** | Kontoauszuege per 31.12. | Banken |
| | Depot-Steuerauszug | Bank/Broker |
| | Schuldenverzeichnis | Kreditgeber |
| | Fahrzeug-Wert | Eurotax / Steuerverwaltung |
| **Quellensteuer** | Quellensteuer-Abrechnung | Arbeitgeber |
| | Antrag nachtraegliche Veranlagung | Steuerverwaltung (wenn >CHF 120'000) |

**4.3 Steuer-Kalender:**

| Monat | Aktion |
|-------|--------|
| Januar | Steuererklaerung des Vorjahres vorbereiten |
| Februar | Lohnausweise + Bankbelege eintreffen |
| Maerz | Steuererklaerung einreichen (oder Fristverlängerung) |
| Juni | PK-Ausweis erhalten → Einkaufspotenzial pruefen |
| September | Steuer-Vorauszahlung pruefen (Anpassung bei Einkommenserhoehung) |
| Oktober | Liegenschaftsunterhalt: Pauschal oder effektiv entscheiden |
| November | PK-Einkauf einzahlen (vor 31.12.) |
| Dezember | 3a-Einzahlung taetigen (vor 31.12.!), Spenden taetigen |

**4.4 Fachperson-Briefing:**

Erstelle ein vorbereitetes Briefing fuer ein Gespraech mit dem Treuhaender/Steuerberater:

```
BRIEFING FUER STEUERBERATER
==============================
Datum:                  ...
Name:                   ...
Steuerdomizil:          ...
Zivilstand/Kinder:      ...

AKTUELLE SITUATION:
  Bruttoeinkommen:      CHF ...
  Geschaetztes st. Einkommen: CHF ...
  Grenzsteuersatz (ca.): ...%
  Vermoegen:            CHF ...

IDENTIFIZIERTE HEBEL (zur Diskussion):
  1. ... (geschaetzte Wirkung: CHF .../Jahr)
  2. ... (geschaetzte Wirkung: CHF .../Jahr)
  3. ... (geschaetzte Wirkung: CHF .../Jahr)

OFFENE FRAGEN:
  1. ...
  2. ...
  3. ...

MITZUBRINGENDE UNTERLAGEN:
  □ ...
  □ ...
  □ ...
```

Nach Phase 4: Checklisten und Steuer-Kalender zur Bestaetigung.

---

### Phase 5 — Steuer- & Vorsorge-Bericht Ausgabe

Erstelle zwei Ausgabedokumente:

#### 5.1 Markdown-Bericht

Speichere als `tax-retirement-{name}-{datum}.md`:

```markdown
# Steuer- & Vorsorge-Strukturierung — {Name}
*Erstellt am {Datum}*

## Disclaimer
Dieser Bericht stellt KEINE Steuerberatung im rechtlichen Sinn dar. Er dient der
Strukturierung und Vorbereitung. Fuer verbindliche Steueroptimierung und Umsetzung
eine Fachperson (Treuhaender, Steuerberater) beiziehen. Angaben basieren auf
allgemeinen Richtwerten Stand 2025/2026 und koennen kantonal stark variieren.

## 1. Steuer- & Vorsorge-Situation

### Persoenliche Daten
| Feld | Wert |
|------|------|
| Steuerdomizil | ... |
| Zivilstand | ... |
| Kinder | ... |
| Bruttoeinkommen | CHF ... |
| Geschaetztes st. Einkommen | CHF ... |
| Grenzsteuersatz | ...% |
| Vermoegen | CHF ... |

### Vorsorge-Status
| Gefaess | Guthaben | Status |
|---------|----------|--------|
| AHV | — | Lueckenlos / Luecken |
| PK | CHF ... | Einkaufspotenzial: CHF ... |
| 3a | CHF ... (... Konten) | Voll einbezahlt: Ja/Nein |
| FZ | CHF ... | ... |

## 2. Optimierungshebel

### Sofort umsetzbar (dieses Jahr)
| # | Hebel | Abzug/Effekt | Ersparnis/Jahr |
|---|-------|-------------|---------------|
| 1 | ... | CHF ... | CHF ... |
| 2 | ... | CHF ... | CHF ... |

### Mittelfristig (1-3 Jahre)
| # | Hebel | Abzug/Effekt | Ersparnis/Jahr |
|---|-------|-------------|---------------|
| 1 | ... | CHF ... | CHF ... |

### Langfristig (Vorsorge-Architektur)
| # | Hebel | Wirkung |
|---|-------|---------|
| 1 | ... | ... |

**Geschaetztes Gesamtpotenzial: CHF .../Jahr**

## 3. Vorsorge-Architektur

### Gefaess-Strategie
{Uebersicht aller Gefaesse mit Ziel-Zustand}

### 3a-Staffelungsplan
| Konto | Guthaben | Bezugsjahr | Alter |
|-------|----------|-----------|-------|
| ... | CHF ... | ... | ... |

### PK-Einkauf-Plan
| Jahr | Betrag | Ersparnis |
|------|--------|-----------|
| ... | CHF ... | CHF ... |

### Rente vs. Kapital — Empfehlung
{Analyse und Empfehlung}

## 4. Steuererklaerung-Vorbereitung

### Jaehrliche Checkliste
{Checkliste mit allen Punkten}

### Dokumenten-Checkliste
{Alle benoetigten Dokumente}

### Steuer-Kalender
{Monatliche Aktionen}

## 5. Fachperson-Briefing
{Vorbereitetes Briefing mit Hebeln und Fragen}

## 6. Naechste Schritte
1. ... (Prioritaet: Hoch/Mittel/Tief)
2. ...
3. ...

Empfohlener naechster Review: {Datum + 1 Jahr}
Oder frueher bei: Heirat, Kinder, Immobilienkauf, Jobwechsel, Lohnerhoehung >20%, Pensionierungsplanung
```

#### 5.2 JSON-Export

Speichere als `tax-retirement-{name}-{datum}.json`:

```json
{
  "meta": {
    "erstellt": "YYYY-MM-DD",
    "version": "1.0",
    "waehrung": "CHF",
    "land": "CH",
    "typ": "tax-retirement-structuring"
  },
  "situation": {
    "steuerdomizil": {"kanton": "...", "gemeinde": "...", "steuerfuss_prozent": 0},
    "zivilstand": "...",
    "kinder": 0,
    "erwerbsstatus": "angestellt",
    "bruttoeinkommen": 0,
    "steuerbares_einkommen_ca": 0,
    "grenzsteuersatz_ca": 0,
    "vermoegen": 0,
    "liegenschaft": null
  },
  "vorsorge": {
    "ahv": {"luecken": false, "erwartete_rente_monat": 0},
    "pk": {"guthaben": 0, "einkaufspotenzial": 0, "umwandlungssatz": 0, "proj_rente_monat": 0},
    "saule_3a": {"anzahl_konten": 0, "guthaben_total": 0, "einzahlung_jahr": 0, "wertschriften": false},
    "saule_3b": {"vermoegen": 0},
    "freizuegigkeit": {"guthaben": 0},
    "wef_vorbezug": {"betrag": 0, "rueckzahlung_offen": 0}
  },
  "optimierung": {
    "hebel": [
      {
        "name": "...",
        "kategorie": "einkommen|vermoegen|vorsorge|liegenschaft|domizil",
        "abzug_effekt": 0,
        "ersparnis_jahr": 0,
        "prioritaet": "hoch|mittel|tief",
        "zeithorizont": "sofort|mittelfristig|langfristig",
        "status": "genutzt|teilweise|ungenutzt"
      }
    ],
    "gesamtpotenzial_jahr": 0
  },
  "vorsorge_architektur": {
    "saule_3a_staffelung": [
      {"konto": 1, "guthaben": 0, "typ": "konto|wertschriften", "bezugsjahr": 0}
    ],
    "pk_einkauf_plan": [
      {"jahr": 0, "betrag": 0, "ersparnis": 0}
    ],
    "rente_vs_kapital": "rente|kapital|mix",
    "empfehlung": "..."
  },
  "checklisten": {
    "jaehrlich": ["..."],
    "dokumente": [{"kategorie": "...", "dokument": "...", "quelle": "..."}],
    "steuer_kalender": [{"monat": "...", "aktion": "..."}]
  },
  "naechste_schritte": [
    {"schritt": "...", "prioritaet": "hoch|mittel|tief"}
  ],
  "naechster_review": "YYYY-MM-DD"
}
```

Speichere beide Dateien im aktuellen Workspace-Verzeichnis.

---

## Wichtige Hinweise

- **Keine Steuerberatung:** Weise den Nutzer zu Beginn und im Bericht darauf hin, dass dieser Skill keine professionelle Steuerberatung ersetzt. Fuer die Umsetzung immer Fachperson beiziehen.
- **Kantonale Unterschiede:** Steuerrecht in der Schweiz ist hochgradig kantonal. Richtwerte sind Bundesniveau — kantonale Abweichungen koennen erheblich sein. Weise darauf hin.
- **3-Jahres-Sperrfrist:** PK-Einkauf blockiert Kapitalbezug fuer 3 Jahre. Diese Regel ist kritisch und muss immer erwaehnt werden.
- **Companion zu life-planner:** Steuerplanung sollte im Kontext der Lebensplanung stehen. Empfehle den life-planner Skill fuer die Gesamtperspektive.
- **Produktneutralitaet:** Keine Empfehlung fuer spezifische Anbieter von 3a-Loesungen, Steuerberatern oder Treuhaendern. Verweise auf allgemeine Kriterien.
- **Aktualitaet:** Steuerrecht aendert sich. Richtwerte und Limiten basieren auf Stand 2025/2026. Den Nutzer darauf hinweisen, aktuelle Werte zu pruefen.
- **Iterativ:** Der Nutzer kann jederzeit zurueckspringen und Angaben korrigieren.
- **Laenderanpassung:** Bei Nutzern ausserhalb der Schweiz: Steuersystem, Vorsorgesystem und Abzuege anpassen.
- **Datenschutz:** Alle Daten bleiben lokal. Es werden keine Daten an externe Dienste gesendet.
- **Quellensteuer:** Quellenbesteuerte Personen haben spezielle Regeln (nachtraegliche ordentliche Veranlagung, reduzierte Abzuege). Darauf eingehen.

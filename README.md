# Netto-Vergleich 2026 (Internationaler Steuer-, Versicherungs- & Kaufkraftrechner)

Eigenständige, offline-fähige HTML-Anwendung ([index.html](./index.html)) zum fairen Äpfel-mit-Äpfeln-Vergleich von Steuern, Sozialabgaben, Versicherungen, Lebenshaltungskosten und Kapitalerträgen für Festangestellte (Steuerjahr **2026**) über 7 internationale Standorte:

- 🇩🇪 **München** (Deutschland / Bayern – `EUR`)
- 🇨🇭 **Zürich** (Schweiz / Kanton & Stadt Zürich – `CHF`)
- 🇨🇭 **Zug** (Schweiz / Kanton & Stadt Zug – `CHF`)
- 🇬🇧 **London** (UK / England & Wales – `GBP`)
- 🇮🇪 **Dublin** (Irland – `EUR`)
- 🇺🇸 **San Francisco** (USA / Kalifornien – `USD`)
- 🇺🇸 **New York City** (USA / NY State & NYC – `USD`)

## Kernfunktionen (`v2026.2.0`)

- **Echtes Real-Netto statt *howmuch.tax*-Verzerrung:** Zieht die Krankenversicherung in **allen 7 Städten** auf vergleichbarem Niveau ab – auch dort, wo sie separat vom Netto bezahlt wird (z. B. Schweizer KVG/VVG, Irland VHI/Laya, UK PMI, US ACA). Das klassische *Lohnzettel-Netto* bleibt als Referenz direkt daneben sichtbar.
- **GKV- vs. PKV-Äquivalent & eigene Prämien:** Global umschaltbar (inkl. DE-JAEG-Prüfung, USA Employer-PPO vs. Selbstzahler ACA mit SF-Alterskurve vs. NYC Community Rating) sowie pro Stadt direkt auf der Quittung anpassbar.
- **Absicherungs-Matrix & Lücken-Ausgleich:** Markiert fehlende oder begrenzte Absicherungen (Pflegeversicherung, Rentenlücke, Arbeitslosigkeit) und rechnet optional private Ausgleichsbeiträge inkl. realer Steuerersparnis ein.
- **Lebenshaltungskosten (60 m² 1-Zimmer-Wohnung + Alltag) & Sparpotenzial:** Zuschaltbare 2026er Benchmarks (*Solide / Gut* vs. *Zentral / Gehoben*) inkl. Warmmiete, Nebenkosten/Council Tax, Lebensmitteln, exakten 2026er ÖPNV-Tickets und individueller Anpassung pro Stadt → berechnet das **Freie Sparpotenzial (Free Cashflow)**.
- **Break-Even-Rechner:** Berechnet exakt, welches Brutto in jeder anderen Stadt nötig ist, um das gleiche Real-Netto oder Freie Sparpotenzial wie in der Referenzstadt zu erreichen – inkl. 1-Klick-Übernahme.
- **Bonus/RSUs, AG-Vorsorge-Match & Schweiz-Spezialoptionen:** Prozentualer Bonus/RSU-Aufschlag, Arbeitgeber-Vorsorge-Match (*Gesetzlich* vs. *Corporate*), aktive **Säule 3a** (`7.258 CHF` Steuerabzug) sowie **CH-Quellensteuer** (B-Bewilligung `< 120.000 CHF`, automatischer NOV-Hinweis darüber).
- **Depot-, ETF- & Vermögenssteuer-Vergleich (2026):** Vergleicht Kursgewinn-, Dividenden- und Vermögenssteuer (u. a. DE 30 % ETF-Teilfreistellung & 3,20 % Vorabpauschale, CH 0 % Kursgewinne + ZH § 47 / ZG § 44/45 Vermögenssteuer, UK £20k ISA & 2026er Dividendensteuersätze, IE 38 % ETF Exit Tax + 8-J. Deemed Disposal, US LTCG + NIIT + CA/NYC).
- **Komfort & Export:** Gespeicherte Szenarien (`localStorage`) inkl. Beispiel-Angeboten, optionaler **Live-EZB-Wechselkurs**-Abruf (`frankfurter.dev` mit Offline-Fallback), **Share-Link** (`#s=...`), **CSV-Export** (Excel-kompatibel) und **Drucken / PDF**.

## Nutzung

Einfach [index.html](./index.html) direkt im Browser öffnen – kein Server, kein Build-Schritt, keine externen Abhängigkeiten.

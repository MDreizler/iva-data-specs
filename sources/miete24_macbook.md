# DATA-SOURCE: miete24 – MacBooks

## Quelle
- URL: https://www.miete24.com/macbook
- Anbieter: miete24
- Kategorie: Notebook / Apple MacBook

## Ziel
- Erfassung aller aktuell angebotenen MacBook-Mietpreise
- Zeitliche Versionierung (jede Ausführung = neue Messung)
- Speicherung in Supabase
- Spätere Anreicherung über Device-Master (Release-Datum etc.)

## Erfassungsumfang
- Produktname (raw)
- Monatlicher Mietpreis (EUR)
- Laufzeit (Monate)
- Verfügbarkeit
- Gerätekonfiguration:
  - Chip (M1/M2/M3/M4)
  - RAM (GB)
  - Speicher (GB)
  - Displaygröße (Zoll)

## Extraktionsregeln
- Jede Produktkarte = ein Datensatz
- Preis = angezeigter €/Monat-Wert
- Laufzeit = explizit angegeben, sonst Default 36
- Chip, RAM, Speicher, Displaygröße aus Produkttitel extrahieren

## Normalisierung
- "16 GB" → 16
- "512 SSD" → 512
- "14 Zoll" → 14
- Preise immer als numerischer Wert in EUR

## Persistenz
- Zielsystem: Supabase
- Tabelle: device_offers
- Modus: INSERT (keine Updates, Zeitreihe)

## Metadaten
- source = "miete24"
- source_url = Produkt-URL
- scraped_at = UTC Timestamp

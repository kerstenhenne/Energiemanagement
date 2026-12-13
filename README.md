# Energiemanagement

Web-App für das iPhone (Safari): Zählerstände manuell oder per Kamera erfassen. Sie berechnet PV-Erzeugung, Eigenverbrauch, Einspeisung, Netzbezug, Wärmepumpenverbrauch und Wasserverbrauch pro Tag (0–24 Uhr), Monat und Jahr, dazu die Kosten nach den eingetragenen Tarifen.

Die Messwerte bleiben **nur auf dem iPhone** (Browser-Speicher). In diesem Repository liegt nur der Programmcode.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die komplette App |
| `sw.js` | macht die App offline nutzbar |
| `manifest.webmanifest`, `icon-180.png`, `icon-512.png` | Name und Symbol für den Home-Bildschirm |
| `vorlage-papierwerte.csv` | Vorlage zum Nachtragen alter Werte (wird nicht hochgeladen) |

## Auf GitHub Pages veröffentlichen (einmalig)

1. Auf github.com oben rechts **+ › New repository**: Name `energiemanagement`, **Public**, „Add a README“ *nicht* anhaken › **Create repository**.
2. Auf der neuen Seite den Link **uploading an existing file** anklicken.
3. Diese 6 Dateien aus dem Finder in das Fenster ziehen: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-512.png`, `README.md`. Unten **Commit changes**.
4. **Settings › Pages**: bei *Branch* `main` und `/ (root)` wählen › **Save**.
5. Nach 1–2 Minuten erscheint dort die Adresse, z. B. `https://<dein-name>.github.io/energiemanagement/`.

## Auf dem iPhone einrichten

1. Die Adresse in **Safari** öffnen.
2. **Teilen › Zum Home-Bildschirm**. Die App danach immer über das Symbol starten: Nur dort sind die Daten dauerhaft gespeichert.
3. In der App unter **Einstellungen**: die Zählernummern, die Tarife (gültig ab, ct/kWh bzw. beim Wasser €/m³, €/Monat) und die PV-Leistung eintragen. Voreingestellt sind 10,26 kWp.
4. Beim ersten Foto die Kamera erlauben. Die Texterkennung lädt dann einmalig ihre Daten, danach funktioniert sie auch offline.

## Updates

Eine geänderte `index.html` wieder über **Add file › Upload files** hochladen. Die App lädt die neue Version beim nächsten Start mit Internet. Die Daten bleiben erhalten.

## Datensicherung

**Einstellungen › Sicherung erstellen** speichert eine JSON-Datei, z. B. in iCloud Drive oder Nextcloud. Fotos sind auf Wunsch enthalten. Die App erinnert nach 14 Tagen ohne Sicherung.

## Alte Werte nachtragen

Einzelne Werte trägst du über **Manuell** ein, mit frei wählbarem Datum und Uhrzeit. Für viele Werte gibt es **Einstellungen › CSV importieren** mit der Vorlage:

```
Datum;Uhrzeit;WP;PV;Bezug;Einspeisung;Wasser
01.03.2025;;12345,6;1234,567;23456,789;3456,789;1234,567
```

Leere Felder sind erlaubt. Ohne Uhrzeit nimmt die App 12:00 Uhr an.

## Berechnung

- Eigenverbrauch = PV-Erzeugung (8.2.1) − Einspeisung (2.8.1)
- Hausverbrauch = Netzbezug (1.8.1) + Eigenverbrauch. Die Wärmepumpe läuft separat über ihren eigenen Zähler und Tarif.
- Tageswerte: Die Zählerstände werden linear auf 0:00 Uhr umgerechnet. Tage mit Lücken über 48 h gelten als „geschätzt“.
- Wasser (m³, 3 Nachkommastellen) wird getrennt vom Strom ausgewertet. Kosten = m³ × Preis je m³ (Wasser + Abwasser) + anteiliger Grundpreis.
- Kosten = kWh × Arbeitspreis + anteiliger Grundpreis. Ersparnis = Eigenverbrauch × Arbeitspreis Haushaltsstrom.

# Blueprint – Better Thermostat Zeitplan (Preset-Modi)

Ein Home Assistant Automation-Blueprint, mit dem ein **Better Thermostat** rein nach einem konfigurierbaren Zeitplan (Wochentage und Uhrzeiten) automatisch in einen gewünschten **Preset-Modus** geschaltet wird.

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTechniktreffHalver%2FBlueprint-Better-Thermostat%2Fblob%2Fmain%2Fbetter_thermostat_zeitplan.yaml)

## Funktionsumfang

- **Gezielte Thermostat-Auswahl:** Auswahl genau eines Better Thermostat (`climate`-Entität der Integration `better_thermostat`).
- **Bis zu 20 Zeitplan-Blöcke:** Der Blueprint bietet 20 einzelne, ausklappbare Zeitplan-Sektionen (`Zeitplan 1` bis `Zeitplan 20`).
  - `Zeitplan 1` ist standardmäßig ausgeklappt und aktiviert.
  - `Zeitplan 2` bis `Zeitplan 20` sind standardmäßig eingeklappt und deaktiviert, sodass die Oberfläche übersichtlich bleibt und nur die tatsächlich benötigten Schaltzeitpunkte genutzt werden.
- **Flexible Einstellungen je Zeitplan-Block:**
  - **Aktiviert:** Schalter zum Aktivieren oder Deaktivieren des jeweiligen Zeitplans.
  - **Wochentage:** Mehrfachauswahl von Montag bis Sonntag (standardmäßig sind alle Wochentage ausgewählt und können einzeln ab- oder angewählt werden).
  - **Uhrzeit:** Genauer Zeitpunkt, zu dem der Preset-Modus geschaltet werden soll.
  - **Preset-Modus:** Auswahl aus `none` (Normal), `eco`, `boost`, `away` (Abwesend), `comfort` (Komfort), `sleep` (Schlafen), `activity` (Aktivität) sowie Möglichkeit zur freien Eingabe weiterer Presets.
- **Saubere Verarbeitung paralleler Uhrzeiten:** Durch `mode: queued` (`max: 20`) werden auch mehrere Zeitpläne mit identischer Uhrzeit (z. B. unterschiedliche Modi für Werktags und Wochenende) zuverlässig nacheinander geprüft und ausgeführt.

## Voraussetzungen

- **Home Assistant** ab Version `2024.10.0`
- Installierte und eingerichtete **Better Thermostat**-Integration (`better_thermostat`)

## Installation & Einrichtung

1. Klicke oben auf den **Import-Button** oder füge in Home Assistant unter **Einstellungen → Automatisierungen & Szenen → Blueprints → Blueprint importieren** folgende URL ein:
   ```text
   https://github.com/TechniktreffHalver/Blueprint-Better-Thermostat/blob/main/better_thermostat_zeitplan.yaml
   ```
2. Erstelle eine neue Automatisierung aus dem importierten Blueprint **Better Thermostat – Zeitplan (Preset-Modi)**.
3. Wähle das gewünschte **Better Thermostat** aus.
4. Konfiguriere **Zeitplan 1** (Wochentage, Uhrzeit und Preset-Modus).
5. Klappe bei Bedarf weitere Blöcke (**Zeitplan 2** bis **Zeitplan 20**) auf, aktiviere sie über den Schalter **Aktiviert** und lege die jeweiligen Wochentage, Uhrzeiten und Preset-Modi fest.
6. Speichere die Automatisierung.

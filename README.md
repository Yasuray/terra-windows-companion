# Terra Windows Companion

**Market insights. Craft smarter. Keep track of your gold.**

The desktop companion for **Terra Trade Pack** on WoW Forever connects your Windows PC with Terra Auction House and Terra Craft Planner. It supplies market data to the addons and gives you a separate desktop view of prices, price history and recorded gold movements.

**English / Deutsch · Windows · WoW Forever**

## Download

Get `TerraMarkt-Setup.exe` from [GitHub Releases](https://github.com/Yasuray/terra-windows-companion/releases) → **Assets**. Install the WoW addons separately through [CurseForge — Terra Trade Pack](https://www.curseforge.com/wow/addons/terra-trade-pack).

The Companion and the in-game addons have independent version numbers. This README describes the **0.5.x** Companion feature set; the Releases page shows the installer versions actually available for download.

## What the Companion does

- **Market data:** import prices from [Umbral Market](https://umbralmarket.com/forever) for the selected region and ruleset. Compare Alliance, Horde and Neutral markets, and inspect available 7-, 30- and 90-day price history.
- **Automatic updates:** opt into hourly market refreshes and export the resulting data to Terra Auction House. The in-game addon begins with no downloaded market data; the Companion supplies it.
- **Crafting integration:** Terra Craft Planner uses the shared price data for material cost estimates and production planning when both addons are installed.
- **Finance dashboard:** review recorded gold balances, income and expenses across characters with the updated Terra Auction House addon.
- **Trade journal and ledger:** import recorded transactions from WoW, distinguish cash flow from estimated profit where acquisition costs are known, and export records as CSV.
- **Local storage:** market and journal data are stored in a local database. The app supports English and German.

## First-time setup

1. Install and enable **Terra Auction House** (and optionally **Terra Craft Planner**) in WoW Forever.
2. Download and run the Windows installer. Launch the Companion.
3. Use the first-time setup wizard if available. Select the installed **TerraMarkt addon folder** in Addon path:

   ```text
   World of Warcraft\_forever_\Interface\AddOns\TerraMarkt
   ```

   Do not select the overall WoW folder or the Craft Planner folder.

4. Choose the region and ruleset that match your game.
5. Refresh prices and export them to the addon. Once the export completes, type `/reload` in WoW.

### Regular use

- Leave the hourly refresh option enabled if you want automatic market data updates. Reload WoW to read the latest export.
- After a full addon update, refresh or export the market data again if needed.
- After recording gold movements or collecting auction mail, `/reload` or log out to let WoW write its SavedVariables. The Companion can then import new ledger entries. Gold history starts when tracking begins; earlier unrecorded transactions cannot be recovered.
- To update the Windows app, fully close it, including the tray icon, before running the new installer.

---

## Deutsch

**Markt analysieren. Herstellung planen. Gold im Blick behalten.**

Der Windows Companion zu **Terra Trade Pack** versorgt Terra Auction House und Terra Craft Planner in WoW Forever mit Marktdaten. Parallel bietet er am Desktop eine eigene Übersicht über Preise, Preisverläufe und aufgezeichnete Goldbewegungen.

### Download

Lade `TerraMarkt-Setup.exe` unter [GitHub Releases](https://github.com/Yasuray/terra-windows-companion/releases) → **Assets** herunter. Die WoW-Addons werden separat über [CurseForge — Terra Trade Pack](https://www.curseforge.com/wow/addons/terra-trade-pack) installiert.

Companion und Addons haben eigene Versionsnummern. Diese Beschreibung bezieht sich auf die Funktionen der **0.5.x**-Reihe; die Releases-Seite zeigt die tatsächlich verfügbaren Installer-Versionen.

### Funktionen

- **Marktdaten:** Preise von [Umbral Market](https://umbralmarket.com/forever) für die passende Region und das Regelset abrufen. Allianz, Horde und Neutrales AH vergleichen sowie verfügbare Preisverläufe über 7, 30 und 90 Tage ansehen.
- **Automatische Aktualisierung:** Marktdaten auf Wunsch stündlich abrufen und ins Addon übertragen. Das Addon startet ohne heruntergeladene Marktdaten; der Companion liefert sie.
- **Craft Planner:** gemeinsame Preisdaten für Materialkosten, Kalkulation und Produktionsplanung nutzen, wenn beide Addons installiert sind.
- **Finanzdashboard:** Goldstand, Einnahmen und Ausgaben über mehrere Charaktere mit dem aktualisierten Terra Auction House auswerten.
- **Handelsjournal und Kontobuch:** aufgezeichnete Buchungen aus WoW einlesen, Geldfluss und geschätzten Gewinn bei bekannten Einkaufskosten getrennt auswerten und Daten als CSV exportieren.
- **Lokaler Datenbestand:** Markt- und Journaldaten werden in einer lokalen Datenbank gespeichert. Deutsch und Englisch verfügbar.

### Ersteinrichtung

1. Terra Auction House und optional Terra Craft Planner in WoW Forever installieren und aktivieren.
2. Den Windows-Installer herunterladen, installieren und die App starten.
3. Falls verfügbar, dem Einrichtungsassistenten folgen. Als **Addon-Pfad** den installierten Ordner **TerraMarkt** auswählen:

   ```text
   World of Warcraft\_forever_\Interface\AddOns\TerraMarkt
   ```

   Nicht den gesamten WoW-Ordner oder den Craft-Planner-Ordner auswählen.

4. Passende Region und Regelset einstellen.
5. Preise aktualisieren und ins Addon übertragen. Nach abgeschlossenem Export im Spiel `/reload` eingeben.

### Im Alltag

- Den stündlichen Abruf auf Wunsch aktivieren und die neuen exportierten Daten per `/reload` ins Spiel übernehmen.
- Nach einem vollständigen Addon-Update die Marktdaten bei Bedarf erneut übertragen.
- Nach Goldbewegungen oder abgeholter AH-Post `/reload` ausführen oder ausloggen, damit WoW seine SavedVariables schreibt. Der Companion kann die neuen Buchungen anschließend importieren. Der Goldverlauf beginnt mit der Aufzeichnung; ältere nicht erfasste Buchungen sind nicht rückwirkend verfügbar.
- Für ein Update der Windows-App den Companion vorher vollständig beenden, auch im Tray.

---

Market data / Marktdaten: [Umbral Market](https://umbralmarket.com/forever) · Feedback / Support: [Issues](https://github.com/Yasuray/terra-windows-companion/issues).

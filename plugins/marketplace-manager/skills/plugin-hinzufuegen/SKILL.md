---
name: plugin-hinzufuegen
description: "Nutze diesen Skill IMMER wenn der User einen GitHub-Link zu einem Skill oder Plugin schickt und ihn hinzufügen, speichern oder installieren möchte (z. B. 'füg das hinzu', 'neuer skill', 'installier das plugin', 'pack das in meinen marketplace'). Regelt den kompletten Ablauf über Ayos persönlichen Marketplace github.com/ayokb/ayo-plugins und gibt danach immer eine Schritt-für-Schritt-Anleitung aus."
---

# Plugin/Skill zum Marketplace hinzufügen

Ayos zentrale Verteilstelle ist `github.com/ayokb/ayo-plugins` (Marketplace-Name: `ayo-plugins`). Neue Skills/Plugins werden nie lokal einzeln installiert, sondern immer dort eingetragen.

## Ablauf

1. **Ziel-Repo prüfen** (via raw.githubusercontent.com): Hat es `.claude-plugin/plugin.json`?
   - **Ja** → nur Eintrag in `.claude-plugin/marketplace.json` ergänzen: `{"name": "<name>", "source": {"source": "github", "repo": "<owner>/<repo>"}, "description": "..."}`
   - **Nein** (nackter Skill) → SKILL.md kopieren nach `plugins/<name>/skills/<name>/SKILL.md` und `plugins/<name>/.claude-plugin/plugin.json` anlegen (Muster: deep-thinking), marketplace.json-Eintrag mit `"source": "./plugins/<name>"`
2. **README ergänzen**: das Plugin in `README.md` unter „Einbinden“ (`/plugin install <name>@ayo-plugins`) und unter „Inhalt“ (eigene oder externe Plugins) aufnehmen. Marketplace-Einträge einheitlich halten: deutsche Beschreibung, `keywords`, bei externen Plugins `license`.
3. **Committen/pushen** — per GitHub-Web-Editor (Browser-Tools) wenn möglich, sonst dem User fertige Dateiinhalte geben.
4. **Verifizieren**: raw-URL der marketplace.json laden und JSON prüfen.

## Danach IMMER diese Anleitung ausgeben

**Cowork / Claude Desktop (einmalig):**
1. Customize → Plugins → Marketplace „ayo-plugins" aktualisieren
2. `<plugin-name>` installieren

**Claude Code / CLI (einmalig):**
1. `/plugin marketplace update ayo-plugins`
2. `/plugin install <plugin-name>@ayo-plugins`

**Hinweis:** Ist derselbe Skill noch als lokaler Einzel-Skill installiert → unter Customize entfernen (Dubletten vermeiden). Ab dann aktualisiert sich das Plugin in beiden Apps automatisch mit jedem Git-Push.

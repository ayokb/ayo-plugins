# ayo-plugins

Persönlicher Plugin-Marketplace: einmal pflegen, überall nutzen.

## Einbinden

**Claude Code / CLI:**
```
/plugin marketplace add ayokb/ayo-plugins
/plugin install deep-thinking@ayo-plugins
/plugin install humanizer@ayo-plugins
/plugin install marketplace-manager@ayo-plugins
/plugin install earshot@ayo-plugins
```

**Cowork / Claude Desktop:**
Customize → Plugins → „+" → Add marketplace → Add from a repository → Git-URL dieses Repos, dann die gewünschten Plugins installieren.

## Inhalt
- `deep-thinking` – gebündelt in diesem Repo (`plugins/deep-thinking`)
- `humanizer` – wird direkt aus dem Original-Repo `blader/humanizer` bezogen (dort schon als Plugin gepflegt)
- `marketplace-manager` – gebündelt in diesem Repo (`plugins/marketplace-manager`); trägt neue GitHub-Plugins/Skills in diesen Marketplace ein und gibt die Einricht-Anleitung aus
- `earshot` – wird direkt aus dem Original-Repo `Leonxlnx/earshot` bezogen; erzeugt Soundeffekte aus einer Beschreibung (lokal, nur CPU)

## Aktualisieren
Änderung an einem Skill unter `plugins/<name>/skills/` → `version` in `plugins/<name>/.claude-plugin/plugin.json` hochzählen → committen & pushen. Claude Code: `/plugin marketplace update`. Cowork zieht Updates beim Marketplace-Refresh.

# ayo-plugins

Persönlicher Plugin-Marketplace: einmal pflegen, überall nutzen.

## Einbinden

**Claude Code / CLI:**
```
/plugin marketplace add ayokb/ayo-plugins
/plugin install deep-thinking@ayo-plugins
/plugin install humanizer@ayo-plugins
```

**Cowork / Claude Desktop:**
Customize → Plugins → „+" → Add marketplace → Add from a repository → Git-URL dieses Repos, dann beide Plugins installieren.

## Inhalt
- `deep-thinking` – gebündelt in diesem Repo (`plugins/deep-thinking`)
- `humanizer` – wird direkt aus dem Original-Repo `blader/humanizer` bezogen (dort schon als Plugin gepflegt)

## Aktualisieren
Änderung an `plugins/deep-thinking/skills/deep-thinking/SKILL.md` → committen & pushen. Claude Code: `/plugin marketplace update`. Cowork zieht Updates beim Marketplace-Refresh.

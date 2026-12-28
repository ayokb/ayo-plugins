# ayo-plugins

Persönlicher Plugin-Marketplace: einmal pflegen, überall nutzen.

## Einbinden

**Claude Code / CLI:**
```
/plugin marketplace add ayokb/ayo-plugins
/plugin install deep-thinking@ayo-plugins
/plugin install marketplace-manager@ayo-plugins
/plugin install humanizer@ayo-plugins
/plugin install earshot@ayo-plugins
/plugin install openverse-sfx@ayo-plugins
/plugin install social-media-skills@ayo-plugins
/plugin install youtube-agent@ayo-plugins
/plugin install hyperframes@ayo-plugins
/plugin install hallmark@ayo-plugins
/plugin install taste-skill@ayo-plugins
```

**Cowork / Claude Desktop:**
Customize → Plugins → „+“ → Add marketplace → Add from a repository → Git-URL dieses Repos, dann die gewünschten Plugins installieren.

## Inhalt

**Eigene Plugins (liegen in diesem Repo):**
- `deep-thinking` (`plugins/deep-thinking`): strukturierter Tiefdenk-Modus für komplexe Probleme (Abi-Vorbereitung, Physik, Mathe, Philosophie, Entscheidungen)
- `marketplace-manager` (`plugins/marketplace-manager`): trägt neue GitHub-Plugins/Skills in diesen Marketplace ein und gibt die Einricht-Anleitung aus
- `openverse-sfx` (`plugins/openverse-sfx`): echte, frei nutzbare Geräusche und Musik für Videos über Openverse suchen, mischen und prüfen (Kopie aus `Varnan-Tech/opendirectory`, MIT, Stand `caac7cd`)

**Externe Plugins (werden direkt aus dem Original-Repo bezogen):**
- `humanizer` (`blader/humanizer`): entfernt typische Merkmale von KI-Texten
- `earshot` (`Leonxlnx/earshot`): erzeugt Soundeffekte aus einer Beschreibung, lokal, nur CPU; enthält auch den Skill `real-sound` (Videos mit echten Aufnahmen vertonen)
- `social-media-skills` (`social-media-skills/skills`): 106 Social-Media-Skills für TikTok-Wachstum, Hooks, Captions, A/B-Tests, Auswertung und Planung
- `youtube-agent` (`Jakeschincariol/youtube-agent-skill`): 11 YouTube-Skills für Skripte, Hooks, Titel + Thumbnails, Kapitel, SEO, Shorts und Auswertung
- `hyperframes` (`heygen-com/hyperframes`): Videos aus HTML bauen und rendern, mit GSAP-Animationen und Untertiteln
- `hallmark` (`Nutlope/hallmark`): Design-Skill gegen den typischen KI-Look, mit Themes, Prüfregeln und Checker
- `taste-skill` (`Leonxlnx/taste-skill`): eigenständige Websites statt generischer KI-Seiten, dazu ein Skill für klare Texte

## Aktualisieren

- **Eigenes Plugin:** Skill unter `plugins/<name>/skills/` ändern → `version` in `plugins/<name>/.claude-plugin/plugin.json` hochzählen → committen & pushen.
- **Externes Plugin:** nichts zu tun, Updates kommen aus dem Original-Repo.
- **Neues Plugin:** Eintrag in `.claude-plugin/marketplace.json` ergänzen und oben in dieser README aufnehmen (macht `marketplace-manager` automatisch).

Danach in Claude Code `/plugin marketplace update ayo-plugins`. Cowork zieht Updates beim Marketplace-Refresh.

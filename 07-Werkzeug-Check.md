🚦 *Dritte Freigabe.* Vibewright prüft **deinen Rechner** und **dein Claude-Setup** (Plugins, Skills, MCP).
Balken: 🟥 fehlt · 🟩 vorhanden · ⬜ nicht nötig. Fehlendes ist vorausgewählt. **Installiert wird nichts** – Angehaktes wird zur Aufgabe in der passenden Phase (Installationen oben, eigene Projekt-Skills unten). Widersprüche zum Plan korrigiert Claude und zeigt sie oben an. **Übernehmen** schreibt alle Dateien.

**Woher die Vorschläge kommen**
- **Dein Rechner:** installierte Programme (prüft Vibewright selbst), deine Claude-Plugins samt ihrer Skills, eigene Skills (auch im Code-Ordner des Projekts) und MCP-Server.
- **Plugin-Kataloge:** alle Marktplätze, die du in Claude Code eingebunden hast (der offizielle zuerst), dazu der Katalog [claude-skills](https://github.com/alirezarezvani/claude-skills) – auch wenn du ihn noch nicht eingebunden hast.
- **[SkillsMP](https://skillsmp.com):** Passt nichts aus den Katalogen, sucht Vibewright dort nach einem fertigen Skill. In Frage kommen nur Skills aus GitHub-Repos mit **mindestens 50.000 Sternen**, die **Claude-kompatibel** sind (gültige `SKILL.md` in einem Repo, das ein Claude-Plugin ist oder den Skill unter `.claude/skills` hat). Claude übernimmt einen nur, wenn er wirklich passt.
- **Download-Links** werden geprüft: Ist einer tot, ersetzt Claude ihn durch die aktuelle Herstellerseite; klappt auch das nicht, steht ⚠ davor.

![tool-check](https://raw.githubusercontent.com/neodk2004/vibewright/main/docs/screenshots/tool-check.png)

---
[← Plan](06-Plan) · [Übersicht](Home) · [Die Dateien →](08-Die-Dateien)

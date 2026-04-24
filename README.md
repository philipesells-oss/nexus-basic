# NEXUS SQUADS — Básico

> **6 Times de IA Especialistas. Direto no Seu Claude Code.**

---

## O Que Está Incluído

| Squad | Agentes | Especialidade |
|-------|---------|---------------|
| **Brand Squad** | 15 | Branding, naming, identidade de marca — David Aaker, Marty Neumeier, Al Ries... |
| **Copy Squad** | 23 | Copywriting — Gary Halbert, David Ogilvy, Eugene Schwartz, Dan Kennedy... |
| **Design Squad** | 8 | UX/UI e design systems — Brad Frost, Dan Mall, Dave Malouf... |
| **Data Squad** | 7 | Analytics e growth — Sean Ellis, Avinash Kaushik, Peter Fader... |
| **Storytelling** | 12 | Narrativa e pitch — Joseph Campbell, Nancy Duarte, Oren Klaff... |
| **Movement** | 7 | Construção de movimentos, manifestos e comunidades |

---

## Instalação

### Pré-requisitos
- [Node.js 18+](https://nodejs.org)
- [Git](https://git-scm.com)
- [Claude Code](https://docs.anthropic.com/claude-code) — `npm install -g @anthropic-ai/claude-code`

### Passo 1 — Instalar o AIOS (base)
```bash
git clone https://github.com/SynkraAI/aios-core.git ~/aios-core
cd ~/aios-core && npm install && npm link
cp -r ~/aios-core/.claude/commands/AIOS ~/.claude/commands/AIOS
```

### Passo 2 — Instalar os 6 Nexus Squads
```bash
git clone https://github.com/philipesells-oss/nexus-basic.git ~/nexus-basic
cp -r ~/nexus-basic/* ~/.claude/commands/
```

### Passo 3 — Verificar
Feche e abra o Claude Code. Digite `/` — seus 6 times aparecem.

---

## Como Usar

```bash
/copy-squad:agents:gary-halbert
/brand-squad:tasks:generate-names
/design-squad:tasks:create-design-system
/data-squad:tasks:analyze-data
/storytelling:agents:joseph-campbell
/movement:tasks:build-movement
```

---

> Quer os 12 squads completos? Acesse o plano **Elite** em nexus-squads.

---

**NEXUS SQUADS Básico** — 6 Times de IA para o Claude Code

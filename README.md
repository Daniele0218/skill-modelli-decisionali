# Skill per i modelli decisionali (fork di TypeSafe Agent Skills)

Questo repository è un fork di [typesafe-ai/skills](https://github.com/typesafe-ai/skills), la skill ufficiale di TypeSafe per
costruire con i modelli decisionali (System One), come Jev. **Non è un prodotto ufficiale di TypeSafe**: la skill originale è loro, con
licenza MIT, e qui resta com'è.

## Che cosa aggiunge il fork

La skill ufficiale spiega come si costruisce un'integrazione quando hai già deciso di usare un modello decisionale. Questo fork
aggiunge il passo prima: l'agente, mentre progetta o rivede un tuo workflow, riconosce i punti dove un modello decisionale conviene e
te lo propone in una frase, senza costruire niente finché non dici di sì.

- [`skills/typesafe-ai/references/when-to-suggest.md`](skills/typesafe-ai/references/when-to-suggest.md): il test in 5 punti per
  capire se un passo è adatto, dove guardare in un workflow che esiste già, quando non proporlo, dove si mette nel flusso e come
  formulare la proposta.
- [`skills/typesafe-ai/references/open-models.md`](skills/typesafe-ai/references/open-models.md) (dal 1/12/2026): i modelli
  aperti di Cloudflare. **Clef**, **Clef-flash** e **Clef-omni** sono modelli decisionali con la stessa API di Jev;
  **Clairic** e **Clairic Flash** sono modelli di estrazione, che leggono valori (importi, date, nomi, codici) da testi,
  foto e PDF. Per ognuno: come funziona, dove gira (Workers AI di Cloudflare oppure Ollama sul proprio PC), quanto costa,
  quale scheda video serve, e una prova vera di Clef-flash.
- Due sezioni nuove in `SKILL.md`: «Suggest it where it fits», che rimanda al primo file, e «Open models: Clef and
  Clairic», che rimanda al secondo.
- La descrizione della skill, allargata: ora si attiva anche quando progetti o rivedi workflow, automazioni e pipeline di
  agenti, e quando si parla di Clef o di Clairic.

## Come si installa

La skill segue lo standard aperto delle Agent Skills: è una cartella con un file `SKILL.md`. Per questo funziona con ogni
agente che legge le skill: Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Windsurf, Cline, Goose,
Roo Code, Kiro, Continue, Amp, Antigravity e gli altri che skills.sh supporta (79 agenti il 1/12/2026).

Con Claude Code, nel terminale:

```bash
claude plugin marketplace add Daniele0218/skill-modelli-decisionali
claude plugin install typesafe@modelli-decisionali
```

Con gli altri agenti, tramite skills.sh (serve Node.js):

```bash
npx skills add Daniele0218/skill-modelli-decisionali --skill typesafe-ai
```

Il comando chiede per quale agente installarla. Per dirlo subito si aggiunge `-a`, per esempio `-a codex`, `-a cursor`,
`-a gemini-cli` o `-a github-copilot`. Di norma la skill finisce nel progetto in cui ti trovi; con `-g` vale per tutti i
tuoi progetti.

A mano, senza strumenti: copia la cartella [`skills/typesafe-ai`](skills/typesafe-ai) nella cartella delle skill del tuo
agente. Per molti agenti è `.agents/skills/` dentro il progetto; per Claude Code è `.claude/skills/`.

Senza installare niente: dai al tuo agente i link di questi tre file e chiedigli di leggerli.

- [`SKILL.md`](https://raw.githubusercontent.com/Daniele0218/skill-modelli-decisionali/main/skills/typesafe-ai/SKILL.md)
- [`when-to-suggest.md`](https://raw.githubusercontent.com/Daniele0218/skill-modelli-decisionali/main/skills/typesafe-ai/references/when-to-suggest.md)
- [`open-models.md`](https://raw.githubusercontent.com/Daniele0218/skill-modelli-decisionali/main/skills/typesafe-ai/references/open-models.md)

Se hai già installato la skill ufficiale, toglila prima: le due hanno lo stesso nome.

Per aggiornarla: `npx skills update`. Con Claude Code: `claude plugin marketplace update modelli-decisionali`, poi
`claude plugin update typesafe@modelli-decisionali`.

## Come si usa

Lavora come sempre. Quando chiedi all'agente di progettare o rivedere un workflow, alla fine ti dice se c'è un passo dove un modello
decisionale conviene. Per chiederlo tu:

> Guarda questo workflow e dimmi dove converrebbe un modello decisionale o un modello di estrazione.

Per usare Jev serve una chiave API di TypeSafe (la documentazione ufficiale è su [docs.typesafe.ai](https://docs.typesafe.ai)).
Senza chiave c'è **Clef** di Cloudflare, che risponde alle stesse domande:

- gratis sul tuo PC con Ollama (`ollama pull clef-flash`), se hai una buona scheda video: con meno memoria funziona lo
  stesso, ma più piano;
- oppure su Workers AI di Cloudflare, con la quota gratuita di ogni giorno (circa 2,9 milioni di token al giorno per
  Clef-flash).

Per leggere valori da testi, foto e PDF c'è **Clairic**, su Workers AI. Prezzi, limiti e una prova vera sono in
[`open-models.md`](skills/typesafe-ai/references/open-models.md).

## Licenza

MIT, come l'originale: chiunque può usarla, copiarla e modificarla, anche per lavoro. Vale anche per le aggiunte di questo
fork.

Qui sotto c'è il README originale di TypeSafe.

---

# TypeSafe Agent Skills

Agent skills for building with [TypeSafe](https://typesafe.ai): typed decisions and probabilities from System One models.

You can [read SKILL.md on GitHub](https://github.com/typesafe-ai/skills/blob/main/skills/typesafe-ai/SKILL.md) or fetch its [raw Markdown](https://raw.githubusercontent.com/typesafe-ai/skills/main/skills/typesafe-ai/SKILL.md).

## Install

### Claude Code plugin

Run in your terminal:

```bash
claude plugin marketplace add typesafe-ai/skills
claude plugin install typesafe@typesafe-ai
```

### Other agents via skills.sh

```bash
npx skills add typesafe-ai/skills --skill typesafe-ai
```

Select your agent when prompted. Installation is project-local by default; add `-g` to install globally.

See the [installation guide](https://docs.typesafe.ai/agent-skill#installation) for a prompt to copy to your agent, manual installation, and updates.

## Use

Ask your agent, for example:

> Use TypeSafe to route incoming support tickets by department, with human review for uncertain decisions.

In Claude Code, you can explicitly invoke the plugin skill with `/typesafe:typesafe-ai`.

| Skill | Purpose |
|---|---|
| [typesafe-ai](skills/typesafe-ai/SKILL.md) | Design TypeSafe integrations: state and questions, request composition, live probing, and pointers to current docs |

## License

[MIT](LICENSE).

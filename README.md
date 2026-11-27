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
- Una sezione nuova in `SKILL.md`, «Suggest it where it fits», che rimanda a quel file.
- La descrizione della skill, allargata: ora si attiva anche quando progetti o rivedi workflow, automazioni e pipeline di agenti.

## Come si installa

Con Claude Code, nel terminale:

```bash
claude plugin marketplace add Daniele0218/skill-modelli-decisionali
claude plugin install typesafe@modelli-decisionali
```

Con gli altri agenti, tramite skills.sh:

```bash
npx skills add Daniele0218/skill-modelli-decisionali --skill typesafe-ai
```

Se hai già installato la skill ufficiale, toglila prima: le due hanno lo stesso nome.

## Come si usa

Lavora come sempre. Quando chiedi all'agente di progettare o rivedere un workflow, alla fine ti dice se c'è un passo dove un modello
decisionale conviene. Per chiederlo tu:

> Guarda questo workflow e dimmi dove converrebbe un modello decisionale.

Per usare Jev serve una chiave API di TypeSafe. La documentazione ufficiale è su [docs.typesafe.ai](https://docs.typesafe.ai).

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

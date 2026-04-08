# UX Psychology Skill for Claude Code

Skill de psychologie cognitive appliquee au design d'interface. **106 biais cognitifs et principes comportementaux** organises selon le cycle de decision utilisateur, bases sur le framework [Growth.Design](https://growth.design/psychology).

## Pourquoi ce skill ?

Les skills UX existants couvrent l'implementation technique (tokens, Tailwind, composants) et la critique visuelle (hierarchie, contraste, accessibilite). Aucun ne couvre la **couche psychologique** : comprendre *pourquoi* les utilisateurs agissent comme ils agissent et concevoir en consequence.

## Le framework : 4 etapes du cycle de decision

| Etape | Fichier | Biais |
|-------|---------|-------|
| **Information** — L'utilisateur filtre l'info recue | `references/information-biases.md` | 28 biais |
| **Meaning** — Il cherche du sens, comble les trous | `references/meaning-biases.md` | 32 biais |
| **Time** — Il est presse, cherche des raccourcis | `references/time-biases.md` | 28 biais |
| **Memory** — Il essaie de retenir l'essentiel | `references/memory-biases.md` | 17 biais |

## Installation

```bash
git clone https://github.com/agencenunc/claude-ux-psychology.git ~/.claude/skills/ux-psychology
```

Ou manuellement :

```bash
mkdir -p ~/.claude/skills/ux-psychology/references
curl -sL https://raw.githubusercontent.com/agencenunc/claude-ux-psychology/main/SKILL.md -o ~/.claude/skills/ux-psychology/SKILL.md
curl -sL https://raw.githubusercontent.com/agencenunc/claude-ux-psychology/main/references/information-biases.md -o ~/.claude/skills/ux-psychology/references/information-biases.md
curl -sL https://raw.githubusercontent.com/agencenunc/claude-ux-psychology/main/references/meaning-biases.md -o ~/.claude/skills/ux-psychology/references/meaning-biases.md
curl -sL https://raw.githubusercontent.com/agencenunc/claude-ux-psychology/main/references/time-biases.md -o ~/.claude/skills/ux-psychology/references/time-biases.md
curl -sL https://raw.githubusercontent.com/agencenunc/claude-ux-psychology/main/references/memory-biases.md -o ~/.claude/skills/ux-psychology/references/memory-biases.md
```

## Utilisation

Le skill se declenche automatiquement dans Claude Code quand tu mentionnes :
- Biais cognitifs, psychologie UX, nudge, persuasion design
- Audit comportemental, dark patterns, heuristiques de decision
- "Quel biais utiliser pour...", "Comment rendre cette page plus persuasive"

Ou invoque-le directement : `/ux-psychology`

## Cas d'usage

- **Audit psychologique** d'une interface ou d'un parcours
- **Recommandations design** pour un type de page (pricing, onboarding, landing, e-commerce)
- **Enrichissement de brief** client avec des leviers psychologiques
- **Support de formation** sur les biais cognitifs UX

## Garde-fous ethiques

Chaque recommandation respecte ces principes :
- **Nudge, pas manipulation** : un nudge preserve la liberte de choix
- **Transparence** : la rarete artificielle et la fausse urgence sont des dark patterns
- **Test de la symetrie** : "Si l'utilisateur savait ce que je fais, serait-il OK ?"
- **Exit points** : toujours permettre de quitter, annuler, se desabonner

## Credits

Framework base sur les travaux de [Growth.Design](https://growth.design/psychology). Skill cree par [NUNC](https://nunc.me).

## Licence

MIT

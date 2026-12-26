## Installation

Télécharge ou clone ce dépôt, puis récupère le dossier `recherche-polices` qui contient `SKILL.md`.

### Claude sur le web

1. Compresse le dossier `recherche-polices` en ZIP. L’archive doit s’ouvrir directement sur le dossier `recherche-polices/`, qui contient `SKILL.md`.
2. Dans Claude, ouvre **Personnaliser → Compétences**, puis importe le ZIP et active la compétence.
3. Dans une nouvelle conversation, joins ton image et demande à Claude d’utiliser la compétence `recherche-polices`.

[Documentation de Claude sur les compétences personnalisées](https://support.claude.com/fr/articles/12512198-comment-creer-des-competences-personnalisees)

### Claude Code

1. Copie le dossier dans `.claude/skills/recherche-polices/` à la racine du projet. Pour l’utiliser dans tous tes projets, place-le dans `~/.claude/skills/recherche-polices/`.
2. Ouvre Claude Code et lance `/recherche-polices`. Joins l’image ou indique le chemin du fichier.

[Documentation de Claude Code](https://code.claude.com/docs/en/skills)

### Codex

1. Copie le dossier dans `.agents/skills/recherche-polices/` à la racine du projet, ou dans `~/.agents/skills/recherche-polices/` pour tous tes projets.
2. Démarre une nouvelle session. Joins l’image et invoque `$recherche-polices` dans ton message.

[Documentation d’installation pour Codex](https://developers.openai.com/api/reference/cli)

### GitHub Copilot dans VS Code

1. Copie le dossier dans `.github/skills/recherche-polices/` à la racine du projet.
2. Ouvre le chat de VS Code en mode Agent, joins l’image ou indique son chemin, puis demande à Copilot d’utiliser le skill `recherche-polices`.

[Documentation des Agent Skills dans VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)

### Gemini CLI

1. Copie le dossier dans `.gemini/skills/recherche-polices/` à la racine du projet, ou dans `~/.gemini/skills/recherche-polices/` pour tous tes projets.
2. Ouvre Gemini CLI et utilise `/skills list` pour vérifier que le skill est détecté. Si la session était déjà ouverte, utilise `/skills reload`.
3. Demande à Gemini d’utiliser `recherche-polices` et indique le chemin de l’image.

[Documentation des Agent Skills dans Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/using-agent-skills.md)

## Utilisation

Fournis une image et demande à ton agent d’utiliser le skill `recherche-polices`. Par exemple :

> Analyse le lettrage de cette image et trouve les polices les plus proches avec le skill `recherche-polices`.

Le workflow complet nécessite un agent capable de lire l’image et de consulter le web pour vérifier les spécimens, les liens et les licences. Un recadrage net, pris de face et montrant plusieurs lettres différentes, facilite la comparaison.
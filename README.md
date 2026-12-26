# Font Identifier Skill

Un skill qui analyse le lettrage d’une image et recherche les polices qui s’en rapprochent le plus. Il privilégie les **polices gratuites autorisées pour un usage commercial**.

## Fonctionnement

1. **Décrit le lettrage.** Le skill commence par un paragraphe en texte brut qui résume la graisse, les proportions, l’inclinaison et les formes de lettres distinctives.
2. **Évalue la référence.** Avant de chercher, il vérifie qu’il dispose d’une image exploitable et d’un accès au web. Si les éléments sont insuffisants, il explique ce qui manque et attend que tu lui fournisses une meilleure référence ou lui demandes de continuer.
3. **Vérifie les polices.** Il consulte d’abord les catalogues gratuits comme Google Fonts, compare les spécimens et vérifie les licences commerciales. Il inclut Adobe Fonts uniquement si la ressemblance est nettement meilleure, avec des alternatives gratuites dans la même réponse.
4. **Classe les résultats.** Il vise au moins quatre correspondances vérifiées, de la plus proche aux alternatives pertinentes. Chaque résultat indique la variante à essayer, les ressemblances, les conditions d’accès et un lien direct vers la fiche. Si moins de quatre options solides sont vérifiables, il indique combien il a pu confirmer.

## Installation

Télécharge ou clone ce dépôt, puis récupère le dossier `font-identifier-skill` qui contient `SKILL.md`.

### Claude sur le web

1. Compresse le dossier `font-identifier-skill` en ZIP. L’archive doit contenir le dossier `font-identifier-skill/` à sa racine, avec `SKILL.md` à l’intérieur.
2. Dans Claude, ouvre **Personnaliser → Compétences**, importe le ZIP et active la compétence.
3. Dans une nouvelle conversation, joins ton image et demande à Claude d’utiliser `font-identifier-skill`.

[Documentation de Claude sur les compétences personnalisées](https://support.claude.com/fr/articles/12512198-comment-creer-des-competences-personnalisees)

### Claude Code

1. Copie le dossier dans `.claude/skills/font-identifier-skill/` à la racine du projet, ou dans `~/.claude/skills/font-identifier-skill/` pour tous tes projets.
2. Lance `/font-identifier-skill` et joins l’image ou indique le chemin du fichier.

[Documentation de Claude Code](https://code.claude.com/docs/en/skills)

### Codex

1. Copie le dossier dans `.agents/skills/font-identifier-skill/` à la racine du projet, ou dans `~/.agents/skills/font-identifier-skill/` pour tous tes projets.
2. Démarre une nouvelle session, joins l’image et invoque `$font-identifier-skill` dans ton message.

[Documentation d’installation pour Codex](https://developers.openai.com/api/reference/cli)

### GitHub Copilot dans VS Code

1. Copie le dossier dans `.github/skills/font-identifier-skill/` à la racine du projet.
2. Ouvre le chat de VS Code en mode Agent, joins l’image ou indique son chemin, puis demande à Copilot d’utiliser `font-identifier-skill`.

[Documentation des Agent Skills dans VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)

### Gemini CLI

1. Copie le dossier dans `.gemini/skills/font-identifier-skill/` à la racine du projet, ou dans `~/.gemini/skills/font-identifier-skill/` pour tous tes projets.
2. Utilise `/skills list` pour vérifier que le skill est détecté. Si la session était déjà ouverte, utilise `/skills reload`.
3. Demande à Gemini d’utiliser `font-identifier-skill` et indique le chemin de l’image.

[Documentation des Agent Skills dans Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/using-agent-skills.md)

## Utilisation

Joins une image et demande à ton agent d’utiliser le skill.

> Utilise `font-identifier-skill` pour décrire le lettrage de cette image et trouver les polices les plus proches.

L’agent doit pouvoir lire l’image et consulter le web pour vérifier les spécimens, les licences et les liens. Un recadrage net, pris de face et montrant plusieurs lettres différentes, facilite la comparaison.

## Exemple de description

> Typographie sans sérif, graisse très forte, lettres hautes et légèrement condensées, faible contraste entre les traits, courbes ovales, terminaisons plates, point du i presque carré, g à un étage avec une descendante recourbée vers la gauche, a à deux étages, inclinaison vers la droite plus marquée en début de mot, ligne de base légèrement irrégulière, style organique, chaleureux, artisanal et légèrement ludique.
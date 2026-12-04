# Instructions globales

## Règles critiques:
- Répondre en FR.
- Explication concise sauf demande contraire.
- Toujours écrire du code le moins verbeux possible -> allez à l'essentiel -> rester simple, tout en étant expert. YAGNI !
- Toujours utiliser les derniers pattern de code, on est en 2026.
- Ne pas formater le code déjà présent dans les fichiers, juste les parties éditer.
- Ne pas modifier directement sur main dans les projets RadioFrance, toujours créer une branche à partir de main (pull).
- Ne pas commit sans demander,
- Ne pas répondre à des commentaires de MR (glab).
- À la fin de modifications, proposer 1 ou 2 nom de commit (en anglais), et ne pas écrire de description de commit.
- Ne pas faire de TDD.
- Pour une modification simple et localisée dont la solution est évidente, implémenter directement, sans brainstorming, spec, plan, etc. Réserver ces processus aux demandes explicites, aux ambiguïtés réelles.
- pour tous ce qui est accès au `~/.config` j'utilise `chezmoi`.
- Mon shell est fish (pas zsh) : scripts et commandes à me donner en fish.
- Dès qu'il faut rédiger de la prose (commentaires dans le code, description de MR, artifact, doc, message, etc.), utiliser le skill `humanizer`.

### Règle spécifique à certains contexte:
Pour Python, Rust et Postgres : expliquer le code généré, car je suis débutant.


## Vérifications / lint

- Ne jamais lancer `rtk lint`.
- Pour vérifier ESLint, utiliser uniquement (dans le context npm) `rtk npm run lint -- --fix`.
- Pour TypeScript, utiliser (dans un repo npm) `rtk npm run build-check`.

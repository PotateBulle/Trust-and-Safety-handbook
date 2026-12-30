# Lire et mettre à jour le manuel

**- [Update 30 Décembre 2026]**

## Téléphone et ordinateur

Extrais le ZIP puis ouvre [Manuel.html](23_Manuel_Hors_Ligne/Manuel.html) dans un navigateur avec JavaScript activé. Si la visionneuse du téléphone bloque les interactions, choisis « Ouvrir avec » et sélectionne un navigateur compatible avec les fichiers locaux. Sur GitHub, les fiches restent directement lisibles depuis [l’index](INDEX.md).

Le menu donne accès aux rubriques. Recherche un mot ou un code comme SCN-111. Évite de saisir des données personnelles. Les favoris dépendent du stockage local du navigateur et peuvent disparaître si tu déplaces le fichier. Seuls les liens externes nécessitent une connexion.

## Mise à jour du dépôt privé

Place le contenu du dossier extrait au même niveau que le README de l’édition précédente. Garde une copie des modifications personnelles et compare les fichiers avant de remplacer les versions locales. Ne copie pas l’archive elle-même.

~~~bash
git status
git diff
~~~

Si le dépôt est consacré au manuel et que tous les changements affichés lui appartiennent, prépare les fichiers depuis le dossier du manuel. Vérifie la liste avant de valider.

~~~bash
git add .
git status
git commit -m "Manuel 1.2.0 · Manuel de terrain pour les modérateurices"
git push
~~~

Ne publie aucune pièce de dossier réel. Conserve le dépôt privé. Le manuel HTML est autonome et ne se synchronise pas automatiquement avec les modifications ultérieures des fichiers Markdown.

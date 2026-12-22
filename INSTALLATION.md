# Utilisation et intégration à Git

Décompresser l’archive. Ouvrir le fichier Manuel.html placé dans 23_Manuel_Hors_Ligne. Sur GitHub, utiliser README.md et INDEX.md. Pour lire l’interface interactive, ouvrir la copie locale.

## Dépôt déjà utilisé

Ne pas remplacer les dossiers existants. Copier le répertoire extrait au complet dans un nouveau sous-dossier nommé Manuel_v1 du dépôt cloné. Vérifier que ce sous-dossier n’existe pas et que l’index Git ne contient pas d’autres changements préparés. Depuis la racine du dépôt, effectuer ces commandes.

```bash
git status
git add Manuel_v1/
git status
git commit -m "Ajout du manuel de terrain v1.0.0"
git push
```

Ajouter si besoin un lien vers Manuel_v1/README.md dans la page d’accueil déjà présente. Pour une installation seule, placer le contenu extrait dans un dépôt vide, fichier .gitignore compris. Utiliser git add . uniquement après contrôle du contenu.

## Précautions

Ne jamais copier le dossier d’une investigation réelle dans le dépôt. Les exclusions ne protègent pas les fichiers déjà suivis ou les données recopiées dans du texte. Modifier les sources Markdown ne réécrit pas la copie HTML autonome. Les favoris sont propres au navigateur et au chemin local selon ses réglages.

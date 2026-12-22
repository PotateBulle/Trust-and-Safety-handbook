# Publier sur GitHub

Crée un dépôt **privé vide** nommé `cyber-investigation-academy`, sans README, licence ni fichier gitignore. Depuis le dossier qui contient le ZIP, sous Linux avec Git configuré pour ton compte, lance ces commandes.

```bash
unzip cyber-investigation-academy-v0.1.0.zip
cd cyber-investigation-academy
git init -b main
git add .
git diff --cached --stat
```

Vérifie la liste. Ajuste le nom du compte ou du dépôt si nécessaire.

```bash
git commit -m "Initialise le parcours de formation v0.1.0"
git remote add origin https://github.com/PotateBulle/cyber-investigation-academy.git
git push -u origin main
```

Si le dépôt contient déjà des commits, clone-le d’abord et copie le contenu extrait, fichiers cachés compris, en vérifiant les éventuels doublons. Utilise ensuite le dépôt cloné et son historique. Ne force pas le push.

Les fichiers `.gitkeep` conservent les dossiers vides dans Git. Les PDF et médias sont ignorés par défaut. Conserve les pièces privées hors du dépôt.

# Objections clients · v1.1 bêta

Obtiens un premier document qui te permet de vérifier les avis, puis un diagnostic qui relie les freins aux preuves et aux actions. L’exemple de souris n’est pas le rapport de ta boutique.

## Tester dans Claude

La v1.1 est en test sur la branche principale du dépôt. Pour la tester sans modifier ton installation stable, ouvre une nouvelle conversation et fournis les instructions de [SKILL.md](SKILL.md) à partir du premier titre. Le ZIP v1.0 n’inclut pas ce changement. Vérifie séparément les permissions de navigation et de création de fichiers.

> Utilise Objections clients sur [URL publique de ma fiche produit]. Cherche les avis peu visibles et montre-moi la collecte à vérifier.

- **Dès la collecte** : vérifie le document « Collecte V1 » avant de répondre. Dans claude.ai, cherche l’artefact affiché si la fonction est disponible. Dans Claude Code, ouvre le fichier `objections-collecte-v1.html` indiqué dans ton espace de travail. Vérifie que tu as autorisé l’écriture dans le dossier de ton choix ; le ZIP seul n’accorde aucun droit.
- **Pour corriger** : précise les lignes à retirer. Vérifie le nouveau document V2 et son total.
- **Pour analyser** : réponds « Je confirme V1 » ou indique le numéro actuel. Ouvre le second document, par exemple `objections-diagnostic-v1.html`. Garde la collecte à côté pour vérifier les repères. Une correction n’est pas une confirmation.

Si tu ne reçois que du code HTML, la création n’est pas confirmée. Enregistre le document entier dans un fichier `.html` en texte brut et ouvre-le localement. Le skill ne peut ni activer ni garantir le panneau natif. Sans navigation, colle des messages anonymisés (repère, produit, canal, texte). Ne transmets pas de coordonnées, de commandes identifiables ou de données sensibles. Vérifie les sources et les faits commerciaux avant utilisation.

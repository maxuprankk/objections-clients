# Objections clients · UpRank · v1.1 bêta

**Version de test, non validée.** Cette branche demande un document HTML dès la collecte, puis un diagnostic après confirmation. Elle n’est pas la version stable et ne contient pas de ZIP d’installation validé.

[Consignes Claude](SKILL.md) · [Instructions ChatGPT](CHATGPT.md) · [Cas de démonstration](DEMO.md) · [Version stable v1.0, sortie en tableaux](https://github.com/maxuprankk/objections-clients/releases/tag/v1.0)

## Tester avec Claude Code

Ouvre une nouvelle conversation dans un dossier de test vide. Utilise le message suivant sans installer ni remplacer un skill existant :

> Lis intégralement https://raw.githubusercontent.com/maxuprankk/objections-clients/v1.1-beta/SKILL.md et applique cette version uniquement pour cette conversation, sans utiliser la v1.0. Si tu ne peux pas lire le fichier, signale-le et arrête-toi. Je t’autorise à créer les fichiers de résultat uniquement dans ce dossier de test, sans écraser de fichier. Demande-moi le lien du produit ou mes avis anonymisés.

Tu peux aussi ouvrir [SKILL.md](SKILL.md) et coller le contenu à partir du premier titre si l’accès web est indisponible. Commence par un exemple fictif, sans données sensibles.

1. Donne une fiche publique lisible ou des messages anonymisés. Vérifie que la collecte V1 s’ouvre et que son contenu correspond aux messages.
2. Si tu retires un avis, vérifie le retrait, le total corrigé et la nouvelle demande de confirmation.
3. Réponds « Je confirme V1 » en adaptant le numéro. Vérifie le diagnostic, les citations du premier tour, les fréquences et les sources avant d’utiliser les recommandations.

## Limites connues

Les simulations ont montré des écarts : le modèle peut annoncer un fichier inexistant, omettre un doublon ou mal attribuer une objection. Seul un fichier réellement ouvrable ou un artefact visible vaut preuve de création. Un bloc de texte ou de code n’est pas une installation. Le panneau de claude.ai et la création de fichiers dans Claude Code sont des capacités différentes. Aucun des deux parcours n’est certifié pour cette bêta.

La démonstration M185 est un exemple manuel autonome. Elle n’est pas le résultat de cette bêta. Ne publie aucune donnée client identifiable dans le dépôt ou dans un ticket.

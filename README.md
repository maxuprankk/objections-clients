# Objections clients · UpRank

**Mise à jour v1.1 bêta — deux documents HTML au lieu des tableaux du chat.** Les instructions de ce dépôt demandent maintenant une collecte à vérifier dès le premier échange, puis un diagnostic après ta confirmation. Le diagnostic présente les problèmes et les preuves avant les recommandations.

**Déjà installé ?** La mise à jour de GitHub ne modifie pas ton installation locale. Pour tester la v1.1, charge le [SKILL.md actuel](SKILL.md) depuis ce dépôt. Le ZIP de la dernière version stable contient toujours la v1.0. La création automatique des fichiers reste en test.

[Guide Claude](GUIDE.md) · [Instructions ChatGPT](CHATGPT.md) · [Cas de démonstration](DEMO.md) · [Version stable v1.0, sortie en tableaux](https://github.com/maxuprankk/objections-clients/releases/tag/v1.0)

## Tester avec Claude Code

Ouvre une nouvelle conversation dans un dossier de test vide. Utilise le message suivant sans installer ni remplacer un skill existant :

> Consulte https://github.com/maxuprankk/objections-clients et lis le fichier SKILL.md à la racine de la branche principale main. Applique cette version uniquement dans cette conversation, pas le ZIP v1.0 ni une ancienne copie locale. Si tu ne peux pas lire le fichier, dis-le et arrête-toi. Je t’autorise à créer les fichiers de résultat dans ce dossier de test, sans écraser de fichier. Demande-moi le lien de mon produit ou mes avis anonymisés.

Tu peux aussi ouvrir [SKILL.md](SKILL.md) et coller le contenu à partir du premier titre si l’accès web est indisponible. Commence par un exemple fictif, sans données sensibles.

1. Donne une fiche publique lisible ou des messages anonymisés. Vérifie que la collecte V1 s’ouvre et que son contenu correspond aux messages.
2. Si tu retires un avis, vérifie le retrait, le total corrigé et la nouvelle demande de confirmation.
3. Réponds « Je confirme V1 » en adaptant le numéro. Vérifie le diagnostic, les citations du premier tour, les fréquences et les sources avant d’utiliser les recommandations.

## Limites connues

Les simulations ont montré des écarts : le modèle peut annoncer un fichier inexistant, omettre un doublon ou mal attribuer une objection. Seul un fichier réellement ouvrable ou un artefact visible vaut preuve de création. Un bloc de texte ou de code n’est pas une installation. Le panneau de claude.ai et la création de fichiers dans Claude Code sont des capacités différentes. Aucun des deux parcours n’est certifié pour cette bêta.

La démonstration M185 est un exemple manuel autonome. Elle n’est pas le résultat de cette bêta. Ne publie aucune donnée client identifiable dans le dépôt ou dans un ticket.

LEZACHH — SITE + ADMINISTRATION (sans serveur, Cloudflare Pages)

1) Envoie tout le contenu du dossier sur Cloudflare Pages (aucun PHP requis).
2) Administration : https://ton-site/admin/ -> mot de passe obligatoire. Sans le mot de passe, personne ne peut entrer, même avec le lien.
3) Modifier produits, prix, annonces, photo : fais tes changements dans l'admin, clique « Publier » -> un fichier site-data.json est téléchargé.
4) Remplace data/site-data.json par ce fichier et redéploie : tous les visiteurs voient les changements.
5) Changer le mot de passe : ouvre admin/mot-de-passe.html, copie le résultat dans admin/config.js, redéploie, puis supprime mot-de-passe.html.
Note : 5 essais ratés = blocage 5 minutes dans ce navigateur.

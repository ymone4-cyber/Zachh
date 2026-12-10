# Mise à jour du site LeZachh

Cette archive correspond au site `lezachh-01` et contient ses pages, scripts et médias. Le déploiement est configuré comme un Worker Cloudflare à ressources statiques ; aucun build n’est nécessaire.

## Publier

Depuis ce dossier, dans le compte Cloudflare qui possède le Worker `lezachh-01` :

```powershell
npx wrangler deploy
```

La configuration cible le Worker `lezachh-01` sur `workers.dev`. Wrangler doit être authentifié au bon compte Cloudflare avant le déploiement.

## Fichiers

- `index.html`, `styles.css`, `app.js`, `site-enhancements.js` et `motion-design.js` : site public et interactions.
- `assets/` : portraits et images des contenus.
- `data/site-data.json` : données de la boutique et annonces.
- `admin/` : interface d’administration du site.

`.assetsignore` évite de publier les fichiers de configuration et de documentation comme des ressources du site.

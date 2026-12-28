# C'était quand ?

La dernière fois que c'était fait, et ton rythme. En ligne : https://cetait-quand.tiroirdeshabitudes.com/ (GitHub Pages, branche `main`, racine). Une fusion sur `main` publie l'appli.

- `index.html`, `style.css`, `dessins.js` (vignettes), `appli.js` (l'appli), `compte.js` (compte, groupes, synchro, rappels), `sw.js` (hors réseau, texte des notifications). Pas d'étape de construction.
- **À chaque nouvelle version** : changer `VERSION` dans `appli.js` et le numéro de `CACHE` dans `sw.js`, sinon les téléphones gardent l'ancienne.
- Sans compte, tout est dans le `localStorage` (clé `cetaitQuand.v1`). Avec un compte, la liste est aussi dans Supabase, projet commun aux applis du Tiroir des Habitudes.
- `supabase/schema.sql` : tables et fonctions `cq_*`. Les tables ne s'ouvrent à personne directement, tout passe par les fonctions, qui vérifient les droits. `supabase/tache.sql` : envoi des rappels toutes les 15 minutes. `supabase/functions/cetait-quand-rappels` : fonction déployée sans vérification du JWT.
- L'adresse de l'appli doit figurer dans les « Redirect URLs » de Supabase Auth. Le modèle d'e-mail commun est dans le dépôt de Séances.
- La page de présentation (`applis/cetait-quand/`) et la redirection depuis l'ancienne adresse sont dans le dépôt `tiroir-des-habitudes`.

# Éditeur vidéo Rowads : version centrale

Ce dépôt sert uniquement de point de distribution pour l'éditeur vidéo d'Esteban (fork d'OpenCut) utilisé dans Extra.
Chaque projet vidéo, à l'ouverture, lit `latest.json` ; si la version annoncée est plus récente que la sienne, il charge
le JS et le CSS de `versions/<version>/` (empreintes sha256 vérifiées), sinon il garde sa propre copie.

- `latest.json` : `{version, js, css, jsSha256, cssSha256, off}`. `"off": true` coupe la version centrale : tous les projets reviennent à leur copie.
- `versions/<version>/app.js.gz`, `versions/<version>/app.css.gz` : le build, gzippé.

Aucune donnée client ici : les rushs, timelines et sauvegardes restent dans Extra. Publication : script `build/publier_central.py` du skill `video-project-esteban`.

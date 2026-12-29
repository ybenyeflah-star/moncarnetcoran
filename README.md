# Mon Carnet Coran — V23 — Planning automatique (GitHub Pages)

Application de suivi de mémorisation du Coran. Interface mobile avec 5 onglets fixes : Accueil, Apprendre, Réviser, Sourates, Journal. Les outils secondaires (lexique, astuces, signes de lecture, sauvegardes) sont accessibles depuis le bouton en haut à droite.

## Nouveau — Ma séance du jour
- Accueil et onglet Réviser : planning calculé à partir du statut des sourates et des séances datées de ton journal.
- À corriger : tous les jours ; à renforcer : tous les 3 jours ; maîtrisée : tous les 7 jours. Une erreur non résolue est plus prioritaire.
- Passages récemment mémorisés : J+1, J+3, J+7, J+14 et J+30. Les passages non récités restent dus ; les nouvelles dates sont recalculées selon les séances enregistrées.
- Récite sur Tarteel puis clique sur « Réciter » pour noter des trous, des hésitations ou une récitation fluide. Ton bilan est ajouté au journal. Une notation partielle ne valide pas toute la sourate.
- L'objectif de révision en versets est calculé à partir du hifdh acquis, ou ajustable dans les réglages. Le lundi est consacré au cours, le vendredi à la consolidation et le dimanche au test.
- Option de départ personnalisée pour Yasmin : ajoute les sourates 74 à 114 comme apprises à renforcer, sans modifier les statuts déjà renseignés comme appris ; Al-Muzzammil est proposée si aucune autre sourate n’est en cours.
- Pas de connexion directe à Tarteel : les résultats sont notés manuellement. Les anciennes sauvegardes restent importables.

## Publication
1. Crée un dépôt public GitHub, par exemple `mon-carnet-coran`.
2. Charge **les fichiers extraits de ce dossier directement à la racine du dépôt** (pas le fichier ZIP).
3. Va dans Settings → Pages → Build and deployment → Deploy from a branch → `main`, `/(root)` → Save.
4. Ouvre `https://TON-PSEUDO.github.io/mon-carnet-coran/`.

## Données personnelles
Le dépôt ne contient aucune séance ou sauvegarde personnelle. Les données sont conservées localement dans le navigateur de chaque personne. Pour migrer depuis Netlify ou une ancienne adresse, exporter une sauvegarde JSON dans Paramètres sur l'ancien site, puis l'importer sur le nouveau.

## Mises à jour
Remplace les fichiers du dépôt avec ceux de la nouvelle version. Ne change pas l'adresse ni l'origine du site si tu souhaites conserver les données locales existantes.

## À savoir
La police Google Fonts utilise une ressource externe; si elle n'est pas disponible, l'interface utilise une police système moderne. L'application fonctionne aussi sans ces polices.

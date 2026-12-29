# Mon Carnet Coran — V24 (GitHub Pages)

Carnet personnel de hifdh, pensé pour compléter le cours de Coran du lundi et les récitations sur Tarteel. Interface responsive avec quatre onglets : Accueil, Programme, Sourates et Journal.

## Fonctionnement
- Accueil : indicateurs des sourates apprises, pourcentage sur 114 sourates, état des cinq statuts, régularité, versets mémorisés et progression des 30 juz’.
- Programme : semaine du mardi au lundi. Ajouter les consignes de Salima (apprentissage, révision, correction), la sourate et le passage. Choisir un jour, ou « Répartir automatiquement ». Les passages longs peuvent être divisés en plusieurs portions ; les consignes sont conservées et modifiables. Les notes générales par semaine sont facultatives.
- Les révisions personnelles sont recalculées depuis les statuts et le journal : À corriger tous les jours ; À renforcer tous les 3 jours ; Maîtrisée tous les 7 jours. Les nouveaux passages sont proposés à J+1, J+3, J+7, J+14 et J+30. Les tâches dues non effectuées restent à revoir. Une révision personnelle entièrement couverte par les consignes de Salima n’est pas proposée deux fois.
- Les jours suivants proposent une prévision indicative (simulation jusqu’à 14 jours, sans modifier les données). Le planning réel se recalcule après chaque séance enregistrée.
- La quantité quotidienne évolue avec les versets acquis, et peut être réglée. Un passage entier peut dépasser la quantité cible ; le reste reste disponible.
- La saisie rapide permet de noter apprentissage ou récitation et, si nécessaire, les hésitations ou erreurs. Le journal et la progression se mettent à jour ensemble.
- Depuis Accueil → Commencer ma séance guidée, le carnet propose le passage à travailler, une méthode adaptée à son statut (apprentissage, révision récente, correction, entretien), puis ouvre la saisie du résultat. Les consignes de Salima restent prioritaires.
- Répétitions : depuis la séance ou le menu, modifier les objectifs de répétition pour les versets, les enchaînements et les tests. Les valeurs sont des repères, pas des obligations. Les réglages sont conservés dans le navigateur et dans les sauvegardes JSON.
- Les outils secondaires (lexique, astuces, signes de lecture, paramètres, sauvegardes) restent dans le menu. Les données existantes ne sont pas supprimées.
- La progression par versets/juz’ compte les sourates déclarées apprises et les passages appris explicitement enregistrés dans le journal. Elle ne comptabilise pas de passages non renseignés.
- Pas de synchronisation automatique avec Tarteel : les résultats sont renseignés après chaque récitation.

## Publication et mise à jour
1. Avant mise à jour, exporter une sauvegarde JSON dans Paramètres.
2. Sur le dépôt GitHub Pages existant, remplacer **les fichiers extraits à la racine du dépôt** (ne pas charger le ZIP en tant que tel).
3. Dans Settings → Pages → Build and deployment, conserver la branche et le répertoire déjà configurés (habituellement main, /(root)).
4. Rouvrir l’adresse existante. Le cache hors ligne se met à jour. Si besoin, recharger la page.

## Données
Le code ne contient pas de séances personnelles. Les données sont conservées dans le navigateur, avec la même clé de stockage que la V23. Les sauvegardes V23 et précédentes restent importables, les nouvelles sauvegardes incluent aussi les consignes de Salima. Si tu changes de site ou d'appareil, exporte le JSON, puis importe-le sur le nouveau site. Une option facultative permet de renseigner les acquis de Yasmin (Juz ‘Amma + Al-Mursalat à Al-Muddaththir), sans écraser ses statuts déjà renseignés comme acquis.

La police Google Fonts est facultative ; l’application reste utilisable hors ligne avec une police système.

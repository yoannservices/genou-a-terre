# Grand Prix moto – Genou à Terre

Ancien nom : Moto GP. Grand Prix moto dans le navigateur.

Simulation de MotoGP dans le navigateur (Three.js r186 via `assets/three-compat.js`). Même structure qu'Apex GP, moto et pilote repris de `route-des-cols`. Équipes et pilotes fictifs, 8 circuits inspirés de vrais circuits (Mugello, Assen, Phillip Island, Jerez, Le Mans, Sachsenring, Silverstone, COTA : tracés approchés, pas des relevés).

## Lancer

Lancer : depuis `web/`, `npx --yes http-server . -p 5180 -c-1 -o`, puis http://localhost:5180/loisirs/moto-gp-genou-a-terre/ (configuration `site` de `web/.claude/launch.json`).

Raccourci de test : `index.html#race,mugello` (modes `race|tt|practice|champ`, météo `rain|cloud|dynamic`, `night`, `rolling`, circuit `mugello|assen|phillip|jerez|lemans|sachsen|silverstone|cota`).

## Pilotage

Un seul mode : aides forcées, la moto ne peut pas tomber. L'inclinaison vient de l'accélération latérale (`lean = atan(a_lat / g)`), la chute arrive quand le pneu avant dépasse son pic d'adhérence trop longtemps. Le HUD affiche l'angle actuel, la silhouette de la moto, et les angles max à gauche et à droite (tour en cours, record de la session).

Touches : Z gaz, S frein, Q/D pencher, Espace frein arrière, E/F rapports, X stand, C caméra, V derrière, R replacer, Échap pause.

## Tests (Node, sans rendu)

`node test/tracks-check.js` · `node test/steady.js` (virage stabilisé par vitesse et niveau) · `node test/solo.js [circuit] [tours] [niveau]` · `node test/race-check.js [circuit] [tours] [niveau]`. Les tests chargent Three depuis `../formule-1-point-de-corde/vendor/three.min.js`.

## Freinage, virage et pilote

- Freinage très fort (`PH.brakeG` 4,2 et `BRAKE_GRIP` 1,7 : ~2,6 à 3 G en ligne droite, `node test/brake-straight.js`), la part d'adhérence réservée au freinage diminue quand on braque ; le braquage au freinage reste calé sur l'ancienne référence (`brakeLoad`). IA : même perf que le joueur (même `perf`, plus de `crashK`), allure plafonnée à la limite de la voiture (`driver.js`), freinage de référence `BOT.brake`/`BOT.bg` aligné. Freiner réduit le braquage utilisable (`A.steerGrip`, cercle de friction) : plein frein + plein braquage à 280 km/h ne tourne que doucement, et plus la moto ralentit plus le braquage revient. Le pneu avant perd de l'adhérence latérale en freinant et le lacet est plus amorti : plus de toupie au freinage (`node test/brake-turn.js`).
- IA : même règle de braquage, freinage de référence plus fort (`BOT.brake`), évitement des contacts (voir apex-gp), visée courte quand elle est sortie de la piste.
- Pilote : buste redressé et bassin reculé au freinage, couché sur le réservoir à l'accélération, bassin vers l'intérieur (hang-off), épaules et tête suivent le guidon, poses lissées (`carModel.js`).

## Fiche technique

Résumé de ce que fait le code, tenu à jour à chaque modification : le lire suffit pour vérifier une information sans relire tout le jeu.

- **Code** : copie d'apex-gp (scripts `globalThis.AGP`), physique moto dans `src/`.
- **Moto** : `assets/models/ducati-v4r.glb` chargé dans `src/carModel.js` ; les autres pièces restent procédurales.
- **Caméras (C, `src/camera.js`)** : `chase`, `cockpit` (inclinée de −0,2 rad vers le bas), `tcam`, `tv`.
- **DA** (2026-12-02, passe 2) : signalétique de mur des stands, sobre. Fond noir mat, blanc, accent désaturé unique (`#b89b5e`). Titre d'écran sur plaque blanche (`h1.plate`), actions en Oswald (grotesque condensée), affiche du circuit au trait fin sur papier, sans vibreurs ni tuiles. HUD allégé, aide des touches au-dessus de la tour et du compteur (8 premières secondes). Ancienne DA (2026-12-01) : panneautage de bord de piste, tuiles fluo sur rails. Menus = grands panneaux noirs, lettres fluo amovibles sur rails (`tiles()` dans `src/menus.js`) ; choix du circuit = affiches de Grand Prix en 3 couleurs (contour du tracé calculé par `A.Track`) ; HUD = plaque de numéro, tableau de chiffres de panneau, tours en plaques blanches (`src/hud.js`). Polices : Oswald et Archivo (Google Fonts). Fichiers : `css/style.css`, `src/menus.js`, `src/hud.js`, `index.html` (attributs `data-hk-skip="map pause"`, `data-hk-menu=".menu"`, sans `data-menu`). Réglages qualité : écrits dans `Q` de `assets/quality.js` puis `save()`. Ouvrir chaque écran à la console : `MGP.Menus.main()` (accueil), `MGP.Menus.setup('race')` (course, ou `'tt'`, `'practice'`), `MGP.Menus.champ()`, `MGP.Menus.settings()`, `MGP.Menus.records()`, `MGP.Menus.controls()`, `MGP.Menus.pause()` (pause, bouton « Retour en piste »), `MGP.Menus.summary('Qualifications', 'Test', ['Ligne'], [['Menu', () => MGP.App.quit()]])` (écran de résultat simple). Course sans menu : `index.html#race,mugello`.


## Interface (2026-12-11)
Thème sombre et calme : vert nuit, sauge, Cormorant Garamond + Manrope, sans plaques blanches.

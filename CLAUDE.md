# Commandant EGM au MO/RO

Jeu pédagogique de maintien de l'ordre pour la gendarmerie mobile. **Un seul fichier HTML autonome** (`index.html`, environ 380 Ko, dont deux photos en base64 ; nom de livraison à l'utilisateur : « Commandant EGM au MO-RO.html ») : HTML, CSS et un seul `<script>` dont tout le code est enfermé dans un bloc `{ ... }` (rien n'est global).

## Règles de travail

- Réponses **courtes, en français**, sans récapituler les étapes.
- **Ne jamais lire le fichier entier.** Chercher avec `grep`, Python ou `sed` ciblés, puis faire des remplacements exacts.
- Après chaque modification :
  1. extraire le script et vérifier la syntaxe : `python3 -c "import re;s=open('index.html',encoding='utf-8').read();open('/tmp/x.js','w').write('\n'.join(re.findall(r'<script>(.*?)</script>',s,re.S)))" && node --check /tmp/x.js`
  2. tester avec Playwright **seulement si nécessaire** (animation, géométrie).
- Pour tester de l'intérieur, faire une **copie de test** : insérer `window.__ev=c=>eval(c);` juste avant le `}` final du script, puis `page.evaluate("c=>window.__ev(c)", "...")`. Ne jamais livrer cette copie.
- Faire un commit git après chaque modification validée.
- **Mettre toujours en ligne** après chaque modification testée (push sur `main`), sans redemander l'accord : consigne permanente de l'utilisateur. Vérifier ensuite que le site sert bien le nouveau fichier.
- Après chaque modification, **terminer toujours le message par le numéro de version et le lien vers le jeu** : https://test77000-cpu.github.io/CDU-place/. Version actuelle du jeu : **2.8** ; à chaque modification, ajouter 0.1 et mettre à jour ce numéro ici, ainsi que le numéro et la date affichés sous le cadre d'accueil (`#ver` dans `index.html`).

## Publication (hors Claude Code)

Le jeu vit aussi dans deux artefacts claude.ai, mis à jour depuis une conversation Claude (pas depuis Claude Code) :
- artefact du jeu : slug `4ed0d356-d652-4b86-ae6b-73bed2b7dda3`, fichier `index.html` ;
- menu « Choix de l'exercice » : slug `484b3822-cf41-4796-b52c-1992e45502e9`, fichier `jeux/mo.html` (mode patch ; **ne toucher à aucun autre fichier du menu**).
Les deux fichiers doivent rester identiques (même sha256) à `index.html` de ce dépôt.

## Vocabulaire et présentation

- Ne jamais écrire le mot « gaz » à l'écran : dire **« lacrymogène »** (seule exception, demandée par l'utilisateur : « gaz lacrymogène » dans l'écran « Placer le lacrymogène » du tutoriel) ou **« tir de lacrymogène »**.
- Les croix noires sont les **black blocks** (« fauteurs de troubles » dans le code).
- Toutes les fenêtres `.sheet` ont un rebord bleu épais `#1d3a8a`.
- Au-dessus du plan, **seulement trois boutons alignés** : « ← Revenir au choix de mission EGM », « Voir le tutoriel », « Place suivante → » (« Quartier suivant » en MOD 2). Ni titre, ni score, ni bandeau d'étape.
- « Valider les positions finales » n'apparaît qu'au 2e temps (`stepBar`). Après « Non, j'ajuste », le même bouton devient « Passer au 2ème temps ». Les consignes de tir et d'itinéraire s'affichent sous le plan (`#log`).
- Bilan : erreurs séparées par une ligne vide.
- L'écran d'accueil (`#mis`, « Choisissez votre mission ») doit rester lisible sur téléphone (gros caractères).
- À l'écran, dire **« s'entraîner »** et non « jouer », **« simulateur »** et non « jeu ».

## Intro

- `#intro` : 7 secondes, au chargement de la page seulement, bouton « Passer l'intro » (ou Échap). Trois plans (`#in-a` fourgons, `#in-b` commandement, `#in-c` titre), entièrement en CSS.
- Les deux photos sont en base64 sur des lignes très longues : toujours couper l'affichage (`cut -c1-200`).

## Structure du jeu

- Écran de départ : seule la fenêtre `#mis`. Variable `MOD` : **1 = Disperser une place**, **2 = Protéger les pompiers**.
- Pions : `P2, P3, PI, GA, P4` (`BASE`), séparables en groupes `X-1` / `X-2` (`base(id)` donne le peloton).
- Étape 1 déploiement, étape 2 positions finales, puis cinématique en boucle (2× plus lente) jusqu'à « Place suivante » (MOD 1) ou « Quartier suivant » (MOD 2).

### Missions

- Pelotons (`missFor()`) : `proteger` = **Défendre un site**, `barrer` = **Défendre une intersection**, `couvrir`, `interpeller` ; en MOD 2 en plus `escorter` = **Escorter**.
- Les clés `disperser` et `appuyer` existent encore dans `MISSIONS` mais ne sont plus proposées.
- Groupe appui (GA), fenêtre `#ga` : **Tir de dispersion**, **Tir d'interdiction 1, 2, 3**. En MOD 1, le **tir de dispersion n'est possible qu'au 2e temps** (fenêtre `#disp2`, proposée d'emblée au passage au 2e temps, avant `#fini` ; sinon en touchant le GA) ; au 1er temps, aucun tir sur la foule (`T1`, `offCrowd`) et le GA peut être validé sans tir. L'ordre des tirs est l'ordre de placement sur le plan (`t.seq`, « TIR N° k »), salves espacées (`GI=900`). Le tir de dispersion du MOD 1 (`.dsp`) est plus grand, cerclé, étiqueté et jamais estompé au 2e temps ; pendant la cinématique il redevient un nuage normal pour laisser voir la foule et les croix noires. Nuages : bouffées blanc cassé qui grandissent, grenade et flash.

### MOD 1 : Disperser une place

- 4 vraies places (Bastille, République, Lille Grand'Place, Bordeaux Victoire) en ordre aléatoire, formes réelles approchées.
- **Deux temps**, rappelés au joueur à chaque étape (`TPS`, `t1Show`, `askPrep`, premier écran du tutoriel) :
  - **T1** : défendre les intersections pour que la foule ne se disperse pas dans toutes les directions ;
  - **T2** : disperser la foule dans la rue de dégagement.
- Fermeture des rues (`crowdFlow`) : un pion en position finale ferme sa rue, **sauf « Défendre un site »** (il défend le site, pas l'intersection). Le lacrymogène d'interdiction ferme aussi une rue.
- **Barre rouge** de « Défendre une intersection » : perpendiculaire à la rue, d'un bord à l'autre. `barSt` (rue la plus proche, à 45 m ou moins, dès le débouché sur la place) sert à la fois au dessin, à la fermeture (`crowdFlow`) et au bilan : **une rue barrée à l'écran est toujours fermée**.
- Tir sur la foule placé avant un tir d'interdiction : les manifestants passent par les rues fermées seulement par le lacrymogène. Phrase du bilan imposée : « Le lacrymogène a été tiré sur la foule avant les tirs d'interdiction : les manifestants sont donc passés par les rues non défendues (par des gendarmes ou du lacrymogène) ».
- La foule ne bouge qu'au premier lacrymogène qui l'atteint (`crowdStart`).
- **Repousser** (`pushEx`) : un peloton qui défendait une intersection et finit dans la rue de dégagement, ou à son débouché, repousse les manifestants.
- **Jonction** (`joinList`) : un peloton qui défendait une intersection et rejoint un autre peloton en position finale garde sa rue fermée.
- **Cinématique des pions qui repoussent** (`animCrowd`, `pushAt`) :
  1. le tir de dispersion pousse environ un tiers des manifestants dans la rue, les autres se resserrent sur la place ;
  2. les pions longent le bord de la place **sans jamais se doubler** (ordre angulaire `phi`) ;
  3. ils se mettent **en ligne au milieu de la place** (jonction) ;
  4. ils repoussent ensemble ceux qui restent, puis entrent **en file** dans la rue, le plus loin en tête, chacun derrière le précédent ;
  5. **aucun croisement** de pions.
- **Véhicules** : ils ne suivent que lorsque tous les pions sont entrés dans la rue de dégagement, toujours derrière le dernier pion. Les pions sont toujours derrière les manifestants. S'ils n'ont pas la place de tenir en file dans la rue de dégagement, ils s'y mettent **deux côte à côte** (`duo`, véhicules réduits par `VK`) ; ceux qui n'ont toujours pas de place restent dans la rue d'arrivée. Si **toute** la colonne part dans la rue de dégagement, le pion en couverture (ou en barrage) à hauteur du dernier véhicule le suit et reste derrière lui (`o.suit`).
- **Black blocks** : seuls le PI ou un groupe du PI en « Interpeller » peuvent les interpeller. Sinon ils restent sur la place et agressent les pions qui y sont restés. Une fois la foule partie : place vide s'ils sont interpellés, sinon il ne reste que leurs croix noires. Le mot « Attroupement » (`#attr`) disparaît avec les derniers manifestants. **Aucune croix rouge** de blessés (les blessés sont dits dans le bilan).

### MOD 2 : Protéger les pompiers

- 4 quartiers (Minguettes, Villeneuve, Grande Borne, Castellane) avec bâti, voies extérieures et intérieures, rues de contournement.
- Voiture en feu au centre. Le camion FPT est au milieu de la colonne. Il ne part que si un pion « Défendre un site » est près de la voiture, ou si un peloton (hors GA) est en « Escorter » (ou a touché le camion alors qu'il était sélectionné).
- Trois bandes de casseurs cachées, décelées à 90 m ; une bande non décelée attaque.
- Pour chaque pion : mission, puis conduite à tenir (repousser / revenir), puis itinéraire dessiné, puis départ (immédiat / top départ).

## Fonctions clés

`genTown`, `drawTown`, `drawMission`, `drawGas`, `gzShow`, `flow`, `openSheet`, `crowdFlow`, `joinList`, `pushEx`, `evalPlan` (MOD 1), `grpFate` / `evalPlan2` / `anim2` (MOD 2), `animCrowd`, `crowdStart`, `startLevel`, `tutoShow` (tableau `TUTO`), `t1Show`, `askPrep`. Le barème est dans le `<details>` « Comment gagner des points ».

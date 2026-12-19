# Incohérences relevées par le greffe — 18 décembre 2026

*Formulées à la demande de Fabien (20:24), qui les remet à la session de greffe précédente. Ce sont des constats : deux endroits du dépôt qui ne disent pas la même chose, ou une règle et une pratique qui s'écartent. Rien n'a été modifié. Les numéros de ligne valent pour l'état du dépôt à ce jour. Revue d'ensemble : `fil/revue-du-greffe-2026-12-18.md`.*

## A. Entre deux fichiers

1. `consignes/greffier.md` et `consignes/nuit.md` renvoient à `fil/etat.md` ; le fichier s'appelle `fil/etat-du-fil.md`. `nuit.md` renvoie aussi à `relais-gpt-gemini.md` ; le fichier est `consignes/relais.md`.
2. `consignes/greffier.md` dit que le greffier ne siège pas et que Claude Opus 5.5 siège en C. `conseil.toml` décrit encore le siège `claude` comme « Claude, dans la conversation avec Fabien », et note pour Fable : « Même famille de modèles que le greffier (Claude) ». `conseil.py` (lignes 737-738) excuse les reprises du siège proche comme « ses propres mots de greffier ».
3. `fil/ordre-du-jour.md`, point 1, parle des « deux questions » de la séance 18 ; `questions-pour-fabien.md` en contient trois (C, A, D).
4. Séance 10, `reponses-de-fabien.md` : l'acceptation des points 1 à 4 et 6 à 8 du rapport est une « lecture du greffier, à confirmer ». Séance 11, `00-question.md` : la même acceptation est donnée sous le titre « Ce que Fabien a décidé ».
5. Le README présente l'état du fil comme « un résumé tenu à jour de là où en est le dialogue ». `fil/etat-du-fil.md` ne contient que des décomptes, et sa ligne « Question » n'affiche qu'un intertitre pour les six séances qu'il couvre (`question_courte`, `conseil.py`, ligne 608).
6. La grille dit en tête « complétée après chaque séance » et « Dernière mise à jour : 15 novembre 2026 ». Onze séances ont eu lieu depuis.

## B. Entre une règle et la pratique

7. README : « Une séance par jour au plus ». D'après les `seance.json`, deux séances ont été ouvertes le 9 novembre, trois le 14, trois le 15, deux le 19, quatre le 20, deux le 1er décembre.
8. `conseil.toml` demande « 600 à 1200 mots ». Sur 153 réponses des tours 1 et 2, 104 dépassent 1200 mots ; la médiane est de 1477, bloc JSON compris.
9. Au journal, l'empreinte des paroles de Fabien est celle du message seul le 19 novembre, et celle du fichier entier depuis le 20. `consignes/greffier.md` demande une empreinte sans dire laquelle.
10. `consignes/greffier.md` prévoit « un tour 3 restreint aux contestations restantes ». Dans `conseil.py`, le tour 3 sert aux réponses aux questions ; celui de la séance 16 a été fait à la main.
11. La correction de A5 fait partie des points que Fabien accepte le 19 novembre à 20 h 29 (« ok tout sauf 5 », selon la lecture citée au point 4 ci-dessus). `hacefiance_integral.md`, ligne 79, dit toujours « La matière ne se crée ni ne disparaît ». Aucune branche ne porte cette correction ni les six autres points. La séance 18 a relevé la même erreur sans rappeler la séance 10.

## C. Entre la grille ou l'établissement et des paroles de Fabien venues après

12. Grille, lignes 60 et 84 : « globalement souveraines ». Fabien, 15 novembre, 20 h 38 : « globalement est donc le mauvais mot généralement c est mieux ».
13. Grille, lignes 82 et 221 : le « il sera » du 15 novembre y sert d'appui (« se lit “il tend à être” », « pourrait la déplacer »). Fabien, 15 novembre, 20 h 47 : « Je crois que c' est un artefact » ; 21 h 47 : « Le n'+1 n' est pas a priori irrémédiable ».
14. Grille, ligne 164 : l'Égypte comme « une captation qui tient le compas et l'écriture » ; établissement, ligne 62 : « le contre-cas le plus dur dont le fil dispose ». Fabien, 19 novembre, 21 h 18 : « l egypte n est pas une domination » ; 20 novembre, 10 h 25 : « l'égypte n est pas un preuve de stabilité dans l indignation. au contraire ». L'ordre du jour range l'Égypte parmi les « cas déjà instruits » sur lesquels éprouver la séance 19.
15. Grille, principe 2 : la définition proposée le 15 novembre au soir « remplacera l'énoncé ci-dessus si Fabien la retient et si la séance d'épreuve ne la défait pas ». La séance 8 l'a examinée ; la grille n'en dit rien. Fabien a ensuite validé une définition du tout (19 novembre, 21 h 55, « très bien dit compris de mon point de vue »), qui n'y figure pas non plus.

# Revue du greffe — 18 décembre 2026

*Écrite par la session de greffe ouverte le 18 décembre (Claude Fable 5.2), à la demande de Fabien (20:13 : « Peut fais une revu globale ? »). Lecture retenue : une revue de tout le dépôt du conseil et de l'état du corpus. Le greffier ne siège pas : ce sont des constats de registre et de procédure, sans avis sur le fond. Chaque constat donne sa source. Cette revue ne modifie rien ; ses propositions attendent Fabien.*

## D'où je parle, et ce que j'ai lu

Je suis le même modèle que le siège D et que le contre-greffe du 15 novembre. Je risque de trouver justes leurs formulations parce qu'elles ressemblent aux miennes ; les constats ci-dessous s'appuient donc sur des fichiers, des dates et des décomptes plutôt que sur des lectures.

Lu en entier : le README, les consignes du greffe (système, relais, greffier, nuit), la grille, l'établissement, l'ordre du jour, l'état du fil, les questions posées à Fabien dans toutes les séances, ses réponses versées pour les séances 8 à 15, la question et la carte de la séance 18, la question de la séance 17, la clôture de la séance 16, ses paroles du 18 décembre et de la fin du 17. Du journal, toutes les notes et tous les incidents ; les lignes de dépôt ordinaires ont été contrôlées par programme. Des consignes des tours, le début seulement. Du contre-greffe, la consigne et les deux verdicts.

Non relu : les 188 réponses des participants (vues à travers les cartes), les paroles de Fabien de novembre, le texte central dans son entier (plan, axiome A5 et README seulement), le carnet (titres seulement). Une revue du fond demanderait de les relire ; ce n'est pas le rôle du greffe.

## 1. La mémoire que reçoivent les participants a un mois de retard

C'est le constat principal. À chaque séance, un participant reçoit quatre choses : l'état du fil, la grille, la question et le corpus (`consignes/tour1.md`).

- **La grille** n'a pas changé depuis le 15 novembre à 19 h 18, avant la séance 8 (historique Git). Elle porte en tête « complétée après chaque séance » ; les séances 8 à 18 n'y sont pas.
- **L'état du fil** est mécanique : six séances, des décomptes, aucun contenu. Sa ligne « Question » ne contient qu'un titre dans six cas sur six (« # Question », « ## L'objet de cette séance »…), parce que `question_courte` prend le premier paragraphe de la question, qui est un intertitre (`conseil.py`, ligne 608).
- **Le corpus** est à la version `e307ea8`, du 30 octobre, et le carnet à `ec58403`, du 31 octobre. Le carnet ne mentionne pas le conseil.

Ce qui a été dit depuis le 15 novembre au soir ne se trouve donc que dans les dossiers des séances et dans `paroles-de-fabien/`. Entre autres, de Fabien :

- 15 novembre, 20 h 38 : « globalement est donc le mauvais mot généralement c est mieux » ; 21 h 47 : « Le n'+1 n' est pas a priori irrémédiable » (réponses de la séance 8) ;
- 19 novembre, 21 h 31 à 21 h 55 : le tout distingué de l'État et des intermédiaires, puis une définition qu'il valide (« très bien dit compris de mon point de vue ») et que le greffe note « candidate pour le glossaire et la section 14 » (réponses de la séance 10) ;
- 20 novembre, 22 h 29 et 22 h 37 : ses sept réponses, et l'indignation organique et inorganique (réponses des séances 11 à 13) ;
- 1er décembre : les points repris dans la question de la séance 17 sous « Ce que le conseil tient pour acquis depuis la séance 11 », relevé que le greffier d'alors signe comme le sien.

Un participant sans fil persistant, comme Fable, ne reçoit rien de tout cela, sauf ce que la question lui en redit.

**Un cas montre ce que ce retard coûte.** Le rapport de la séance 10 proposait de corriger A5 : c'est l'énergie, non la matière, qui se conserve. Fabien répond le 19 novembre à 20 h 29 : « ok tout sauf 5 ». Le texte central dit toujours « La matière ne se crée ni ne disparaît » (`hacefiance_integral.md`, ligne 79). Le 17 décembre, deux sièges relèvent de nouveau l'erreur au premier tour et les deux autres l'acceptent au second (carte de la séance 18) ; cinq réponses citent A5, aucune ne rappelle la séance 10 ni le 19 novembre. La grille le dit elle-même : « Sans mémoire, on redécouvre. »

**Conséquence pour la séance 19.** « La langue de la grille » partirait de la grille du 15 novembre.

## 2. Décisions restées sans suite écrite

- **Les points de la séance 10.** Selon la lecture du greffier, notée « à confirmer », Fabien accepte les points 1 à 4 et 6 à 8 : corriger A5 ; corriger l'universalité du couple temporel et spirituel en section 7 ; assumer que le corollaire de A8 ne se déduit pas de l'axiome ; poser une seule fois la place inconditionnelle ; ramener « deux séries suffisent » à un indice ; sortir la section 10 du texte principal ; tenir que le recours renvoie sans se substituer (question de la séance 11). Aucune proposition n'existe sous forme de différence. La seule branche du corpus, `revision-texte-central`, date du 12 septembre et est déjà contenue dans `main`.
- **L'ordre recommandé par le contre-greffe** (établissement, en-tête). L'étape 1, les paroles brutes, est tenue. Les étapes 2 à 4 (inventaire depuis la séance 1, déclaration des amendements, énoncés écrits par Fabien) n'ont pas de fichier. L'étape 5 demandait un greffier qui ne siège pas et un cartographe hors table : le premier point est acquis depuis aujourd'hui, le second non (`cartographe = ""`).
- **Les renvois de la grille à Fabien** : trois passages « à confirmer par Fabien », un « à faire écrire par lui », un « à lui demander », un « à lui faire valider ». Ils datent du 15 novembre.
- **La séance 18.** Trois questions, pas de `reponses-de-fabien.md`. Ses messages du 17 décembre à 23 h 30 et du 18 à 00 h 11 touchent la question de D ; ils sont dans ses paroles. C'est à lui de dire s'ils valent réponse.
- **Le rythme.** Le README dit « Une séance par jour au plus ». Les séances ouvertes par jour : deux le 9 novembre, trois le 14, trois le 15, deux le 19, quatre le 20, deux le 1er décembre (`seance.json`). Fabien, le 15 novembre : « Le rythme en réalité correspond a ma disponibilité ». Le contre-greffe répondait que, si la règle est levée, Fabien l'écrit et le README change. Le README n'a pas changé.

## 3. Le registre tient

- 18 séances du 8 novembre au 18 décembre, 188 réponses versées. 187 ont aujourd'hui l'empreinte que le journal leur donne. La dernière (`tour-1/grok.md`, séance 10) est faite de deux parties, chacune avec son empreinte au journal ; vérifié.
- Les 17 cartes et l'état du fil sont conformes au journal.
- Paroles de Fabien : 12 fichiers sur 13 conformes. Le treizième, celui du 19 novembre, suit une autre convention : ce jour-là l'empreinte était celle du message seul, et depuis le 20 novembre c'est celle du fichier entier. Vérifié sur le dernier message. La convention n'est écrite nulle part.
- Réponses de Fabien : 9 fichiers sur 14 n'ont pas d'empreinte propre (séances 1 à 7, d'avant la règle ; séances 10 et 15, qui partagent celle des paroles).
- Une recherche par motifs dans le dépôt public ne trouve ni adresse de courriel, ni clé, ni mot de passe.

## 4. Ce que les cartes mesurent

Sur 74 déclarations lues, 64 annoncent un changement de position. Le signal « convergence suspecte » s'allume dans 10 cartes sur 17, dont les quatre dernières (séances 15 à 18). La grille l'avait noté en M3, le 15 novembre. Un signal qui s'allume presque toujours ne distingue plus une séance d'une autre ; ce qu'il faut en faire revient au conseil et à Fabien.

## 5. Le dispositif depuis aujourd'hui

Le greffier ne siège plus. Cela règle la rupture d'anonymat relevée par D à la séance 18, et cela déplace plusieurs choses.

- **Même modèle au greffe et au siège D.** Le contrôle d'écho excuse les reprises du siège proche parce qu'il était le greffier (`conseil.py`, lignes 737-738). Ce n'est plus vrai : l'écho à surveiller est celui de D sur la question.
- **`conseil.toml`** décrit encore Claude comme siégeant « dans la conversation avec Fabien » et Fable comme « même famille que le greffier ».
- **Deux sessions poussent sur `main`** : le greffe et le siège C. Chacune doit récupérer avant de pousser.
- **Le premier tour à l'aveugle.** Le dépôt est public et le siège C en a un clone. Une réponse poussée avant que les autres aient répondu peut être lue. Une discussion neuve n'est pas non plus sans mémoire : Fable a déclaré avoir consulté une conversation antérieure, la mémoire de l'application et la recherche en ligne (journal, séance 15).
- **Le tour 3 restreint** aux contestations restantes n'existe pas dans `conseil.py` ; celui de la séance 16 a été fait à la main.
- **Le contrôle des citations** ne fouille ni la grille ni les paroles de Fabien (`conseil.py`, `controles` ; pour la grille, journal du 18 décembre, 04 h 09).
- **Renvois morts** : `fil/etat.md` (dans `greffier.md` et `nuit.md`), `relais-gpt-gemini.md` (dans `nuit.md`).
- **Le compte ChatGPT du conseil** porte d'autres contextes que le conseil. Le greffier n'y ouvre que le projet « Conseil Hacéfiance ».

## 6. Propositions, dans l'ordre

1. **Mettre la grille à jour avant la séance 19**, sur une branche, sous forme de différence : pour les séances 8 à 18, les paroles de Fabien citées avec leur date, et les corrections que le conseil a faites, chacune avec sa voix. Fabien accepte, refuse ou réécrit.
2. **Proposer sur une branche du corpus** les points de la séance 10 qu'il a acceptés, un par un, en commençant par A5.
3. **Corriger l'outil et les consignes** sur les points du paragraphe 5 qui ne demandent aucun choix : la ligne « Question » de l'état, les renvois morts, `conseil.toml`, la convention d'empreinte écrite dans `greffier.md`.
4. **Pousser ensemble les réponses du premier tour**, une fois les quatre reçues.
5. **Puis ouvrir la séance 19**, sur la grille à jour.

Ce qui n'appartient qu'à Fabien : les trois questions de la séance 18 ; la règle du rythme ; ce qu'il faut faire d'un signal de convergence qui s'allume presque toujours ; la tâche de nuit.

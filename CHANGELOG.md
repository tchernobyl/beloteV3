# Journal des versions — Belote Contrée

Chaque génération a un numéro. La version actuelle est affichée en haut à droite de l'app.

## v2.0.0 — Architecture clean & algo robot abstrait (version actuelle)
Refonte de fond, sans casser le jeu local (toujours jouable immédiatement).
- **Algorithme de robot entièrement abstrait** : nouveau contrat `RobotAlgorithm`
  (`decideBid`, `decideCard`, `shouldContre`, `shouldSurcontre`) qui ne voit qu'un
  `RobotContext` en lecture seule (coups légaux, demandeur, atouts joués/restants/non
  vus, enchères, pli…). Chaque robot pointe vers une `AlgoSpec` (JSON) résolue par un
  **registre** (`SpecAlgorithm` par défaut, algos custom enregistrables). Les robots
  **contrent et surcontrent** désormais selon des seuils paramétrés par la spec.
- **Couche application (clean / hexagonale)** : nouveau paquet `packages/application`
  avec **ports** (interfaces : UserRepository, TeamRepository, RobotRepository,
  GameRepository, IdGenerator, Clock…), **use cases** (createRobot, createTeam,
  joinTeam, listTeamsRanked, searchPlayers, saveGame, getGameForUser, listGames),
  un **TableService** portant les invariants (pas deux salles, pas deux robots du
  même proprio en adversaires), un **GameSession** d'orchestration réutilisable, et
  des **adapters mémoire** interchangeables avec Mongo.
- **Réutilisable par tout front JS/TS** : une démo (`packages/application/demo`) joue
  une partie complète **sans serveur ni base** — même couche pour le web et le futur mobile.
- Le cœur `belote-core` reste **pur** (aucun framework). Le serveur Express et le front
  React deviennent de simples consommateurs.

## v0.6.0 — Algo en JSON, équipes, règles métier
- Correction du bug du capot (250 au preneur, plus à l'adverse).
- Algo des robots décrit en JSON (AlgoSpec) ; équipes (créer/rejoindre/classement) ;
  règles robots (pas deux tables, pas adversaires entre robots du même joueur,
  hors‑ligne, représentant) ; recherche de joueurs ; visibilité des parties.

## v0.5.0 — Popup, tri, sens de jeu, flux d'annonces
- Popup du preneur ; cumul après chaque pli ; tri des mains (atout devant) ;
  sens du jeu configurable ; flux des annonces coloré par équipe.

## v0.4.0 — Scores temps réel & identité d'équipe
- Tableau de bord par équipe ; identicons façon GitHub ; écran récap de fin de
  partie ; édition des robots.

## v0.3.0 — Affichage du jeu
- Ramassage du pli en deux temps ; panneau « pli précédent » ; badges et icônes ;
  contrôles de lecture (pause, vitesses, délais).

## v0.2.0 — Fixtures & correction base
- Fixtures (comptes, robots, partie de démo) ; correction du `.env` non lu (dotenv).

## v0.1.0 — Première version
- Monorepo complet : moteur partagé, backend Node + MongoDB + WebSocket, front React,
  documentation API.

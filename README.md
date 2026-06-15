# Belote Contrée — plateforme full‑stack

Monorepo unique : **moteur partagé** (TypeScript) + **backend Node/MongoDB** + **frontend React**.
Login, paramètres, création de robots, jeu (local et en ligne), console de logs des robots, rejeu des parties.

## Structure

```
belote/
├─ packages/core/   Moteur partagé : règles abstraites, conventions d'enchères,
│                   scoring (carte + récompense), cerveau des robots, GameEngine
├─ server/          Express + Mongoose + Socket.IO + JWT (REST + temps réel)
├─ web/             React + Vite (UI : auth, settings, robots, lobby, jeu, rejeu)
├─ docs/API.md      Documentation REST + WebSocket
└─ docker-compose.yml   MongoDB 7
```

Le paquet `packages/core` est consommé **à l'identique** par le front et le back
(npm workspaces, alias `belote-core`). C'est lui qui contient toutes les règles —
modifiables au même endroit (variantes coinche/annonce futures ; ici : **contrée**).

## Démarrage

Pré‑requis : Node 18+, et MongoDB (via Docker ou local).

```bash
# 1. dépendances (workspaces)
npm install

# 2. base de données
docker compose up -d mongo        # ou: npm run mongo
#    (sinon, MongoDB local sur mongodb://127.0.0.1:27017/belote)

# 3. variables d'env (optionnel — des défauts existent)
cp server/.env.example server/.env
cp web/.env.example web/.env

# 4. lancer back + front ensemble
npm run dev
#   → API + WebSocket : http://localhost:4000
#   → Front           : http://localhost:5173
```

Lancer séparément : `npm run dev:server` / `npm run dev:web`.
Build de prod du front : `npm run build:web`. Typecheck complet : `npm run typecheck`.

## Ce qui fonctionne

- **Auth** (inscription/connexion JWT), **paramètres** (temps de réponse 1 s, temps max 10 s, manches par défaut), **CRUD robots** (agressivité / concentration / vélocité + convention).
- **Entraînement local** : robots‑contre‑robots (observer) ou vous + 3 robots. **L'algorithme du robot tourne dans le navigateur** (pas de websocket), toutes les cartes visibles, **console de logs** style devtools (filtrable, masquable), réglage de vitesse, **sauvegarde du rejeu**.
- **Moteur de partie complet** : distribution, enchères (convention détaillée : ouverture forte/faible, réponses partenaire +10/Valet/9/As, « tout court » sans couleur si < 2 atouts, réflexion ×2 sur main très forte), jeu des 8 plis, belote, capot, contre/surcontre, scoring avec arrondi (≥5 → haut), **course de manche à 1500/2000** et **machine à états des labels** (1 / 2 / 4 manches, petit/grand label). Vérifié de bout en bout par simulation (`npm --workspace belote-core run demo`).
- **Tables en ligne** : créer publique/privée, lister, rejoindre joueur/observateur, inviter par nom, ajouter ses robots aux sièges, démarrer ; synchro temps réel ; reprise de place si un joueur se déconnecte ; les observateurs voient toutes les cartes.
- **Rejeu** : navigation donne par donne et coup par coup à partir du JSON complet sauvegardé.
- **Couche récompense** (profil, distincte du score belote, **désactivée en local**) : base 100 + (monScore−adverse) + cible de manche + bonus de partie + dedans/capot/contrée/surcontrée.

## Hypothèses prises (faute de précisions, faciles à changer)

Ces points étaient ambigus dans la spec ; des valeurs raisonnables ont été posées **dans `packages/core` pour être modifiées à un seul endroit** :

1. **Barème de la donne** (`rules/ContreeRules.ts → scoreManche`) : contrat réussi = points réalisés (arrondis) + prime ; capot non déclaré = 250 ; belote +20 ; dix de der +10 ; échec = tout à l'adverse + valeur du contrat ; contre ×320 / surcontre ×640.
2. **Manche = course cumulative** à 1500 (ou 2000 en label) sur plusieurs **donnes**.
3. **Labels** (`engine/GameEngine.ts → resolvePartieOrNextManche`) : 2 manches → 1‑1 = grand label 2000 ; 4 manches → 3‑1 = petit label 1500 (puis 4‑1 gagne, ou 3‑2 → grand label 2000), 2‑2 = grand label 2000.

## Limites connues (honnêteté)

- **MongoDB non testé en live ici** (pas de Mongo/Docker dans l'environnement de build) : le serveur démarre, gère l'absence de Mongo proprement, et le typecheck passe — mais valide le flux complet une fois Mongo lancé.
- Le **multijoueur en ligne** est le chemin le moins éprouvé (logique correcte et typée, à durcir en conditions réelles).
- En ligne, les robots sont pilotés par le **serveur** (autorité). On pourra les déplacer côté client du propriétaire du siège plus tard, comme en local.
- Enchères competitives des robots minimales (ouverture/réponse/passe) ; le contre humain est géré côté UI.
```

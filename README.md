# 🇬🇧 Full-Stack Technical Exercise: "RoomBook"

- **Total time: 60 minutes**
- **Language and frameworks: TypeScript/React + GoLang / Python (Django) / TypeScript**

## The scenario

Our office has a few meeting rooms and people keep double-booking them. You have been
asked to **plan and start building** a small internal web app where employees can:

1. See the list of meeting rooms
2. See the bookings for a room
3. Book a room for a time slot, **with no overlap with an existing booking**
4. *(Nice to have)* Cancel a booking

You will not finish a production app in an hour, there is no expectation to do so. We want to see
**how you think, how you decide, and how you start**.

## What's provided

- `seed/rooms.json`: a starting list of rooms
- `seed/bookings.json`: a few existing bookings (times are UTC, ISO 8601)

Use the seed files however you like: in memory, as a DB seed, or as test fixtures.
You do **not** need authentication, deployment, or styling. Plain HTML / ready made component library is fine.

Examples: [DaisyUI](https://daisyui.com/), [Mantine](https://mantine.dev/), [shadcn/ui](https://ui.shadcn.com/)

## Part 1: Plan (about 15 min)

Create a file `DECISIONS.md` in your project root and fill in the template below.
Keep it short: bullet points are enough. We care about the *why* more than the *what*.

```markdown
# DECISIONS

## Stack
| Layer      | Choice | Why (1–2 lines) | Alternative I considered |
|------------|--------|-----------------|--------------------------|
| Backend    |        |                 |                          |
| Frontend   |        |                 |                          |
| Storage    |        |                 |                          |
| Testing    |        |                 |                          |
| Tooling    |        |                 |                          | (package manager, linter, monorepo or not…)

## Architecture
- A sketch (list or a ASCII) of the main parts and how they talk to each other.
- Project / folder structure.

## Data model
- Entities, fields, types.

## API contract
- Endpoints (method, path, request, response, error cases).

## Trade-offs and what I'd do with more time
- What did I deliberately skip? What would change at 10,000 users?
```


## Part 2: Scaffold and code (about 40 min)

Start building the project: **Order of priority**, so if you run out of time, stop wherever you are:

1. **Project scaffold**: backend and frontend start and run (one command each is fine)
2. **Backend**:
   -> Which endpoints are needed, what method (ref API contract)
3. **At least one automated test** of the overlap rule to avoid double booking
4. **Frontend**:
   - Shows the rooms
   - A form to create a booking which shows the error if the slot is taken
5. *(Bonus)* Cancel a booking, input validation, a Dockerfile or docker-compose, CI config etc.

## What we look at

- Clear, justified technical decisions, including knowing the trade-offs
- A sensible structure that someone else could pick up
- Correct business logic (think about edge cases around time slots)
- Code that is readable and tested where it matters
- How you prioritise when time is short
- How you communicate: think out loud to let us follow your thought process

Good luck, and feel free to ask questions at any time !

---



# 🇫🇷 Exercice technique Full-Stack : « RoomBook »

- **Durée totale : 60 minutes**
- **Langages et frameworks : TypeScript/React + GoLang / Python (Django) / TypeScript**

## Le contexte

Nos bureaux disposent de quelques salles de réunion, et les doubles réservations sont fréquentes.
On vous demande de **concevoir et commencer à développer** une petite application web interne
permettant aux collaborateurs de :

1. Consulter la liste des salles de réunion
2. Consulter les réservations d'une salle
3. Réserver une salle sur un créneau, **sans chevauchement avec une réservation existante**
4. *(Optionnel)* Annuler une réservation

Vous ne terminerez pas une application prête pour la production en une heure, et ce n'est pas ce qui est attendu.
Nous voulons voir **comment vous réfléchissez, comment vous prenez vos décisions et comment vous démarrez**.

## Ce qui est fourni

- `seed/rooms.json` : une liste initiale de salles
- `seed/bookings.json` : quelques réservations existantes (horaires en UTC, au format ISO 8601)

Utilisez ces fichiers comme vous le souhaitez : en mémoire, pour initialiser une base de données, ou comme données de test.
Vous n'avez **pas** besoin de gérer l'authentification, le déploiement ou le style. Du HTML simple ou une bibliothèque de composants prête à l'emploi suffit.

Exemples : [DaisyUI](https://daisyui.com/), [Mantine](https://mantine.dev/), [shadcn/ui](https://ui.shadcn.com/)

## Partie 1 : Conception (environ 15 min)

Créez un fichier `DECISIONS.md` à la racine de votre projet et complétez le modèle ci-dessous.
Restez concis : des listes à puces suffisent. Le *pourquoi* nous intéresse davantage que le *quoi*.

```markdown
# DÉCISIONS

## Stack
| Couche     | Choix | Pourquoi (1–2 lignes) | Alternative envisagée |
|------------|-------|-----------------------|-----------------------|
| Backend    |       |                       |                       |
| Frontend   |       |                       |                       |
| Stockage   |       |                       |                       |
| Tests      |       |                       |                       |
| Outillage  |       |                       |                       | (gestionnaire de paquets, linter, monorepo ou non…)

## Architecture
- Un schéma (liste ou ASCII) des principaux composants et de la façon dont ils communiquent.
- Structure du projet / des dossiers.

## Modèle de données
- Entités, champs, types.

## Contrat d'API
- Endpoints (méthode, chemin, requête, réponse, cas d'erreur).

## Compromis et ce que je ferais avec plus de temps
- Qu'ai-je volontairement laissé de côté ? Qu'est-ce qui changerait avec 10 000 utilisateurs ?
```


## Partie 2 : Mise en place et code (environ 40 min)

Commencez à construire le projet, **par ordre de priorité**. Si vous manquez de temps, arrêtez-vous là où vous en êtes :

1. **Structure du projet** : le backend et le frontend démarrent et fonctionnent (une commande pour chacun suffit)
2. **Backend** :
   -> Quels endpoints sont nécessaires, avec quelle méthode (voir le contrat d'API)
3. **Au moins un test automatisé** de la règle de chevauchement, pour éviter les doubles réservations
4. **Frontend** :
   - Affiche les salles
   - Un formulaire de réservation qui affiche l'erreur si le créneau est déjà pris
5. *(Bonus)* Annulation d'une réservation, validation des saisies, Dockerfile ou docker-compose, configuration CI, etc.

## Ce que nous évaluons

- Des décisions techniques claires et justifiées, avec conscience des compromis
- Une structure cohérente, qu'une autre personne pourrait reprendre
- Une logique métier correcte (pensez aux cas limites liés aux créneaux horaires)
- Un code lisible et testé là où c'est important
- Votre façon de prioriser quand le temps est compté
- Votre communication : réfléchissez à voix haute pour que nous puissions suivre votre raisonnement

Bonne chance, et n'hésitez pas à poser des questions à tout moment !

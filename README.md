# Full-Stack Technical Exercise: "RoomBook"

**Total time: 60 minutes**
**Language and frameworks: TypeScript/React + GoLang / Python (Django) / TypeScript**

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

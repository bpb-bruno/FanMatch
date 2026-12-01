# FanMatch — Entity modelling and access rules

A dating app for people who support the same football club. Built on a no-code
platform and documented here as a product and entity-modelling study.

[Português](README.md)

> **Screenshots use fictional data.** Profiles, names and photos were replaced
> with placeholders. No real user data is published in this repository.

## The hypothesis

Dating apps filter by distance, age and interests. None of them filter by the one
signal that structures social life in Brazil: which club you support.

FanMatch tests whether club identity is a strong enough affinity signal to carry
a matching experience on its own — and whether users want that filter, or just
want to know that the other person understands football.

<p align="center">
  <img src="screenshots/01.png" alt="FanMatch welcome screen" width="23%">
  <img src="screenshots/02.png" alt="Login screen with email and Google sign-in" width="23%">
  <img src="screenshots/03.png" alt="Discovery profile with the Fora do gol and Golaço buttons" width="23%">
  <img src="screenshots/07.png" alt="Club selection during onboarding" width="23%">
</p>
<p align="center"><sub>App entry, authentication, discovery and club selection</sub></p>

## What the app does

- **Seven-step onboarding** — account, age, club, gender, interest, relationship goal, photos and lifestyle profile, all required before the feed unlocks
- **Discovery scope choice** — the user decides whether to appear only to people who support the same club, or to be visible to other clubs as well
- **Club-scoped discovery** — inside the same-club scope, the candidate pool is limited to that club
- **"Golaço"** — a one-way like on a profile
- **Reciprocal match** — two crossing likes create a match and open the match modal
- **Match-gated chat** — a conversation cannot exist without a match; the new-message modal only lists matches and states "Selecione um de seus matchs para iniciar a conversa"
- **Matchs screen** — groups Golaços received, Matches and Conversations with counts, so the user sees their own funnel
- **Social feed** — timeline, following, likes and saved posts, each post tied to a club
- **Empty state** — when the candidate pool is exhausted, the app says so explicitly instead of showing a blank screen

## Data model

The app is, structurally, a graph of people, affinities and permissions.

```mermaid
erDiagram
    CLUB ||--o{ USER : "supported by"
    USER ||--o{ PHOTO : "has"
    USER ||--o{ POST : "publishes"
    CLUB ||--o{ POST : "contextualises"
    USER ||--o{ LIKE : "sends"
    LIKE }o--|| MATCH : "creates when reciprocal"
    MATCH ||--|| CONVERSATION : "unlocks"
    CONVERSATION ||--o{ MESSAGE : "contains"
```

Full entities and fields: [`docs/data-model.md`](docs/data-model.md)
Equivalent logic in code, as an illustration: [`docs/equivalent-logic.md`](docs/equivalent-logic.md)

<p align="center">
  <img src="fluxo_geral/all_screens.png" alt="Navigation map with every screen in the app" width="32%">
  <img src="fluxo_geral/screens_1.png" alt="Detail of the onboarding flow" width="32%">
  <img src="fluxo_geral/screens_2.png" alt="Detail of the discovery and match flow" width="32%">
</p>
<p align="center"><sub>Full screen graph and details of the two main flows</sub></p>

## Business rules

| Rule | Where it appears | Effect on data |
| --- | --- | --- |
| Discovery scope is a user choice | Onboarding and settings | `discovery_scope` = `same_club` or `all_clubs`; changes which users enter each pool |
| Candidates filtered by club | Discovery feed | In `same_club` scope only profiles sharing `club_id` are shown |
| Like is one-way | "Golaço!" button | Creates a `LIKE` record |
| Match requires reciprocity | "Deu Match!" modal | Two crossing likes create a `MATCH` |
| Chat blocked without match | New-message modal | A `CONVERSATION` only exists from a `MATCH`; the modal lists matches only |
| Pool exhausted | Empty state | End of the candidate set, communicated |
| Onboarding mandatory | 7 sequential screens | Complete profile before the feed |

The scope preference and the match gate are separate decisions on purpose. Scope
decides **who you can see**; the match gate decides **who you can talk to**. Mixing
the two would let a scope change silently open a chat.

## Screens

Over twenty screens, in four groups:

- **Onboarding** — welcome, login, sign-up, age, club, gender, interest, relationship goal, photos, final profile
- **Discovery and match** — profile view, like action, match modal, exhausted pool
- **Social** — home feed, clubs, explore, browse members
- **Account** — matchs, chat, profile, edit profile, settings, location, payments, delete account

<p align="center">
  <img src="cadastro/01.png" alt="Sign-up step: email, password and date of birth" width="19%">
  <img src="cadastro/02.png" alt="Age step in onboarding" width="19%">
  <img src="cadastro/03.png" alt="Club selection step in onboarding" width="19%">
  <img src="cadastro/04.png" alt="Gender step in onboarding" width="19%">
  <img src="cadastro/05.png" alt="Relationship goal step in onboarding" width="19%">
</p>
<p align="center"><sub>Mandatory onboarding sequence before the feed unlocks</sub></p>

## How it was built

Built on **Adalo**, a no-code platform. There is no authored source code in this
project. The work documented here is product design and entity modelling:

- navigation architecture across the screen graph
- collection design and relationships between users, clubs, likes, matches, conversations and posts
- access rules deciding what each state allows: discovery scope per user, chat only after a match
- form design and required-field sequencing in onboarding

The app compiles through the platform. No code was written, exported or is
distributed here.

<p align="center">
  <img src="screenshots/04.png" alt="Public profile screen with habits and preferences" width="19%">
  <img src="screenshots/10.png" alt="Matchs screen with Golaços, Matches and Conversations" width="19%">
  <img src="screenshots/17.png" alt="New-message modal listing matches only" width="19%">
  <img src="screenshots/20.png" alt="Social feed with Timeline, Following, Likes and Saved tabs" width="19%">
  <img src="screenshots/21.png" alt="Account settings screen" width="19%">
</p>
<p align="center"><sub>Rules applied in the interface: profile, match funnel, restricted chat and feed</sub></p>

## Scope and limitations

- **No-code implementation.** No versioned code, no automated tests, no pipeline.
- **Not maintained.** Archived as a learning record.
- **No scale claim.** It ran as a prototype, not as a production service.
- **Match logic is a single equality on club.** No ranking, scoring or recommendation model.
- **No blocking or reporting.** The model cannot express "never show me this person again".
- **No moderation layer.** A social product without moderation is incomplete by design.
- **No privacy or compliance work.** No consent flow, no retention policy, no deletion audit.
- **Platform dependency.** The app depends entirely on Adalo's runtime, plan limits and pricing.

## What this project demonstrates

Entity modelling with cardinalities and access rules, funnel design including
terminal states, and product thinking in a domain with real graph structure —
the same skills used in data modelling and contract design.

It does not demonstrate engineering, scale, operations or governance.

## Author

Bruno P. Brito

# Cosplay Build Tracker

Een webapp waarin je een cosplay opdeelt in onderdelen en per onderdeel **materialen, printtijd, kosten en voortgangsfoto's** bijhoudt.

> Project voor de focuskaart **Creativiteit** (HBO-ICT, Windesheim).
> Doel: creatiever worden in het ontwerpen van app-oplossingen door eerst ideeën en ontwerppatronen te verkennen, en pas daarna te gaan bouwen.

![Status](https://img.shields.io/badge/status-in%20ontwerp-orange)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)

---

## Waarom deze app?

Ik maak zelf cosplay props, zoals 3D-geprinte wapens. Op dit moment heb ik geen overzicht van hoeveel tijd en geld elk onderdeel kost. De Cosplay Build Tracker lost dat op: één plek per kostuum, met alle onderdelen, materialen en voortgang.

## Kernfeatures (versie 1)

- [ ] **Kostuums aanmaken**: naam, personage, deadline (bijvoorbeeld een con) en een sfeerfoto
- [ ] **Onderdelenboom**: een kostuum opdelen in onderdelen en subonderdelen (zwaard → kling, gevest, ...)
- [ ] **Materialen en kosten**: filament (gram), verf, foam en prijs per onderdeel; totalen tellen automatisch op naar het kostuum
- [ ] **Status per onderdeel**: idee → printen → schuren → verven → klaar
- [ ] **Voortgangsfeed**: foto's met een korte notitie, op datum

**Later misschien:** printtijdcalculator per printer, con-aftelklok.

## Ontwerppatronen

| Patroon | Rol | Waar in de app |
| --- | --- | --- |
| **Composite** | Hoofdpatroon | Kostuum → onderdeel → subonderdeel. Kosten en tijd tellen vanzelf op door de boom. |
| **State** | Tweede patroon | Status per onderdeel, met alleen geldige overgangen (via `useReducer`). |

Overwogen maar (nog) niet gekozen: Observer, Strategy, Factory Method. De volledige afweging staat in de [devlog](docs/devlog).

## Visuele stijl

Inspiratie: **OCTANE MOUNTAIN**, de interactieve albumsite voor *OCTANE* van Don Toliver (gemaakt door NorthGarden).

- Donkere interface met één felle accentkleur per kostuum
- Elk kostuum voelt als een eigen "wereld" met sfeerfoto en kleuren
- Voortgang als **explosietekening**: de prop uit elkaar getrokken, klare onderdelen schuiven terug op hun plek (gekozen uit de Crazy 8)

## Tech stack

- [React](https://react.dev/) (opzet volgt)
- Git + GitHub voor versiebeheer

## Lokaal draaien

_Volgt zodra het React-project is opgezet._

```bash
git clone https://github.com/<jouw-gebruikersnaam>/cosplay-build-tracker.git
cd cosplay-build-tracker
npm install
npm run dev
```

## Roadmap

- [x] Brainstorm app-ideeën en patronen
- [x] Kernfeatures en patroonkeuze vastleggen
- [ ] Crazy 8 uitvoeren met timer en schetsen fotograferen
- [ ] Wireframes van het kostuumoverzicht en de onderdelenboom
- [ ] React-project opzetten
- [ ] Donker thema en accentkleur per kostuum
- [ ] Composite-boom voor onderdelen bouwen
- [ ] State-machine voor de status per onderdeel
- [ ] Reflectie (stap 3)

## Devlogs

- Devlog #1 — Brainstorm
- Devlog #2 — Idee, inspiratie, patronen en Crazy 8

## Auteur

**Sam Siu** — HBO-ICT student, Windesheim

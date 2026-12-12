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

- [ ] **Homepage met totaaloverzicht**: alle cosplays in één oogopslag, met hoe ver ze zijn en welke klaar zijn
- [ ] **Kostuums aanmaken**: naam, personage, deadline (bijvoorbeeld een con) en een sfeerfoto
- [ ] **Onderdelenboom**: een kostuum opdelen in onderdelen en subonderdelen (zwaard → kling, gevest, ...)
- [ ] **3D-printlijst**: per onderdeel wat er geprint moet worden en hoe (bestand, filament, instellingen)
- [ ] **Status per onderdeel**: idee → printen → schuren → verven → klaar
- [ ] **Con-kalender**: cons, deadlines en fotoshoots, zodat je ziet wanneer wat af moet zijn

**Later misschien:** materialen en kosten per onderdeel, fotolijst, questlog met XP.

## Ontwerppatronen

| Patroon | Rol | Waar in de app |
| --- | --- | --- |
| **Composite** | Hoofdpatroon | Kostuum → onderdeel → subonderdeel. Kosten en tijd tellen vanzelf op door de boom. |
| **State** | Tweede patroon | Status per onderdeel, met alleen geldige overgangen. |

Overwogen maar (nog) niet gekozen: Observer, Strategy, Factory Method. De volledige afweging staat in de [devlog](docs/devlog).

## Visuele stijl

Inspiratie: **OCTANE MOUNTAIN**, de interactieve albumsite voor *OCTANE* van Don Toliver (gemaakt door NorthGarden).

- Donkere interface met één felle accentkleur per kostuum
- Elk kostuum voelt als een eigen "wereld" met sfeerfoto en kleuren

## Crazy 8

Uitdaging: *hoe houd ik overzicht over mijn cosplay builds, van eerste onderdeel tot de con?*

Gekozen ideeën: **totaaloverzicht (2)**, **3D-printlijst (3)** en **con-kalender (8)**, samengebracht op de homepage. Als cosplayer vind ik het lastig om bij te houden hoe ver een cosplay is en om deadlines te halen.

![Crazy 8 schetsen](docs/crazy8/crazy8.jpg)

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
- [x] Crazy 8 uitvoeren met timer en schetsen fotograferen
- [ ] Crazy 8 bespreken met klasgenoten
- [ ] Wireframes van de homepage, onderdelenboom en con-kalender
- [ ] React-project opzetten
- [ ] Donker thema en accentkleur per kostuum
- [ ] Composite-boom voor onderdelen bouwen
- [ ] State-machine voor de status per onderdeel
- [ ] Reflectie (stap 3)

## Devlogs

- Devlog #1 — Brainstorm
- Devlog #2 — Idee, inspiratie, patronen en Crazy 8
- Devlog #3 — Crazy 8 uitgevoerd

## Auteur

**Sam Siu** — HBO-ICT student, Windesheim

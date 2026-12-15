<div align="center">

![Fight Club VI](images/FightClub-banner.png)

# FIGHT CLUB VI

![Version](https://img.shields.io/badge/version-0.3.1%20beta-b77ff0?style=flat-square)
![GTA VI](https://img.shields.io/badge/GTA%20VI-1.0.2.1%20(Xbox%20build)-1a1a1a?style=flat-square)
![Runner](https://img.shields.io/badge/tested%20on-LARP%204.7%20%2B%20ViceHook-1a1a1a?style=flat-square)
![Single player](https://img.shields.io/badge/story%20mode-only-1a1a1a?style=flat-square)

> *Leonida has a fight scene. You just have to find it.*
>
> After 10 PM three spots come alive: the crowd shows up, the lights go on and the radio starts.
> Talk to Abel and walk in. **No menus. No trainer. Just you and the card.**

**[Download the latest release](../../releases/latest)**

</div>

---

<div align="center">

## WHAT'S IN 0.3.1

</div>

✣ **Three fight clubs:** *The Cage* inside a warehouse, the *B.A.M. Backyard* ring and *Under the Causeway* on the beach under the bridge. All three are on your map.  
✣ **A card every night:** three fights as a Rookie, up to six as you climb, closing with a main event. Once you're a Headliner it's the champion, for the belt.  
✣ **After Hours:** won the whole card and still want more? Abel runs up to three extra fights for half the purse.  
✣ **Fighters with a style:** Brawlers press, Boxers pick their shots, Scrappers are fast but can't take one. They gas out, catch their breath and go desperate when they're losing.  
✣ **Knockdowns:** drop a fresh fighter early and he goes down for the count, then gets back up. You still have to finish the job.  
✣ **Fists only:** pull a weapon on someone and it's knocked out of their hands.  
✣ **Shirts off:** your top comes off when you step in, and goes back on when you leave.  
✣ **Cinematic camera:** the walkout, a slow push across the ring before the bell and a slow motion knockout.  
✣ **A crowd that reacts:** they cheer the big shots and get bored when nobody's throwing.  
✣ **Game style prompts and texts:** Abel talks to you through the game's own prompts and texts you the card, your purse and the results.  
✣ **Seasons:** seven fight nights a season. Your career record and rank stay, your season record starts clean.  
✣ **Getting hurt:** take a beating and you fight bruised until you sleep, or pay Doc to patch you up.  
✣ **Getting paid:** purses come in cash. Nothing on you? It goes to your BuckMe at the end of the night.  
✣ **Club music:** the game's own VCRR and Dirty South Classics from the speaker and the cars parked around the ring.

---

<div align="center">

## THE CLUBS

| The Cage | B.A.M. Backyard | Under the Causeway |
| :---: | :---: | :---: |
| ![The Cage](images/the-cage.jpg) | ![B.A.M. Backyard](images/backyard.jpg) | ![Under the Causeway](images/causeway.jpg) |

![Fight Club pins on the map](images/map.png)

## FIGHT NIGHT

| | |
| :---: | :---: |
| ![A fight at the B.A.M. Backyard](images/fight-backyard.jpg) | ![A fight under the Causeway](images/fight-causeway.jpg) |
| ![Knockout at the Backyard](images/knockout.jpg) | ![Knockout under the Causeway](images/knockout-causeway.jpg) |

</div>

---

<div align="center">

## REQUIREMENTS

</div>

✣ GTA VI, Xbox Series build **1.0.2.1**, running on PC through **LARP** with **ViceHook** loaded  
✣ Tested on **LARP 4.7**. Fight Club does nothing on other builds.

---

<div align="center">

## INSTALLATION

</div>

> [!WARNING]
> Back up your saves first. Fight Club doesn't touch your save, but it's a beta.

1. **Close the game.**
2. Copy **`fight_club.dll`** into your LARP folder's `bin\mods\`.
3. Copy the **`FightClub`** folder into your LARP folder's `mods\`, so you end up with `mods\FightClub\settings.ini`.
4. Start the game and head to a Fight Club pin after 10 PM. Abel is waiting.

✣ **Update:** close the game and copy the new files over the old ones. Your record, settings and venues stay.  
✣ **Uninstall:** close the game and delete `bin\mods\fight_club.dll` and `mods\FightClub\`.

---

<div align="center">

## MUSIC

</div>

✣ Each club plays the game's own radio, **VCRR** and **Dirty South Classics**, from a speaker and the cars parked around the ring. It can take a few seconds after you arrive to find the station.

---

<div align="center">

## SETTINGS

</div>

Everything lives in `mods\FightClub\settings.ini`.

| Setting | What it does | Default |
| --- | --- | --- |
| `ui_scale` | Size of Fight Club's screens (0.3 to 1.5) | `0.6` |
| `fights_per_night` | Fights on a card (0 = by your rank, 3 to 6) | `0` |
| `crowd_size` | People around the ring (0 = by the venue) | `0` |
| `commentary` | Abel talks during the night | `1` |
| `fight_cam` / `ko_cam` | Cinematic intro and slow motion knockout | `1` |
| `hit_stop` | A split second freeze on heavy shots | `1` |
| `fighter_damage` | How hard fighters hit you (0 = by your rank) | `0` |
| `radio_stations` | The club's stations, by car radio number | `17, 5` |
| `radio_prop` | The speaker model at the venues | *PA speaker* |
| `sfx_volume` | The bell and the crowd | `1` |
| `prompt_key` / `prompt_key_2` | The keys shown on Fight Club's prompts (blank = from LARP's `bindings.ini`) | *blank* |

✣ **Make it yours:** `venues.txt`, `opponents_m.txt`, `opponents_f.txt` and `crowd.txt` are plain text. Add venues, fighters and crowd models without rebuilding anything. Each file explains its format at the top.

---

<div align="center">

## KNOWN ISSUES

</div>

✣ **Getting back up:** a fighter who beats the count pops straight up instead of playing a get up animation.  
✣ **The warehouse speaker:** it doesn't make a sound inside the warehouse, so the music there comes from the cars.  
✣ **The warehouse cage:** sometimes slow to load. Abel tells you they're still setting up.  
✣ **Other setups:** only tested on LARP 4.7.

---

<div align="center">

## FOUND A BUG?

Open an [issue](../../issues) and attach `logs\fight_club.log` from your LARP folder.  
It records every fight in detail, so it usually shows exactly what happened.

---

Made by **eyedeuh** (Veil Studios). Anton font: SIL Open Font License (`FightClub\ui\OFL-Anton.txt`).

Do not re-upload, redistribute, or reuse any part of this mod without permission.

Fight Club VI is a single player mod. It includes no game files and is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive.

**veil studios by eyedeuh**

</div>

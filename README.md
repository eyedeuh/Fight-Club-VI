<div align="center">

![Fight Club VI](images/FightClub-banner.png)

# FIGHT CLUB VI

![Release](https://img.shields.io/badge/release-v0.9.17%20beta-b77ff0?style=for-the-badge&labelColor=555555)
![License](https://img.shields.io/badge/license-all%20rights%20reserved-8a2be2?style=for-the-badge&labelColor=555555)
![Story mode](https://img.shields.io/badge/story%20mode-only-1b1b20?style=for-the-badge&labelColor=555555)

![GTA VI](https://img.shields.io/badge/GTA%20VI-1.0.2.1-1b1b20?style=for-the-badge&labelColor=555555)
![Vodka](https://img.shields.io/badge/runs%20on-Vodka-1b1b20?style=for-the-badge&labelColor=555555)
![LARP](https://img.shields.io/badge/runs%20on-LARP-1b1b20?style=for-the-badge&labelColor=555555)
![ViceHook](https://img.shields.io/badge/needs-ViceHook-1b1b20?style=for-the-badge&labelColor=555555)

> After 10 PM four spots come alive: the crowd shows up, the lights go on and the radio starts.
> Talk to Abel and walk in. **No menus. No trainer. Just you and the card.**

**[Download the latest release](../../releases/latest)**

<a href="https://youtu.be/xQdVZmiSxWg"><img src="images/trailer.webp" width="100%" alt="Watch the Fight Club VI trailer"></a>

**[Watch the trailer](https://youtu.be/xQdVZmiSxWg)**

</div>

---

<div align="center">

## WHAT'S NEW IN 0.9.17

</div>

### FIGHT NIGHT

✣ **A full house:** up to 58 people packed around every ring, in two rows, and the crowd actually sounds like one. `crowd_noise` sets how loud  
✣ **The real cage:** The Cage uses the game's own fighting cage, with its doors lined up. If your game won't load it, a chain link fence goes up instead  
✣ **Everybody walks in:** fighters come in from the doors or over the ropes at every club instead of showing up in the ring  
✣ **No more waiting on a black screen:** you get a look at the club and the crowd while Abel sets up  
✣ **The music plays every time:** the speaker and the cars are always told their station  

### FIGHTERS

✣ **No more fighters who only counter:** nobody counters everything anymore  
✣ **Mix it up:** swing without stopping and a good fighter reads it and counters. Set `read_spam = 0` if you don't want that  
✣ **They get better as you win:** the longer your streak, the tougher the next one. Lose and they ease off. `difficulty` goes from 0 (easy) to 2 (hard from the start)  
✣ **They don't tire out so fast:** they used to run out of gas early and hang back  
✣ **Fair knockouts:** a fighter with more than half his health left doesn't get counted out, so one throw or slam won't end it early  
✣ **Getting up looks right:** knocked down fighters get up with the game's own animations instead of snapping to their feet  

### CLEANER SCREEN

✣ **Less on screen:** no more countdown or giant KNOCKOUT and WINNER art. Abel says "Square up." and the bell rings  
✣ **His health is right next to him:** a slim bar with his name and record follows your opponent around the ring. Want it at the top of the screen? Set `health_on_him = 0`  
✣ **The game's own subtitles and messages** for Abel, the texts and the payouts  

### FIXES

✣ **The crowd stays:** it used to thin out as a fight started, and half of it left in After Hours  
✣ **Nobody jumps in:** sometimes a third guy joined the warm-up fights. He gets sent off now  
✣ **Quiet during missions:** Abel, the markers and the texts stay away while you're on a story mission  
✣ **Lighter loading:** the crowd comes in side by side instead of one at a time, and The Cage starts getting ready as you walk up  
✣ **Easier on your FPS:** if the crowd slows your game down, detail far in the distance drops a little, the way the game does it for its own big crowds. Nobody in the crowd leaves  
✣ **Get paid with Wardrobe Studio installed:** purses didn't pay out with both mods in  
✣ **The fist emoji is back:** the gloves pin no longer takes its place in your texts  

### IMPORTANT

✣ **Updating on Vodka:** close the game and copy everything in the zip over the old files. The mod is `FightClub.asi` now. The zip also has a tiny `fight_club.dll` that replaces the old one, so let it overwrite. Don't keep the old one or you'll have two Fight Clubs running  
✣ **Your record and settings stay**  
✣ **Too heavy for your PC?** Set `crowd_size = 27` in `mods\FightClub\settings.ini`  
✣ **LARP:** I play on Vodka, so this version hasn't been tested on LARP yet. If something's off there, let me know  

---

<div align="center">

## WHAT'S NEW IN 0.6

</div>

### NEW VENUE

✣ **The Rooftop:** a round ring on a helipad high over the city. The pin sits at the elevator down on the street  

### FOUR MAN

✣ **Four in the ring, last one standing:** you and three fighters, everyone against everyone. The winner takes the whole pot. It's offered next to Stay and Leave once you've had a fight  

### FIGHTERS

✣ **Records mean something:** a fighter's wins and losses decide how good he is. Idea from [Aries (ywsav)](https://github.com/ywsav), who makes Boom Bop Bam  
✣ **They come to you:** fighters throw more punches instead of waiting for you to swing first  
✣ **No more counter only fighters:** every fighter swings, blocks less and for shorter  
✣ **Styles that feel different:** Boxers and Scrappers each fight with their own move set  
✣ **Knockouts that count:** a fighter still down after 5 seconds on his first knockdown is out. On a second one, or when he's hurt, it's 3.5 seconds. The count waits until he's really on the ground  

### SMOOTHER

✣ **Venues load in lighter:** lights, props and the crowd come in one at a time instead of all at once  
✣ **The right station right away:** the speakers and the cars are told their station, so there's no more searching for it  
✣ **No more black screen:** the screen comes back if the night ends right before your next fight  
✣ **Big purses are safe:** if your wallet is full, Abel holds the rest and it goes to your BuckMe at the end of the night  
✣ **No strangers in the ring:** fighters from the undercard don't get left behind  

### THE CROWD

✣ **They film it:** when a fight heats up, people in the crowd pull out their phones and record  

### FITS THE GAME BETTER

✣ **The game's own messages and text sound**  
✣ **Abel texts at nightfall:** not every time you load in at night  
✣ **Pins clear at the club** and come back when you leave  
✣ **Works with Agii's Euphoria:** Agnar's latest Euphoria update leaves Fight Club's fighters alone. Big thanks to Agnar for the fix and the shout out  
✣ **Gloves pin on Vodka with other mods:** the gloves show even when another mod adds its own map pins

---

<div align="center">

## ALSO NEW SINCE 0.3.13

</div>

✣ **Back up quicker:** a healthy fighter starts getting up sooner after a knockdown  
✣ **Messages moved:** Fight Club's messages sit under your cash and bank, not on top of them  

---

<div align="center">

## WHAT'S NEW IN 0.3.13

</div>

✣ **Works with VISE again:** with VISE installed, Abel, the crowd and the fighters now show up (only cars and lights did)  

---

<div align="center">

## WHAT'S NEW IN 0.3.12

</div>

✣ **Paid like the game pays you:** purses and Doc's bills go through the game's own money system, so your cash and BuckMe update on screen right away, with a BuckMe banner when it's your account  
✣ **Runs on Vodka:** screens, prompts, texts and a purple gloves pin on the map, no texture replace needed  
✣ **Smarter fighters:** they use the game's own fight AI now. They block, counter and pick their moments instead of just swinging  
✣ **Slams don't win it for you:** two slams used to end a fight. Now they hurt, but you still have to finish the job  
✣ **Quicker knockdowns:** a hurt fighter stays down 4 seconds, not 8  
✣ **No more pop-ins:** fighters walk out on their feet instead of dropping in at the bell, and the Causeway main event gets its walkout too  
✣ **Smoother camera:** eases in and out of every shot and glides between fighters, with no swoop as the screen fades back in  
✣ **A louder crowd:** every landed hit keeps them up, and they face the ring  
✣ **Abel stays quiet during cutscenes:** his texts only show while you're playing  
✣ **Loading a save inside a ring** no longer starts a fight  
✣ **The cage spawns with VISE**  
✣ **Lighter on your frame rate** around the clubs  

---

<div align="center">

## WHAT'S IN FIGHT CLUB

</div>

✣ **Four fight clubs:** *The Cage* inside a warehouse, the *B.A.M. Backyard* ring, *Under the Causeway* on the beach under the bridge and *The Rooftop* on a helipad over the city. All four are on your map.  
✣ **A card every night:** three fights as a Rookie, up to six as you climb, closing with a main event. Once you're a Headliner it's the champion, for the belt.  
✣ **Four man:** you and three fighters in one ring, everyone against everyone. The last one standing takes the whole pot.  
✣ **After Hours:** won the whole card and still want more? Abel runs up to three extra fights for half the purse.  
✣ **Fighters with a style:** Brawlers press, Boxers pick their shots, Scrappers are fast but can't take one. They gas out, catch their breath and go desperate when they're losing.  
✣ **Knockdowns:** a fighter under half his health who stays down past the count is out. 5 seconds on a first knockdown, 3.5 on the second.  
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

<img src="images/the-cage.jpg" width="32%" alt="The Cage"> <img src="images/backyard.jpg" width="32%" alt="B.A.M. Backyard"> <img src="images/causeway.jpg" width="32%" alt="Under the Causeway">

*The Cage* &nbsp;✣&nbsp; *B.A.M. Backyard* &nbsp;✣&nbsp; *Under the Causeway*

<img src="images/map.png" width="80%" alt="Fight Club pins on the map">

## FIGHT NIGHT

<img src="images/fight-backyard.jpg" width="49%" alt="A fight at the B.A.M. Backyard"> <img src="images/fight-causeway.jpg" width="49%" alt="A fight under the Causeway">
<img src="images/knockout.jpg" width="49%" alt="Knockout at the Backyard"> <img src="images/knockout-causeway.jpg" width="49%" alt="Knockout under the Causeway">

<!-- NEW PICTURES: drop them into images/ and add them here, two per row at width="49%" -->
<!-- <img src="images/NAME.jpg" width="49%" alt="..."> <img src="images/NAME.jpg" width="49%" alt="..."> -->

## IN MOTION

<!-- GIFS: one per row at width="80%". GitHub plays them inline. -->
<!-- <img src="images/NAME.gif" width="80%" alt="..."> -->

<!-- VIDEOS: a thumbnail that links out, like the trailer at the top -->
<!-- <a href="https://youtu.be/VIDEO_ID"><img src="images/NAME.jpg" width="49%" alt="..."></a> <a href="https://youtu.be/VIDEO_ID"><img src="images/NAME.jpg" width="49%" alt="..."></a> -->

</div>

---

<div align="center">

## REQUIREMENTS

</div>

✣ GTA VI **1.0.2.1** on PC through **Vodka** or **LARP**, with **ViceHook** loaded  
✣ 0.9.17 is tested on **Vodka RDNA**. LARP isn't tested with this version yet. Fight Club does nothing on other game builds.

---

<div align="center">

## INSTALLATION

</div>

> [!WARNING]
> Back up your saves first. Fight Club doesn't touch your save, but it's a beta.

### Vodka

1. **Close the game.**
2. From `FightClubVI-0.9.17-beta-VODKA.zip`, copy **`FightClub.asi`**, **`fight_club.dll`** and the **`FightClub`** folder into your Vodka folder's `mods\`. Let it overwrite the old `fight_club.dll`.
3. Start the game and head to a Fight Club pin after 10 PM. Abel is waiting.

### LARP

1. **Close the game.**
2. From `FightClubVI-0.9.17-beta-LARP.zip`, copy **`fight_club.dll`** from its `bin\mods\` into your LARP folder's `bin\mods\`.
3. Copy the **`FightClub`** folder from its `mods\` into your LARP folder's `mods\`, so you end up with `mods\FightClub\`.
4. **On LARP VI:** extract `FightClubVI-0.9.17-beta-LARP.zip` straight into your LARP folder instead. Its `bin\` and `mods\` folders put everything in place, gloves map icon included.
5. Start the game and head to a Fight Club pin after 10 PM. Abel is waiting.

✣ **Update:** close the game and copy the new files over the old ones. Your record and settings stay. If you made your own changes to `venues.txt`, keep a copy first.  
✣ **Uninstall:** close the game and delete `FightClub.asi`, `fight_club.dll` and the `FightClub` folder (and on LARP VI, the `32858a72a9feb2b4_...fightclub_gloves.dds` file in `bin\texture-replace\`).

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
| `clean_ui` | The cleaner screen (0 = the older, bigger one) | `1` |
| `packed_crowd` | People packed around the ring | `1` |
| `far_saver` | Less detail in the distance when the crowd slows the game down | `1` |
| `crowd_noise` | The sound of the crowd (0 off, 1 full) | `0.67` |
| `difficulty` | 0 easy, 1 they get better as you win, 2 hard from the start | `1` |
| `read_spam` | Good fighters counter when you swing without stopping | `1` |
| `health_on_him` | His health bar follows him (0 = top of the screen) | `1` |
| `commentary` | Abel talks during the night | `1` |
| `fight_cam` / `ko_cam` | Cinematic intro and slow motion knockout | `1` |
| `hit_stop` | A split second freeze on heavy shots | `1` |
| `fighter_damage` | How hard fighters hit you (0 = by your rank) | `0` |
| `pro_ai` | Fighters use the game's own fight AI: blocks and counters (0 = the older, simpler fighters) | `1` |
| `map_icon` | The gloves on the map (0 = the game's fist) | `1` |
| `map_icon_tint` | Gloves colored purple to match the pin (0 = the picture's own colors) | `1` |
| `radio_stations` | The club's stations, by car radio number | `17, 5` |
| `radio_prop` | The speaker model at the venues | *PA speaker* |
| `music_duck` | The music's level during a fight (1 = untouched, down to 0.5) | `0.85` |
| `sfx_volume` | The bell and the crowd | `1` |
| `prompt_key` / `prompt_key_2` | The keys shown on Fight Club's prompts (blank = from your loader's bindings) | *blank* |

✣ **Make it yours:** `venues.txt`, `opponents_m.txt`, `opponents_f.txt` and `crowd.txt` are plain text. Add venues, fighters and crowd models without rebuilding anything. Each file explains its format at the top.  
✣ **Music:** each club plays the game's own radio from a speaker and the cars parked around the ring. It can take a few seconds after you arrive to find the station.

---

<div align="center">

## KNOWN ISSUES

</div>

✣ **Screens gone after Alt+Tab or in borderless:** there's a fix. Close the game, open `ViceHook.ini` (next to `ViceHook.dll`, make it if it isn't there) and add these two lines at the bottom: `[overlay]` and under it `in_frame=1`. Tested on Vodka. If you also run Muzzle Blast, pick one or the other, the two together can cut your frames in half during gunfights.  
✣ **The Cage:** if the game won't load its cage, the ring gets a fence instead.  
✣ **Purses with $0 on you:** the game can only add to cash you already carry, so the purse is held until you have cash, or goes to your BuckMe at the end of the night.  
✣ **Recording:** Fight Club's screens show up when you capture the whole display, not when you capture just the game window.

---

<div align="center">

## FOUND A BUG?

Open an [issue](../../issues) and tell me which club you were at, what happened and which other mods you run.  
A clip helps a lot.

---

Made by **eyedeuh** (Veil Studios).

</div>

---

<div align="center">

## CREDITS

</div>

✣ **sylvester**, VICEHUSTLING 1.3.1: the inventory code that takes weapons off fighters, and the player relationship group. Adapted under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).  
✣ **ACDevkit and the Kerosene contributors**, [Kerosene](https://github.com/ACDevkit/Kerosene): the wallet code (through Veil Menu) and the native IDs. MIT.  
✣ **KillianG**, [gta6-mod-sdk](https://github.com/KillianG/gta6-mod-sdk), and **letilav0**, [VISE](https://github.com/letilav0/VISE): how the wallet is reached, the code Kerosene's wallet is built on, and how the map icon is drawn. MIT.  
✣ **jack and the modsdk authors**, mod-sdk: how the game's own money transactions are made (cash and BuckMe). MIT.  
✣ **The Fight-Club-GTA6 plugin's notes:** the fix that stands a fighter up straight.  
✣ **[Aries (ywsav)](https://github.com/ywsav)**, Boom Bop Bam: the idea that a fighter's record decides how good he is. No code used.  
✣ **Vernon Adams**, Anton font: SIL Open Font License 1.1 (`FightClub\ui\OFL-Anton.txt`).

Full license texts are in `LICENSE.md` and `FightClub\THIRD-PARTY-NOTICES.txt`.

<div align="center">

Do not re-upload, redistribute, or reuse any part of this mod without permission.

Fight Club VI is a single player mod. It includes no game files and is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive.

My LibertyCity profile: [libertycity.net/user/eyedeuh](https://libertycity.net/user/eyedeuh/)

**veil studios by eyedeuh**

</div>

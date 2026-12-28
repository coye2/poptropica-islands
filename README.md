<a href="https://poptropicaislands.com"><img src="art/banner.svg" width="100%" alt="Poptropica Islands: The Last Show, Deadfall, Spillway"></a>

<p align="center">
<a href="https://poptropicaislands.com"><img src="art/btn-play.svg" height="62" alt="Play in the browser"></a>
&nbsp;
<a href="#get-it-on-a-pc"><img src="art/btn-pc.svg" height="62" alt="Get it on a PC"></a>
</p>

<p align="center">Poptropica's old Flash islands, playable again on a PC, a phone or an Xbox, with three new islands built from scratch.<br><b>Fan-made. Not connected with Poptropica or its owners.</b></p>

<br>

<a href="https://poptropicaislands.com"><img src="art/lastshow.svg" width="100%" alt="The Last Show. A circus that closed and never let its people go. 14 rooms to search."></a>

<a href="https://poptropicaislands.com"><img src="art/deadfall.svg" width="100%" alt="Deadfall. Win the tournament. Find out where the losers go. 17 rooms and a fighting tournament."></a>

<a href="https://poptropicaislands.com"><img src="art/spillway.svg" width="100%" alt="Spillway. The water is gone. The skaters could not be happier. 14 places and 30 boards."></a>

<br>

<img src="art/wardrobe.svg" width="100%" alt="Wardrobe: 59 hairstyles, 57 tops, 56 bottoms, 74 mouths, 16 things for your back">

<img src="art/boards.svg" width="100%" alt="30 skateboards to win, find or be given">

<br>

<img src="art/islands.svg" width="100%" alt="The old islands: Early Poptropica, Shark Tooth, Time Tangled, 24 Carrot, Super Power, Spy, Nabooti, Big Nate, Astro-Knights, Counterfeit, Reality TV, Mythology, Skullduggery, Steamworks, Great Pumpkin, Cryptids, Wild West, Wimpy Wonderland, Shrink Ray, Red Dragon, Mystery Train, Game Show, Ghost Story, S.O.S., Vampire's Curse, Twisted Thicket, Poptropolis Games, Wimpy Boardwalk, Lunar Colony, Super Villain, Chocolate Factory, Zombie, Night Watch, Back Lot">

<br>


## Play together

Hubs are open places to meet: Uptown, Pier, Schoolyard, Splash and Night Market, with tag, races, hoops, dance-off and more. Friends' rooms take a six-letter code and work on every island. Typing and voice only work in friends' rooms. The server is one Cloudflare Worker in `web/mp`.

## Play it on a phone or an Xbox

| | |
|---|---|
| **iPhone** | Open [poptropicaislands.com](https://poptropicaislands.com) in Safari, tap Share, then Add to Home Screen. |
| **Android** | Open [poptropicaislands.com](https://poptropicaislands.com) in Chrome and install it from the menu. |
| **Xbox** | Open [poptropicaislands.com](https://poptropicaislands.com) in Microsoft Edge. The controller works. |

## Get it on a PC

Open PowerShell on Windows and paste this line:

```powershell
irm https://raw.githubusercontent.com/coye2/poptropica-islands/main/setup.ps1 | iex
```

It downloads the old islands once, about 210 MB. Run the same line again to update.

<img src="art/controls.svg" width="100%" alt="Controls for a controller, a skateboard, and keys, mouse and touch">

<details>
<summary><b>What is in this repo</b></summary>
<br>

No game files from the original are in here. The PC version fetches them from [Flashpoint Archive](https://flashpointarchive.org) to your own computer, and the web version gets each scene from the [Internet Archive](https://archive.org) when you first visit it.

| Folder or file | What it does |
|---|---|
| `app/server.mjs` | A small web server that runs only on your own PC. It answers in place of the game's old website. |
| `app/game.js` | Stands in for the old Flash plugin and draws at the size of your window. |
| `app/fix.js` | Corrects the old movies as they load: speed, memory, scene changes, real sleeves and hair. |
| `app/pad.js` | Controller support and the button icons. |
| `app/fight.js` | Fighting in Deadfall. |
| `app/skate.js` | Skating in Spillway: ramps, rails, tricks, races and the chase. |
| `app/music.js` | Music for the new islands. |
| `app/ui/` | The home screen, wardrobe, maps and menus. |
| `app/island/` | The three new islands. |
| `app/parts/` | Hair, clothes and everything else in the wardrobe. |
| `web/` | The phone and Xbox version. |
| `setup.ps1` | The PC installer. |

</details>

<details>
<summary><b>Thanks</b></summary>
<br>

[Ruffle](https://ruffle.rs) plays the Flash files. [Flashpoint Archive](https://flashpointarchive.org) and the [Internet Archive](https://archive.org) kept them safe. The lettering is Gorditas and Grandstander.

Poptropica and its islands belong to their owners. This is a free fan project, and nothing in it is for sale.

</details>

<br>

<img src="art/sea.svg" width="100%" alt="">

<p align="center"><b>CoyeLabs</b></p>

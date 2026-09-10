# Enigma Cube

**[Documentation 🇫🇷](README.fr.md)**

![Enigma Cube](https://f.cloud.github.com/assets/4077369/492751/e9cdff50-bae5-11e2-9402-00c6e70b44a7.jpg)

A WebGL exploration and puzzle RPG set in a world made entirely of cubes. You solve
puzzles to progress, talk to the inhabitants, and take on small challenges to score
points and reach the top 10 on the home page.

The repository holds the game **and** its back-office, including the 3D map editor
that builds levels with the mouse and drops gameplay modules onto them.

> **Archive.** Development stopped at **r12, on 25 May 2013**. The code targets
> PHP 5.2+ and the Three.js of the time: it is published as a record of the project,
> not as a base to deploy in production (`index.php` forces `display_errors`, and the
> dependencies carry ten years of known vulnerabilities). The original links
> (`enigmacube.com`, `openrpg.fr`, the presentation video) are dead: the domain was
> resold, and the community site and the video are gone.

## Architecture

Two [Kohana](http://kohanaframework.org/) 2.3 applications side by side on the same
`system/` core, plus a JavaScript game engine in the browser.

```
index.php          → the game (redirects to install/ until the database is configured)
application/       → Kohana app for the game: controllers, views, config, routes
admin/             → Kohana app for the back-office, with the 3D map editor
modules/plugins/   → gameplay modules, one folder per behaviour
system/            → Kohana 2.3 core (vendored)
js/                → Three.js game engine
obj/               → 42 3D objects (.blend) with their Three.js exports and thumbnails
audios/            → 24 tracks: ambiences, footsteps, gunshots, screams, storm
install/           → web installer (MySQL schema in install/sql/)
```

### The game engine

`js/class/` splits the runtime into standalone classes, loaded by `js/map.js`
(the game) and `js/editor.js` (the editor):

| Class | Role |
| --- | --- |
| `Three.Map` | building the cube world, decay and the day/night cycle |
| `Three.Hero` | movement, jumping, grabbing, swimming and breathing underwater |
| `Three.Collision` | collisions, including steps, small cubes and transparent blocks |
| `Three.Person` / `Three.Bot` | NPCs: speech, quests, movement, climbing steps |
| `Three.Bears` / `Three.Dog` | hostile animals and their attack AI |
| `Three.Battle` | combat, shooting, muzzle light, damage |
| `Three.Item` | items to pick up on the map |
| `Three.Sound` | positional audio and ambiences |
| `Three.Overlay` / `Three.Inspector` | game interface and debug tools |
| `Three.Loader` / `Three.User` | asset loading and player session |

### The gameplay modules

Each module in `modules/plugins/` ships its own admin screen, its in-game behaviour
and its `fr_FR` labels: `article` (dialogue and answer), `checkpoint`, `move` (map
change), `quete` (quest), `gameover` (deadly trap), `html`, plus the `map`, `item`,
`light` and `sound` editors. Dropping a module onto a map tile from the editor is
enough to activate it.

## Installation

Requirements: **PHP ≥ 5.2**, **MySQL**, a web server serving the repository root.

1. Clone the repository into the served root.
2. Check that `system/config/database.php` is **absent** (or empty) — delete it
   otherwise, as its presence short-circuits the installer.
3. Open `index.php`: the redirect to `install/` takes over and writes both the
   configuration and the schema (`install/sql/creermonjeu.sql`).

A Node server for multiplayer was being written; it was never finished.

## 3D assets

The objects in `obj/` ship as `.blend` sources with their JSON export for Three.js
and a thumbnail for the editor. The wider asset bank they come from lives in the
[Elements-3D](https://github.com/pasquelin/Elements-3D) repository, which documents
the provenance and licence of each item.

## Licence

The code in this repository is licensed under [MIT](LICENSE).

That does not cover the embedded third-party components, which remain under their
authors' licences: the **Kohana 2.3** core (`system/`, BSD), **Three.js**, **jQuery**,
**stats.js** and **facebox** (`js/lib/`), along with the 3D models, textures and audio
tracks, several of which come from external banks. Check an item's licence before
reusing it elsewhere.

## Release log

25 May 2013 — **r12**

* Updated thumbnails
* New objects added
* Underwater breathing taken into account
* Improved movement in water
* Skyboxes added
* Sun (light) added
* Ground image taken into account
* Fixed background colour bug
* Panorama cleaned up by skybox
* MySQL fix
* Editable ambient colour
* Fixed camera far plane

20 May 2013 — **r11**

* Water blocks handled (swimming + audio)
* Objects added manually in the map editor are displayed
* Transparent blocks handled to block the player
* Blender 3D objects added
* Improved geometry memory disposal
* An object can be edited and saved
* Database updated
* GUI CSS fixes
* Zones removed
* Small cubes added
* Database modified
* Collisions handled with small cubes
* Loading image
* Class added to handle collisions
* Bot fix: they know how to climb steps
* Fixed and handled the environment for NPC attacks
* Fixed NPC movement
* Fixed shooting NPCs through scenery
* Image optimisation
* Fixed alert text
* 3D object thumbnail generation
* Admin: map regeneration removed
* Profile added
* Game over module added, with a new spike-trap object
* Improved mapping UI
* Objects updated (new ones)

10 May 2013 — **r10**

* Audio reworked, first-playback bug fixed and unused files purged
* Speech added to NPCs
* Sound improvements
* Continuous click removed from the map admin, issue #21
* Fixed NPC movement, issue #18
* Fixed Ray wireframe when moving away
* Improved NPC AI for attacks
* Fixed NPC collisions
* Fixed performance for off-screen NPCs
* Database updated, see install/SQL
* Dead NPCs removed from the scene after X cycles
* NPC skeleton optimisation
* Login home page changed
* Home page audio
* Fixed template image
* Fixed item bug
* Sound module with save on crossing
* Lights handled
* Map decay and its frequency added
* Day/night effect, issue #23
* JS can be customised from the administration
* Administration fixes
* Language fixes

05 May 2013 — **r9**

* Fixed blocks with a Y position
* Screenshot on the P key added, on every map in the administration and the game
* G key to show or hide the grid in the administration
* Fixed continuous click on modules
* Fixed element deletion in the admin
* Images added
* HD characters supported
* Transparency fix
* Fixed animal class selection
* Data update
* Light added for gunshots
* Improved bot admin (choice between person, bear or dog), issue #16
* Items to pick up on the map
* New sounds added
* Fixed quest option — a human can be added to a quest

26 April 2013 — **r8**

* Continuous click added to the admin/public editor
* Admin and game editor improved, with ESC handled for camera movement
* Bots placed by module only (no more random placement)
* Answer field added to the article module
* Visual and editorial improvements
* Link fix

22 April 2013 — **r7**

* Read me
* New character position when grabbing
* Grab fix
* Display fix

21 April 2013 — **r6**

* Fixed JUMP bug
* Fixed movement
* Different computation for collisions between bots

21 April 2013 — **r5**

* Variables using Math.PI
* Loader
* Gamepad removed — useless for now to my taste, and it polluted the code
* SQL update
* Wording fix

20 April 2013 — **r4**

* UI fix
* Score UI
* Score handling
* Code comments updated

19 April 2013 — **r3**

* Login and browser update, jQuery 2 added

17 April 2013 — **r2**

* Login page fully reworked
* Variable optimisation

8 April 2013 — **r1**

* Map change reworked
* Files reorganised

**Initial release**

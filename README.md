# AC-130 Gunner

**You are the sensor operator on an AC-130 gunship, orbiting 10,000 ft above
a battlefield.** At 1x you see the whole valley and none of the people
in it. Zoom in and they appear, tiny, four kilometres away. Your rounds take
seconds to land, so you lead every target, and the radio decides who you
are protecting.

A free, original game for Linux and Windows. [Download the latest release](https://github.com/ssjrocks/ac130-gunner/releases/latest).

![Kharim Valley from 10,000 ft: the checkpoint you are protecting and an enemy contact](docs/screenshots/valley.jpg)

## What it plays like

The sensor goes from a 55° view of the whole valley down to 150x, where one
fighter fills the reticle. You find the enemy from radio callouts and contact
markers, check the friendly IR strobes before you fire, then pick the gun: the
fast 25 mm for a technical, airburst 40 mm for men in a ditch, the 105 mm for
a building. Each has its own time of flight, so you aim where they will be.

| | |
|---|---|
| ![Fighters among mud-brick compounds at 40x](docs/screenshots/compounds.jpg) | ![A group of fighters at 100x](docs/screenshots/zoom-100x.jpg) |
| Mud-brick compounds at 40x, fighters in the alleys | 100x: one man fills the reticle |

## Night vision and thermal

Most of the war happens at night. Switch between daylight TV, night vision
(an image intensifier with gain, noise and bloom) and white-hot or black-hot
thermal. In thermal everything shows its heat: engines, people, warm roads,
cooling wrecks. Friendly troops wear IR strobes you can see in night vision.

| | |
|---|---|
| ![A 105 mm round landing among fighters, seen in night vision](docs/screenshots/night-vision-105.jpg) | ![Fighters in black-hot thermal at 80x](docs/screenshots/thermal-black-hot.jpg) |
| A 105 mm round in night vision | Black-hot thermal at 80x |
| ![An outpost at night through night vision](docs/screenshots/outpost-night-vision.jpg) | ![An illumination flare lighting the mountains](docs/screenshots/illumination.jpg) |
| A combat outpost: towers, sandbag positions, IR strobes | An illumination round over the mountains |

## Weapons and call-ins

- **Fourteen onboard weapons:** 7.62 mm minigun, .50 cal door gun, 20 mm
  Vulcan, 25 mm Equalizer, 30 mm, 40 mm Bofors (also with proximity airburst
  rounds), 105 mm howitzer (also airburst), Griffin and Hellfire laser
  missiles, Viper Strike and SDB laser-guided bombs, and the Advanced Tactical
  Laser. Each has its own time of flight, dispersion, blast and armour
  penetration.
- **Sixteen call-ins:** MQ-9 Hellfire, F/A-18 JDAM and GBU-12, Tomahawk,
  GMLRS rocket, CBU-97 anti-armour and CBU-87 anti-personnel cluster bombs,
  an 85 mm artillery barrage, smoke screens that block sight lines,
  Switchblade loitering munitions, illumination rounds, an A-10 gun run and a
  show of force along a strafe line you set, a QRF platoon that drives out from
  its base, a Black Hawk squad insertion, and medevac.
- **Loadout:** pick nine weapons and nine call-ins from what your rank has
  unlocked; they go on the number keys in the order you pick them.

| | |
|---|---|
| ![Two JDAMs hitting a compound](docs/screenshots/jdam.jpg) | ![A 105 mm round hitting a city block](docs/screenshots/city-105.jpg) |
| Two JDAMs, 26 seconds after the call | The 105 mm in Mirzabad |

![The loadout screen with weapons and call-ins](docs/screenshots/loadout.jpg)

## A living battlefield

- **Nobody fires without a clear line of sight.** Terrain, buildings,
  compound walls and smoke all block, and troops wait for a clear shot.
- **Ground forces that think for themselves.** Ambushes you've already hit
  don't spring on cue; their survivors fight from where they are and break
  and run once half are down. Missile teams stay in overwatch. The IED on the
  road is set off by a hidden trigger man, and if you kill him first it never
  goes off.
- **The QRF** drives out at speed, dismounts to fight anyone who shoots at it
  on the way, then mounts up and carries on to the objective.
- **Wounded and medevac:** friendly soldiers who go down are often wounded,
  not dead, and are marked WIA with the time they have left. A medevac flies
  them back to an outpost, and the healed men ride the next one back out to
  their unit.
- **Outposts** have guard towers and sandbag firing steps. Troops on them are
  hard to hit and fire over the HESCO.
- **Threats to the aircraft:** MANPADS, SAM sites and triple-A. Flares, with
  timing that matters. Fly higher to be safer, lower to be more accurate.
- **Rules of engagement:** fratricide and civilian casualties cost score, and
  too many end the mission. Civilians and traffic fill the towns.

| | |
|---|---|
| ![The tactical map with the orbit, sensor footprint and contacts](docs/screenshots/map.jpg) | ![A convoy on a mountain road at dusk](docs/screenshots/convoy-dusk.jpg) |
| The map: your orbit, the sensor footprint and the contacts | Escorting a convoy through the mountains at dusk |

## Two campaigns

- **Afghanistan:** 39 missions in 10 chapters across six maps: a dry valley,
  a mountain valley, a river port, the green zone below the desert plateau,
  an open desert range and a city in a mountain basin. Close air support,
  convoy escort and interdiction, coordinated strikes with special forces,
  combat search and rescue, SAM hunts, and HVT hunts among civilian traffic.
- **Outbreak:** 9 missions in 3 chapters. Survivors against the infected,
  who run hot on thermal and sprint once they see prey. The towns are full of
  them, more where the buildings are thickest. They stand about in the streets
  until something living comes near or an explosion wakes them.

| | |
|---|---|
| ![Mirzabad at night in night vision, with horde contacts](docs/screenshots/outbreak-city.jpg) | ![The Outbreak campaign screen](docs/screenshots/campaign-outbreak.jpg) |
| Mirzabad at night, hordes coming in | The Outbreak campaign |

The maps are real terrain shapes: mountains eroded into ridges, spurs and
gullies, wide valley floors, and roads graded and cut into the hillsides with
switchbacks where they climb. Troops and vehicles slow down on slopes.

## More

- **Modes:** both campaigns, skirmish (any map and mission type), survival
  (endless calls for fire) and last stand (endless waves of insurgents or the
  infected).
- **Career:** 9 ranks from Airman to Command Chief Master Sergeant. Weapons,
  sensors, optics and call-ins unlock with XP; campaign missions qualify you on
  equipment early.
- **Replays:** every sortie is recorded (the last 30 are kept). Watch them
  from the Replays menu with a free-flying camera, the gunship's sensor or a
  chase view of the AC-130, with pause, seek, speed and every sensor mode.
- **Supercomputer target prediction** (P): marks where the enemies near your
  aim point will be when your rounds land. It heats up while it works, so you
  get about 30 seconds in every 2 minutes.
- Mouse and keyboard, or a gamepad.
- Updates itself from this repository's releases.

Built with Godot 4.7. Towns, effects and sound are generated in code, the
terrain is baked offline by `tools/maps/bake.py`, and the people, vehicles and
aircraft are CC BY models from Sketchfab (see [CREDITS.md](CREDITS.md)).

## Controls

| Action | Keyboard / mouse | Gamepad |
|---|---|---|
| Slew sensor | Mouse, arrow keys | Right stick |
| Zoom | Wheel, W / S | Left stick |
| Wide / narrow FOV | Z | L3 |
| Fire | Left mouse | RT |
| Laser designator | Right mouse (hold), L to latch | LT |
| Weapon or support item | Q / E, 1-9 | LB / RB |
| Sensor mode | V | Y |
| Support calls (fire calls one) | G | X |
| Turn a strafe line | Wheel, `,` `.` | Left stick |
| Flares | F | B |
| Track target | C | A |
| Move orbit to sensor point | O | R3 |
| Climb / descend (2,000-20,000 ft) | PgUp / PgDn | D-pad up/down |
| Map (click to move the orbit) | Tab | Back |
| Friendly markers | I | |
| Target prediction | P | D-pad left |
| Help overlay | H | |
| Pause | Esc | Start |

## Install

Linux: download `ac130-gunner-linux-x86_64.zip` from the releases, or build it
yourself (below) and run `scripts/install-linux.sh`, which installs to
`~/.local/share/ac130-gunner` and adds a launcher entry.

Windows: unzip `ac130-gunner-windows-x86_64.zip` into a folder you can write to
and run `ac130-gunner.exe`. Windows may warn that the file is unsigned.

The game checks this repository's latest release at the title screen and can
install a newer version and restart itself.

## Development

```bash
godot --path .                                   # run from source
godot --headless --path . --export-release "Linux" build/linux/ac130-gunner.x86_64
scripts/install-linux.sh                          # install the build with a launcher
scripts/release.sh 0.1.1                          # needs release/notes-v0.1.1.md
```

Headless test harness (runs a sortie with a bot gunner, at simulated time):

```bash
godot --headless --path . --fixed-fps 30 -- --autotest=skirmish:kharim:cas:day --secs=300
godot --headless --path . --fixed-fps 30 -- --autotest=input:skirmish:kharim:cas:day   # controls
godot --headless --path . --fixed-fps 30 -- --autotest=flow:1                          # debrief/career
```

`--shots=DIR` with a normal (non-headless) run saves screenshots at several zoom
levels and sensor modes. The README's screenshots come from
`--autotest=showcase:SCENE --shots=DIR` (scenes `day`, `night`, `outbreak`,
`convoy`, `city`): the bot fights the mission for a while, then the sensor is
pointed at the action. Run it on an invisible display, without sound:

```bash
xvfb-run -a -s "-screen 0 1920x1080x24" godot --path . --audio-driver Dummy --resolution 1920x1080 --fixed-fps 30 -- --autotest=showcase:night --shots=$PWD/build/shots
```

Maps: the layouts (towns, roads, mission sites) live in `scripts/data/maps.gd`.
After changing one, export them and rebake the terrain and roads:

```bash
godot --headless --path . -- --autotest=dumpmaps:$PWD/build/maps/layouts.json
python3 -I tools/maps/bake.py build/maps/layouts.json assets/maps
```

Code layout: `scripts/world` (terrain, towns, shaders, models),
`scripts/battle` (gunship, units and AI, ordnance, effects, mission logic),
`scripts/ui` (HUD, post-processing, menus), `scripts/data` (weapons, ranks,
maps, campaign).

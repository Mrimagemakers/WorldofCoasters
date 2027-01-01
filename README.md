# World of Coasters · v0.10 "Cardboard VR"

PenGame Publishing · Three.js r160 + WebXR · single `index.html`, no build step.

## What's in this build

**Grand Central hub.** A twilight plaza with a gold compass floor, a rotating armillary globe, a showcase coaster circling the park, your two key-art billboards, a cinematic Higgsfield sky, and **10 portals**. Nine are open. Walk into a glowing portal to travel.

**Nine rideable worlds**

| # | World | Ride profile and landmarks |
|---|-------|----------------------------|
| 01 | The Great Wall Run (China) | 72 m chain lift, ~123 km/h drop through a jade gate, runs beside the Wall and its watchtowers, tunnel under a mountain, pagoda station |
| 02 | Petra Canyon Rush (Jordan) | Launch from the plaza in front of the rose-red **Treasury facade**, through a deep sandstone canyon and a long lantern-lit cavern |
| 03 | Rio Sky Rider (Brazil) | 94 m lift above the bay, flyby of the **Redeemer statue** on its peak, Sugarloaf rising from the sea, beach run past palms and city towers |
| 04 | Machu Picchu Cloud Rider (Peru) | Lift into a sea of clouds, drops past the **terraced Inca citadel** and Huayna Picchu, llamas grazing below |
| 05 | Mayan Temple Escape (Mexico) | Jungle coaster around a **step pyramid**, through a hidden-chamber tunnel, past a waterfall with a misty plunge pool |
| 06 | Roman Empire Rush (Italy) | Launch, top hat, ride along an **aqueduct**, then straight **through the Colosseum arena** and a zero-g roll over a terracotta city with a Pantheon |
| 07 | Taj Mahal Sky Voyage (India) | Gentle sunrise glide around the **Taj Mahal** (onion dome, minarets), its reflecting pool, cypress gardens and the red-sandstone gateway |
| 08 | Galactic Gravity (Outer Space) | Launch to 158 km/h through an orbital ring, 108 m top hat, barrel rolls, asteroid field, 0.56 g low gravity |
| 09 | Atlantis Deep Dive (Ocean World) | Sunset pier, 100 m dive through the surface, Gate of Atlantis, glowing sunken city, hydro-jet launch |

Portal 10, **The Ultimate World Tour**, is still marked Coming Soon.

## v0.20 changes (Mixed Reality)
- **Mixed Reality mode** on Meta Quest 3, 3S and Pro (WebXR `immersive-ar` with passthrough). Start it with **🪄 Mixed Reality** on the start screen or in Grand Central. The button only shows on headsets that support it.
  - **Tabletop:** point at a real table (hit-test) and pull the trigger to place your Funland coaster as a model, with its train running the real ride physics.
  - **Build:** add pieces from a floating panel (straight, turns, climbs, lift hill, big drop, airtime, barrel roll, helix, launch, bunny hops), with Undo and Clear. **★ Save to Funland** makes it the park's coaster.
  - **Room-scale:** the same track sized to your room on the floor. **Ride in VR** saves it, exits MR and sets you up to ride it at full size.
  - **Mini Park:** Funland as a diorama on the floor: a turning Ferris wheel, carousel, drop tower and swing ride, your coaster with its train, and tiny animated guests strolling the midway.
  - The right stick turns and resizes; grip picks the model up to move it; trigger or hand pinch selects.
- Desktop preview for testing: `?mrpreview=table|build|room|park`.
- How to Play has a Mixed Reality tab.

## v0.19 changes (new people from Envato)
- **Six new characters:** a boy tourist with a backpack, a man in sunglasses, an elderly professor, a truck driver in a cap, a man in a blue sweater, and a woman in a casual urban outfit. They're TurboSquid models from Envato, with a skeleton and Idle, Chat, Talk, Wave and Walk animations added for this game, so the ones that stroll the park walk with a real step instead of sliding (`assets/envato/people/`).
- **Less repetition:** guests in every world now rotate through 18 different people (12 Meshy and 6 Envato). Each world shows any one person at most once, or three times in Funland, where the crowd is biggest.

## v0.18 changes (more people, better Funland textures, new World Tour islands)
- **More people.** Funland now has guests gathered at every flat ride (about 28 more). The crowd limit is higher: up to 30 guests in Funland on standard quality and 60 on Ultra. The World Tour station now has 14 travellers and 3 crew members. Everyone is still kept clear of the tracks.
- **Funland textures.** The plain sand midway is now colorful terracotta, cream and charcoal paver bricks, and the paths match. The lawns are greener with mowing stripes and small patches of flowers.
- **World Tour floating islands.** All nine zones now use Meshy dioramas. There are new Meshy islands for Petra (the Treasury) and Chichén Itzá (El Castillo). Machu Picchu and Rio sit on new Meshy rock bases, with stone terraces and Huayna Picchu or a beach, bay and cable car added on top. The rock-like puffs between portals are now soft drifting clouds.

## v0.17 changes (Ultimate World Tour, drivable bumper cars, new menu train)
- **The Ultimate World Tour is open.** World 10 is a 2 km coaster from a golden floating station through nine giant portals, one per world: Great Wall, Petra, Rio, Machu Picchu, Chichén Itzá, the Colosseum, the Taj Mahal, Outer Space and Atlantis. The sky and fog change to each world's colors as you pass its portal, and a landmark floats beside every zone: the Meshy island dioramas for five worlds, plus new built-in Petra, Rio, Machu Picchu and Chichén Itzá set pieces. There are two launches, a 76 m top hat, camelback airtime hills, and three relics to find.
- **Bumper cars you can drive.** The Funland arena has nine cars built from the two new bumper car models (retro galaxy and striped). Ride it and steer with WASD, the arrow keys or the left stick. Cars bounce off the walls and each other, with bump sounds and controller rumble.
- **New menu coaster train.** The 3D coaster on the title screen now runs a Meshy-made blue and gold train with seats, lap bars and chrome wheels, plus a headlight on the front car. The cars now sit upright on the rails all the way through the loop; before, they were squashed and tilted.

## v0.16 changes (Meshy art on the menu)

- New illustrated thumbnails for every world, made with Meshy text-to-image (`assets/thumbs/*.webp`, 640×480). They show on the menu's world cards and in the in-game Portal Directory.
- The floating islands behind the menu are now 3D dioramas made with Meshy (`assets/menu/isl-*.glb`, about 1 MB each): Great Wall, Colosseum, Taj Mahal, Funland Park, a space station and Atlantis.

## v0.15 changes (new menu, Park Builder, better Coaster Builder)

**New start menu**
- A live 3D scene replaces the old poster: a floating coaster circuit with a vertical loop, chasing lights and a running train, with drifting islands for the worlds.
- Accurate copy about the 10 worlds and today's features.
- Three ways in: **Enter Grand Central**, **Build a Coaster** and **Build Your Park** (the last two go straight to the builders in Funland Park).
- Tappable cards for every world jump straight to that world.
- Animated entrance and a shimmering title. Works on phones, where the scene sits behind the buttons.

**Park Builder (Funland Park → 🎡 Park Builder, or Build Your Park on the menu)**
- Place 16 kinds of things on the park lawns:
  - Rides: big top, kiddie wheel (it turns), dragon ship
  - Stands: ticket booth, food cart, popcorn cart, sweets cart
  - People: a waving greeter, chatting guests
  - Scenery: shade trees, pines, flower beds, benches, lamp posts, balloon stands, fountains
- A green or red ring shows where things fit; nothing can be placed on tracks, rides or other items.
- Rotate (R), remove and clear all.
- Up to 80 items, saved on the device, with a share link (`?park=`).

**Coaster Builder upgrades**
- 5 new pieces: U-turn left/right, S-bend left/right and a Mega lift (42 m).
- 🎲 Surprise me builds a random layout and keeps the most exciting one that stays under 4.6 G and never stalls.
- Six track colour themes (Funland, Inferno, Jungle, Midnight, Glacier, Candy). Your theme is used on the real ride and saved in share links (old links still work).
- A piece list under the stats: tap ✕ to remove any piece, not just the last one.
- A little train runs the design in the preview so you can see it move.

## v0.14 changes (natural-looking guests, clear tracks)

- Every Meshy character has new animations: a calm standing idle, "stand and chat", plus a friendly wave for the greeter, ticket attendant and safety host. The old look-around idle (which made people look lost) is gone.
- Characters are checked against the coaster track when they spawn. Anyone who would stand within about 4 m of a ground-level rail, or whose walking loop crosses the track, is left out, and standing characters no longer overlap each other.
- All character and prop models now start downloading together when a world opens, so the park fills in much faster.

## v0.13 changes (Envato park props, all-Meshy guests)

**New Funland Park attractions from Envato Elements** (`assets/envato/`, converted to GLB, simplified and with WebP textures):
- Big-top circus tent and kiddie Ferris wheel on the east lawn (the kiddie wheel turns, and its cabins stay level), plus the pirate dragon swing ship south of the Wave Swinger.
- Carnival ticket kiosk, food cart, red popcorn machine (next to the food vendor) and sweets & ice-cream cart around the plaza.
- New manifest option for props: `"spin": {"wheel": "<node>", "carts": "<regex>", "speed": 0.3}` turns a wheel node about its centre and keeps the named cabins upright.

**Only well-built characters now:**
- The Porch War characters (`assets/characters/`) are gone, and so is the low-poly procedural crowd. Every guest and staff member is a Meshy character.
- 8 more Meshy guests were made (teen boy, mom, grandpa, girl, young man, woman, tourist, teen girl), making 18 characters in all. They took over every spot the old characters used and also stand on each station platform.
- Friends' avatars in Ride with Friends still use the simple body. Add `?crowd` to the address to bring the old crowd back for testing.

## v0.12 changes (Meshy park staff and guests, Envato skies)

**New characters made with Meshy AI** (`assets/meshy/`, about 1.2 MB each, rigged with their own idle and walk animations):
- Park staff: ride operator, ticket attendant, safety host, guest-services greeter, maintenance technician and food vendor.
- Guests: dad, young woman, kid and grandma.
- In Funland Park a staff member stands at each flat ride (Sky Wheel, Grand Carousel, Freefall 52, Wave Swinger, Spinning Teacups, Jolly Roger), a vendor works the midway and Meshy guests stroll the loop. Grand Central gets a greeter plus strolling guests, and every coaster station has a ride operator on the platform.
- They're listed in `assets/sketchfab/manifest.json` like any other drop-in model, so they can be moved or repeated there.

**360° sky domes from Envato Elements:** the sky shader now takes full 360° equirectangular sky panoramas (`SKY_DOME` in `index.html`). Funland Park uses `assets/skies/park-day.jpg` in the daytime and `park-sunset.jpg` for night rides (8192 px wide, with `-m` 4096 px versions for phones and Quest). Without the files the park falls back to its painted sky.

## v0.11 changes (sharper picture + smart glasses)

**Sharper, cleaner picture**
- The auto-tuner that lowers resolution when the frame rate dips now stops at 80% (it used to drop to 60%, which made scenes look smeared on slower devices).
- Higher pixel ratios on every quality tier, including phones (up to 1.75×) and Performance mode (1.25×).
- A contrast-adaptive sharpening pass in the color grade, with the film grain removed and a tighter bloom so lights glow without blurring edges.
- Every texture uses the GPU's full anisotropic filtering, so floors, tracks and signs stay crisp at shallow angles.
- Generated textures are 512 px on desktop (bricks 1024 px). New paving-slab texture for the station platforms replaces the old cloudy-looking stone.
- 4096 shadow maps on desktop Ultra, about 28% less haze so distant landmarks read clearly, and the photo sky backdrops are sharpened in the shader.

**Smart glasses**
- **🕶 Play on Smart Glasses** (cover screen and Grand Central controls) for display glasses such as XREAL, VITURE, Rokid and RayNeo. Plug the glasses into a laptop or phone, turn on the glasses' 3D/SBS mode, and the game renders true stereo side-by-side. Look with the mouse, a drag, or a gamepad's right stick; walk with WASD or the left stick; click, Enter or Ⓐ selects what the reticle is on; Start opens the menu; Esc exits.
- **Comfort → Smart glasses 3D format:** Half SBS (most glasses, 1920×1080) or Full SBS (3840×1080 mode).
- AR-only headsets and glasses that support WebXR `immersive-ar` but not `immersive-vr` (Android XR glasses, Magic Leap 2, Snap Spectacles) get an **ENTER XR GLASSES** button. Apple Vision Pro and Quest keep using **ENTER VR**.

## v0.10 changes

**Cardboard VR: play on a phone in a basic headset.** Google Cardboard, the plastic "VR Box" viewers and any other phone-holder 360° headset now work on iPhone and Android. No app or WebXR support is needed.
- **How to start:** on a phone, tap **📱 PLAY IN CARDBOARD VR** on the title screen, or **📱 Cardboard VR** in Grand Central. Then put the phone in the viewer sideways.
  - The game goes full screen and locks to landscape where the phone allows it.
  - iPhones ask once for motion access.
- **Picture:** the image is split into two eyes in true stereo, pre-warped for the viewer's lenses so it looks straight through them. You can turn lens correction off under **Comfort** for viewers without lenses.
- **Head tracking:** the phone's motion sensors track your head, so you just look around.
- **Controls with no controller:**
  - **Look + tap** (the Cardboard button, a tap on the screen, or a Bluetooth clicker) selects whatever the dot in the middle is on.
  - **Look and hold still:** a gold ring fills and selects on its own, so the game also works with a no-button viewer.
  - **Look at a portal** in Grand Central to go to that world.
  - **Tap** dispatches the train, gets on a Funland Park ride you're standing at, or fires in arcade mode.
  - **Tap and hold** walks in the direction you're looking.
  - **Look down** to open a big menu. It has Board, Scenic/Arcade, Seat, Funland Park, Next World, Ride Tour, Grand Central, Re-center and Exit Cardboard. Look back up to close it.
- **Exiting:** use the phone's back button, Esc, or **Exit Cardboard** in the menu.
- **On-screen help:** the in-headset bar shows what to do next in every situation.

**Ride Tour (watch mode).** Turn on **🎬 Ride Tour** (in Grand Central or the Cardboard menu) to sit back and watch: it boards the train, rides, then moves on to the next world by itself, round and round. It works in Cardboard, on a computer and on a phone, so it's also good for demos and screens at events.

## v0.9 changes

**Funland Park: a full amusement park.** A new 11th portal in Grand Central opens Funland Park, a walkable theme park beside its own coaster station:
- **Rides you can get on:** walk up to a ride's entrance and press **🎡 Ride** (A / ✕ on a controller, A on Quest). The six rides are the Sky Wheel (Ferris wheel), the Grand Carousel, Freefall 52 (drop tower), the Wave Swinger, the Spinning Teacups and the Jolly Roger (pirate ship). Each lasts about a minute, or press **Leave Ride** (B / ○) to get off early.
- **Show ride:** the Bumper Cars run on their own.
- **Food and games:** stands sell pretzels, cotton candy, ice cream, burgers, lemonade, popcorn, churros and funnel cake, and there are four game booths (Ring Toss, Balloon Darts, Duck Pond, High Striker).
- **The park itself:**
  - a "FUNLAND PARK" entrance arch
  - a fountain at the center
  - a ring path with spokes to every ride
  - lamp posts with bunting
  - benches, a balloon cart and trees
- **Guests:** they stroll the paths, wait at ride entrances and ride the carousel, wheel, swings, teacups, drop tower and pirate ship.

**Coaster Builder.** On the Funland Park platform, press **🛠 Coaster Builder** (or View / Share on a controller) to design your own coaster from 16 pieces:
- **Pieces:** straight, gentle and sharp left and right turns, climb, dive, lift hill, big drop, airtime hill, bunny hops, left and right helix, barrel roll, launch and brakes.
- **Track sizing:** pieces automatically size themselves to the train's speed, so turns widen and drops lengthen when you're going fast and forces stay rideable. A gray automatic return run always brings the train back into the station.
- **Live 3D preview:** drag to orbit, scroll or Q/E to zoom, and WASD to pan.
- **Ride stats:** length, ride time, top speed, height, G-forces, airtime, inversions, and Excitement, Intensity and Nausea ratings.
- **Warnings:** you get one if the train would run out of speed, or if a section goes over 5 G.
- **Placement checks:** pieces are refused if they'd hit the ground, run into the park or station, leave the build area or crash into your own track. A message says why.
- **Templates and saving:**
  - three starter templates: Family, Thrill and Launch
  - Undo, Clear and up to 12 saved designs
- **Ride it:** **▶ Ride it!** makes the design the park's coaster and puts you in the front seat.
- **Share link:** copies a URL that opens the game with your coaster loaded. In a Ride with Friends party, everyone rides the leader's design.
- **In VR:** building works on a computer or phone. In VR you ride what you built.

## v0.8 changes

**Stylized park guests, based on the character sheets.** Every guest and staff member got a cartoon-style redesign:
- **Painted faces:** 16 hand-painted faces (eyes with highlights, brows, lashes, freckles, blush, stubble, smile lines) on a single texture atlas, so the whole crowd still renders in one draw call per body part.
- **Clothing patterns:** 16 printable tops: stripes, tie-dye, "PARK" and "Pretzel & Coasters" graphic tees, plaid, floral dress, polo, hoodie with drawstrings, ringer tee, jersey, safari jacket, reflective staff vest and the navy staff shirt.
- **New hair and gear:** curly hair, pigtails, side-swept hair, a high ponytail, backwards caps, a butterfly headband, overalls, an apron, lanyards, crossbody bags, neck cameras, binoculars and socks.
- **Things in hand:** guests carry soda cups, cotton candy, ice cream cones, tablets and balloons; the vendor carries a pretzel tray.
- **Named characters in Grand Central:** Marcus Daniels with Sam and Maya, Sarah Jin with Lily, Ben Carter with Benny, Sarah Jenners, the Pretzello's vendor at a new pretzel kiosk, Park Guide Sarah, and Leo the squirrel mascot waving by the entrance. Walk within about 6 m to see a name tag.
- The scanned "Michelle" close-up model from v0.7 is now **off by default** because it clashed with the cartoon look. Turn it on under **Comfort → Realistic close-up guests (beta)**.

**Game controllers.** Xbox, PlayStation (DualSense / DualShock) and any standard Bluetooth or USB gamepad work on desktop, phone and Quest:
| Button | Action |
|---|---|
| Left stick (click = sprint) | Walk |
| Right stick | Look (snap turn in VR) |
| A / ✕ | Start, board, dispatch, resume, enter the portal you're facing |
| B / ○ | Back: exit the train or return to Grand Central; closes menus |
| X / □ | Change seat |
| Y / △ | Scenic / Arcade mode |
| RT / R2 or RB / R1 | Fire (arcade) |
| LT / L2 (hold) | Duck the gates |
| LB / L1 | Night ride |
| Menu / Options | Pause the ride, or open Comfort |
| View / Share | Portal Directory (hub) or Grand Central |
| R3 | Horizon lock |
| D-pad + A | Move through menus and pick |

The on-screen help switches to controller glyphs when a pad is connected, and the controller rumbles on dispatch and shots.

**Your Porch War characters are in the park, without the monsters.** Seven friendly characters from the Porch War art pack are in `assets/characters/`: five guests (a man, three women and a boy), the hoodie guy and a security officer. The phantom, demon, zombies, monster and red-hooded knight were removed. The models were shrunk to about 1.3 MB each (1024 px WebP textures, about 8–24k triangles) so they load on Quest 3.
- **More people from the same templates:** the five guest models are reused as new characters. Each copy gets its own outfit colors (top, undershirt, pants or shorts, shoes and hair are recolored separately, keeping fabric folds and prints), its own skin tone, height and build. 77 placements in all: 29 in Grand Central (strollers on both walkways and six pairs chatting between the portals) and 4–8 on each station platform.
- Their Porch War fight clips twisted the limbs, so the game ignores them. Each frame it starts from the rig's rest pose and swings the arms and legs on their natural hinges: knees bend backward during the step, elbows stay soft, arms swing opposite the legs and the body bobs slightly. Characters far from you update less often to save frame time.
- Ultra shows up to 26 per world, High 12 and Performance 5.
- Placement, height, outfit colors and skin tone all live in `assets/sketchfab/manifest.json` (`outfit` takes `[hue, saturation, brightness]` from 0 to 1 per garment, and `skin` from 1 down to about 0.45).
- These are your own files from Porch War. If any came from a marketplace or Mixamo, check its license before a commercial release.

**Drop-in Sketchfab models.** `assets/sketchfab/` now takes any `.glb` (Sketchfab downloads included). List each file in `assets/sketchfab/manifest.json` with where it goes, its height and its animation, and the game places, scales and animates it. Characters can stand and idle or stroll the plaza. Credits from the manifest appear under **Comfort → 3D model credits**. See `assets/sketchfab/README.md`.

## v0.7 changes

**Realistic NPCs up close.** The nearest park guests, staff and riders now become a fully textured, realistically proportioned 3D human: the "Michelle" sample character from Three.js, rigged with the Mixamo skeleton.
- **Smart swapping:** the people closest to you (10 on Ultra, 6 on High, 3 on Performance) switch to the realistic model. Everyone farther away stays the lightweight crowd, so frame rates hold up on Quest.
- **Real motion:** walk, idle and talking animations from the Mixamo animation set. The game converts them on load from the source skeleton into Michelle's bone frames, so poses come out natural.
- **Variety:** a recolor shader changes each person's outfit hue, saturation and pants color, and varies skin tone, so the copies don't all look identical.
- **Riders** sit with knees bent and raise their arms on drops. Staff look and wave.
- **Files:** the models live in `assets/models/` (`michelle.glb` 3.2 MB, `anims.glb` 0.9 MB) and load in the background after you enter the park.

**Licensing note:** Michelle and the animation set come from Adobe Mixamo by way of the three.js example repository. Mixamo lets you use them inside games, including commercially, but not resell or redistribute the raw model files as standalone assets. Hosting them in this game's repository to run the game is the same thing the three.js examples do. Before any app-store or commercial launch, swap in characters you own (for example from Ready Player Me, or Higgsfield image-to-3D at about 35 credits per rigged character). The code accepts any Mixamo-rigged GLB.

## v0.6 changes

**Nine themed train stations.** Every station is rebuilt in its world's architecture:

| World | Station |
|---|---|
| Great Wall | Red-lacquer pagoda with double upturned tile roofs, gold column brackets, red paper lanterns, guardian lion statues |
| Galactic Gravity | Glass-tube spaceport with glowing arched ribs, LED floor lines and a spinning hologram |
| Atlantis | Nautical pier with striped sail awnings, rope railings, lifebuoys, crates and barrels on pilings |
| Petra | Rose-sandstone hall with stepped Nabataean cornices, woven textile hangings and rugs |
| Rio | White wave-shaped canopy on slanted columns over a Copacabana wave-mosaic deck |
| Machu Picchu | Thatched Inca hall on fitted-stone pillars with niched walls and Andean textiles |
| Mayan Temple | Palapa with thatched roofs, glyph-carved stone frieze and torches |
| Rome | Marble colonnade with a terracotta pediment roof, mosaic floor, busts and balustrade |
| Taj Mahal | Red sandstone and white marble with cusped arches, chhatri domes, lattice (jali) screen and inlaid floor |

Every station also has:
- **Platform air gates** that slide open while the train is docked and close at dispatch, with green and red lights.
- A **queue maze** with posts and ropes.
- A **live info board** showing top speed, height, track length, ride time, your relics and best score, plus the boarding status counting down to dispatch.
- Benches, potted plants, lamp posts and a tactile safety strip at the platform edge.

**Game-wide graphics fixes.**
- **Device-aware defaults:** phones and Quest start on High, computers on Ultra (your own choice is still remembered).
- **Auto-resolution:** if the frame rate drops below 40 fps, the game lowers resolution until it's smooth again and raises it when there's headroom.
- **Safer rendering on phones:** falls back automatically on graphics chips that can't handle the high-precision post-processing.
- **Exposure tuned per world**, so bright worlds like Petra, Rome and the Taj no longer look washed out.
- **Leaf-textured trees:** foliage now has leaf texture with cut-out edges instead of solid blobs.
- **Terrain:** steep slopes use stretch-free rock texture with more contrast, so cliffs no longer look smeared.
- The world title and pop-up messages no longer overlap. Messages sit lower, and the title clears when the ride starts.
- Film grain reduced.

## v0.5 changes

**Ride with Friends (party invites).** Tap **👥 Ride with Friends** in Grand Central (or 👥 Friends at a station), enter your rider name, and **Create party**. You get a 6-letter code plus an invite link to copy or share. Friends open the link (or type the code) in any browser, including Quest Browser, and join.
- Up to 4 riders. The **leader** picks the world; friends travel along through the portal automatically.
- When the leader boards, everyone boards the **same train**: leader in car 1, friends in cars 2-4. Friends ride the leader's train in sync, through every drop.
- Friends appear as full avatars with floating name tags, walking the plaza and seated in the train with arms up on the drops.
- Optional **voice chat** (🎙) so you can scream together.
- It connects players directly, browser to browser, through PeerJS's free public matchmaking service, so there's no server for you to run on GitHub Pages. That free service is best-effort. If it's ever down, parties can be pointed at your own PeerJS server with `?peerhost=…&peerport=…&peerpath=…`.
- Party features need the real website (GitHub Pages). They don't work inside the claude.ai preview, which blocks outside connections.

**More realistic people (shader pass).**
- Skin shader with soft subsurface scattering (warm light bleeding through skin), a fresnel rim, and micro-pore normal detail.
- Hair shader with strand texture and a moving highlight band.
- Glossy clear-coated eyes that catch reflections.
- Knit and woven fabric textures on shirts, twill denim on pants, sheen on cloth.
- Muscle-shaped arms and legs (biceps, forearms, quads, calves), hands with four fingers and a thumb, and beards on some men.

**Environment shaders.**
- Terrain textures now sample at two scales with a large-scale blend between them, so the ground no longer shows an obvious repeating pattern.
- A per-world cinematic color grade (saturation, contrast, warm/cool split toning, vignette and film grain) on desktop and phone.

## v0.4 changes

**Higgsfield art direction.** Each of the 10 locations has a cinematic panoramic backdrop generated with Higgsfield (Soul Location model). It wraps the horizon behind the 3D world, the fog color adapts to match it, and the sky reflections on paint and chrome pick it up. The images load from Higgsfield's image CDN. To host them yourself, save each one as `assets/skies/<world>.jpg` (`hub, wall, petra, rio, machu, maya, rome, taj, space, ocean`); local files take priority. If an image can't load, the hand-built sky still shows.

**Themed pop-up targets (Arcade mode).** 26 targets per lap rise up as the train approaches, bob and spin, then sink after you pass. Each world has its own set:

| World | Targets | Flying (250) | Gold bonus (500) |
|---|---|---|---|
| Great Wall | red paper lanterns | dragon kites | gold coins |
| Petra | clay urns, brass lanterns | falcons | gold coins |
| Rio | footballs, carnival masks | toucans | gold coins |
| Machu Picchu | Inca pots | condors | sun discs |
| Mayan Temple | jade masks | blue morpho butterflies | gold idols |
| Rome | legion shields, amphorae | golden eagles | laurel wreaths |
| Taj Mahal | lotus lamps, emeralds | kites | golden domes |
| Galactic Gravity | satellites, meteors | UFOs | star crystals |
| Atlantis | jellyfish, pufferfish, treasure chests | pufferfish | pearls |

Hits explode in a burst with a floating score; the combo multiplier goes up to ×5. Duck gates are still there.

**More realistic people.** Sculpted faces with eyes (whites, irises, pupils), brows, nose, lips and ears. Male and female body shapes with height and build variety. Sleeves, shorts and skirts, sneakers with soles, eight hairstyles (crop, fade, long, ponytail, bun, afro, braids, bald), plus sun hats, caps, sunglasses, backpacks and phones. Fabric and skin get separate materials. Guests shift their weight, check phones, cross their arms, chat in small groups, and kids hold a parent's hand. Riders lean back and lift their arms on drops.

**Phone fixes.** The "VR NOT SUPPORTED" badge no longer covers the buttons; the ENTER VR button only appears on devices that can run VR. On short or landscape phone screens, the title screen now shrinks and scrolls so the ENTER button is always reachable.

## Systems
- **Ride physics.** Speed comes from an energy simulation of each track (gravity, friction, air/water drag, chain lifts, launches, brakes). Banking is computed from lateral forces.
- **World Explorer.** Every world starts on its station platform with a plaza to walk.
- **Ride POV.** Front / Middle / Back seat.
- **Relics.** 3 per world (27 total). Look straight at one to collect it. All 3 in a world unlock **Night Ride**. All 27 unlock the **Golden Train**.
- **VR comfort.** Intensity (Gentle / Standard / Thrill), horizon lock, comfort vignette, snap turn, instant exit (B).
- **Graphics tiers.** Ultra / High / Performance: shadows, bloom (desktop), scenery and crowd density.
- **Procedural audio.** Each world has its own ambience: wind and chimes, desert scale, pan flute, jungle birds, surf, city bells, a sitar-like drone for the Taj, space drones and underwater sounds.

## Controls

| | Desktop | Mobile | Meta Quest 3 | Gamepad (Xbox / PS) |
|---|---|---|---|---|
| Walk | WASD / arrows (Shift = faster) | on-screen stick | left stick | left stick (L3 = faster) |
| Look | drag | drag | your head | right stick |
| Turn | drag | drag | right stick (snap) | right stick |
| Enter portal | walk in or click it | walk in / Portal Directory | walk in, or point + trigger | walk in, or face it + A/✕ |
| Board / Dispatch | B | button | A | A / ✕ |
| Pause | P | button | A (while riding) | Menu / Options |
| Change seat | V | button | X | X / □ |
| Exit train (docked) | X | button | X (while docked) | B / ○ |
| Scenic / Arcade | M | button | Y | Y / △ |
| Fire | Space or click | tap | trigger | RT / R2 |
| Duck | hold C | hold Duck | duck for real | hold LT / L2 |
| Night Ride (once unlocked) | N | button | n/a | LB / L1 |
| Back to Grand Central | H / Esc | button | B | B / ○ or View / Share |
| Intensity / Horizon lock | Comfort panel | Comfort panel | left / right stick click | Comfort panel / R3 |

## Deploy (GitHub Pages)

1. Upload `index.html`, `README.md` and the `assets/` folder to the repo root.
2. Settings → Pages → Deploy from branch → `main` / root.
3. On Quest 3, open the `https://…github.io/<repo>/` URL in Quest Browser and press **ENTER VR**.

Local test: `python3 -m http.server 4173` in this folder, then open http://localhost:4173.

## Known limits
- Tested in a headless desktop browser (all worlds, ride flow, arcade). **Not yet tested on a physical Quest 3.** Start on the **High** graphics setting there.
- Couldn't verify the Higgsfield backdrops end to end. The sky shader was tested with a local image, but the CDN images couldn't be fetched from the build workspace. If the CDN refuses cross-site loading, put the images in `assets/skies/` as described above.
- Only women have a realistic model so far, since the free samples include just one civilian character. Men and children are still the code-built crowd, even up close. Adding more Mixamo-rigged GLBs to `assets/models/` will extend the realistic set.
- The sitting pose and the wave gesture weren't checked from every angle.
- Walking has simple boundaries; guests don't steer around you.
- Bloom and the cinematic grade are desktop/phone only; in a VR headset the scene renders without those passes.
- Party play was tested between two browser windows on a local test server, not between two real devices on the internet. Home networks with strict firewalls can occasionally block direct connections.

## v0.21 — Graphics upgrade (Dec 30, 2026)
- **Graphics presets:** Performance, Balanced, High, Ultra and Cinematic. The game picks one per device (Quest 2 → Performance, Quest 3/3S and phones → Balanced, computers → Ultra). Players can change it under Comfort & Graphics, and `?q=cinematic` forces a preset for trailers and screenshots. On Quest, Ultra and Cinematic behave like High.
- **Ambient occlusion** (GTAO contact shadows) on Ultra and Cinematic, computers only. Softer sun shadows on the higher presets.
- **Photographed PBR materials** from Poly Haven (CC0): paving, red brick path, castle brick, rock, sand, deck planks, marble and metal plate. Each has colour, normal and roughness/AO maps, at 512 on headsets and phones and 1024 on computers. Files are in `assets/pbr/`. They replace the procedural canvas textures, which also removes their generation time from world loading.
- **Real light probes** (Poly Haven HDRIs via @pmndrs/assets, CC0) give metal, paint and water believable reflections in each outdoor world. Files are in `assets/hdri/`.
- Atlantis: the low sun was moved up slightly so it no longer washes out riders.

## v0.21.1 — Quest frame-rate pass (Dec 31, 2026)
Meta asked for a steady frame rate above 60 fps. On Quest:
- The session asks for **72 Hz**. Standard fixed foveation is on, and the framebuffer runs at native resolution (no supersampling).
- **No shadow-map pass**, and lighter foliage density.
- **Lighter 3D models:** every GLB has a simplified `*.q.glb` twin, made with gltf-transform weld + simplify (props at about 30%, characters at about 50%). Quest and phones load the twin and fall back to the original.
- **Cheaper materials:** clear-coat (Physical) materials become Standard materials when a world loads.
- **Fewer people:** smaller crowds and fewer heroes. People more than 55 m away are hidden, and distant ones animate at a reduced rate.
- **VR frame-rate monitor:** if the average drops under 69 fps, it pulls the people-hiding distance in, in three steps (38 → 26 → 16 m), and trims foliage. Results are logged to Help → Contact & Support → Diagnostics as `vr fps …`.

## v0.22 — New ways to play (Dec 31, 2026)
**Ride games.** Pick one at the station with the 🎮 button (or **M**, or the gamepad's **Y**):
- **Lean & Collect** (free): coins, stars and red bars in three lanes. Change lanes by swiping, with the ◀ ▶ buttons, **A/D** or the arrow keys, the gamepad stick, the VR thumbstick, or by tilting the phone. Coins and stars build a combo; red bars cost 100 points.
- **Thrill Control** (Pro on Quest): hold **Space**, the BOOST button or the trigger to speed up, and let go to brake. Score by keeping the speed in the green band inside each thrill zone (marked by green arches). Going into the red costs points.
- **Photo Snap** (Pro on Quest): golden camera rings along the track. Snap when the reticle closes. Perfect, Great and Good timing score 500, 300 and 150 points × combo, and the shots appear in a photo album on the results screen.
- **Target Shooter** (the original arcade mode) and **Scenic Ride** are still here. Best scores are saved per world and per game.

**Funland Tycoon.** Open it from the main menu (🏗 FUNLAND TYCOON) or the Funland station:
- Levels: 1 Opening Day (free), 2 Coaster Craze, 3 Summer Crowds, 4 Tycoon Legend (Pro on Quest, and each needs the previous level finished).
- Every park item has a price, and removing an item refunds half. Set the ticket price. Open the gates to run a roughly 40-second day.
- Guests and the park rating come from ride appeal, the coaster's excitement, intensity and nausea (`coasterStats`), scenery, food, benches, lamps, greeters, price fairness and ticket-booth capacity. Each day ends with a report: tickets, food, wages, upkeep, profit, goal progress and tips.
- The Tycoon park is saved apart from the sandbox park (`save.tycoon.cur.items`). The coaster is shared: any new design, from the 2D Coaster Builder or the Mixed Reality table builder on Quest, is charged for when you return to Tycoon (1,500 + 120 per piece, minus half the old coaster's cost).

## v0.22.1 — Loading screen and ambient life (Jan 1, 2027)
- **Branded loading screen:** each world shows its icon, region, name and description, an animated bar, a rotating gameplay tip and the PenGame credit while it loads. World transitions go through `goWorld(id)`, and `transition(fn,label)` can take a label. In VR the black fade is used instead.
- **Bird flocks** wheel over the outdoor worlds: 24 on computers, 14 on Balanced, 10 on Quest, none on Performance. Atlantis gets white gulls. They use two instanced wing meshes.

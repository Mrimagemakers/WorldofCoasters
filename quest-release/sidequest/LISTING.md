# World of Coasters: SideQuest listing

**Live listing:** https://sidequestvr.com/app/65488/world-of-coasters  
**Trailer:** https://www.youtube.com/watch?v=7gZ0yxlaIks

## Required fields
- **App Name:** World of Coasters
- **Package Name:** com.pengamepublishing.worldofcoasters
- **Version code / name:** 1 / 0.19.0
- **Summary:** Ride roller coasters through the wonders of the world, then build your own coasters and theme park.

## Description (SideQuest supports basic markdown)

**Ride the wonders of the world.** World of Coasters takes you on roller coasters through the Great Wall of China, Petra, Rio, Machu Picchu, Chichén Itzá, the Colosseum, the Taj Mahal, outer space and the lost city of Atlantis.

**The Ultimate World Tour.** One 2 km coaster blasts through nine giant glowing portals. The sky changes with every world you enter.

**Funland Park.** Walk a busy amusement park full of guests. Ride the Ferris wheel, the carousel, the drop tower, the swings and the teacups, and drive the bumper cars yourself.

**Build your own.** Lay out a coaster with the Coaster Builder, including lifts, launches, loops and tunnels, then ride it. Decorate your own park with the Park Builder.

**NEW: Mixed Reality.** Bring World of Coasters into your own room using your Quest's passthrough camera. Put a coaster on your coffee table and watch the train run, build a new coaster piece by piece right on the table, grow it to room size and stand inside the loops, or set a miniature Funland Park on the floor and kneel down to watch the rides spin and the guests stroll. One tap on Ride in VR puts you in the front seat.

**Features**
- 11 worlds, from ancient wonders to deep space
- Mixed Reality: tabletop coaster, build on your table, room-scale coaster and a mini Funland Park
- Coaster Builder and Park Builder
- Hidden relics to collect in every world
- Day and night rides
- Seated play and comfort options
- Ride with friends (multiplayer)

Made by PenGame Publishing, LLC (Atlanta, GA). Support: worldofcoasters7@gmail.com

**Health & safety:** this game simulates fast roller coaster motion and has flashing lights. Play seated, take regular breaks, and stop if you feel unwell. Not recommended for people with photosensitive epilepsy.

## Support and privacy
- **Support email:** worldofcoasters7@gmail.com
- **Privacy policy and safety page:** https://mrimagemakers.github.io/WorldofCoasters/privacy.html
- **Website:** https://pengamepublishing.com

## Search tags
roller coaster, coaster, theme park, amusement park, simulation, casual, family, travel, world wonders, space, builder, sandbox, multiplayer, mixed reality, MR, passthrough, AR

## Compatibility and options
- **Devices:** Meta Quest 3, Quest 3S, Quest 2, Quest Pro
- **Comfort:** Intense (fast drops, loops and launches). Seated mode available.
- **Seated only:** No (seated or standing)
- **License:** Free (or set a price)

## Assets in this folder
| File | Use | Size |
|---|---|---|
| sq-banner.png | Listing banner (key content in the middle 500×300) | 2048×370 |
| sq-icon.png | Listing icon | 580×470 |
| sq-feature.png | Optional free homepage feature request | 2048×500 |
| screenshot-*.png | Screenshots | 1920×1080 |
| screenshot-mr-*.png | Mixed Reality screenshots (put these first) | 1920×1080 |
| WorldOfCoasters-0.19.0-quest.apk | The Quest app (signed) | 4 MB |

Trailer: upload the trailer to YouTube (unlisted is fine) and paste the link into the listing.

## Download URL
**APK link:** https://mrimagemakers.github.io/WorldofCoasters/downloads/WorldOfCoasters-0.19.0-quest.apk (a new version gets a new file name in the same folder).

## Hiding the browser bar (Digital Asset Links)
To make the installed app open full-screen with no browser address bar, this file must be served at `https://mrimagemakers.github.io/.well-known/assetlinks.json`. That needs a GitHub repo named `mrimagemakers.github.io`, holding `.well-known/assetlinks.json` with this content:

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.pengamepublishing.worldofcoasters",
    "sha256_cert_fingerprints": ["C7:36:07:7F:52:78:A7:D2:C8:9F:FB:93:EB:D9:B5:72:18:EE:78:3D:CC:FF:6C:75:B5:72:B4:AD:F5:D7:2D:C0"]
  }
}]
```

## Signing key
The app is signed with the PenGame Publishing release key (fingerprint above). Every future update must be signed with the same key, so keep the keystore file and its passwords somewhere safe and private. They must never go into the public repo.

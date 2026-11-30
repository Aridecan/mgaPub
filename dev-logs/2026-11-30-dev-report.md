# MGA Dev Report — November 2026

![MGA Dev Report, November 2026](images/2026-11/00-banner.png)

*Ordinary Girl Meghan / Magical Girl Ava*

**MGA has a Discord server: [https://discord.gg/4z2azFHC9f](https://discord.gg/4z2azFHC9f)** (the invite doesn't expire). Every devlog is posted there as a thread you can reply to, and bug reporting moves there once builds go out. More in *A Discord Server*, below.

---

## Billing: Still Paused

**Patreon billing is still paused.** Same reason as the last three months: it turns back on when there's a build worth putting on a hard drive. That's closer than it has been (see below), but it isn't here yet.

The supporter tiers are being reworked before billing comes back, so this report doesn't list tiers or prices. They'll get their own post when they're ready.

---

## The Honest Number

**Source submissions in November: 18.**

After three months at zero, that's the number that matters most this month. October's report ended with *"she isn't in the engine yet."* She is now. Most of those 18 submissions are the character arriving in the real project, piece by piece: skeleton, body, textures, materials, hair, eyes, the system that assembles her when she spawns, and finally a pawn you can walk around.

Build CI went green again on 11 November too, the first green build since July.

---

## She Walks

As of today, **Nessa stands in a test level as a playable character and walks, runs and jumps** under a third-person camera. The camera zooms with the scroll wheel and its pitch is limited, and both sticks have their own dead zones.

This is CoreX-M2's third workstream: the GMC movement plugin driving a real pawn, using the controls built back in M1. Two caveats, both expected:

- **The animations are stand-ins.** They're Unreal's standard mannequin walk, run and jump, retargeted onto Nessa's skeleton. The real feminine locomotion set was bought this month (see Housekeeping) and gets its own workstream. The fingers still need fixing in the retarget.
- **It's a test level, not the city.** The megablock comes next, and the packaged game still has no city in it. That's still the other half of M2.

There's no walk video in this cut: she has no clothes yet, so there's nothing to show at Core level. The walk video is in the Spicy cut.

---

## Meet Nessa Virelli

Nessa is the lead of **Delivery Girl**, the non-canon game mode that M2 is building the ground for. She appears in that mode and nowhere else. This month she got a full name and a character sheet.

**Nessa Virelli**

- **Age:** 21. Born 8 October 2309 (Libra). Blood type A.
- **Home:** New Terridyn City.
- **Occupation:** full-time student at MCI, third year, Media & Production Arts. Part-time delivery girl.
- **Height:** 160 cm. **Weight:** 50 kg.
- **Measurements:** B 74 / W 53 / H 89 cm. C cup.
- **Colours:** light grey hair, red eyes.
- **Personality:** cheerful, a bit gullible, and **hopeless at saying no**.
- **Likes:** exercise, pizza. **Dislikes:** studying, rude customers.

**The name.** *Nessa* is Hebrew in origin, meaning "trial" or "miracle". *Virelli* is invented: Italian-toned, from the Latin *vireo*, which the name borrows as "to move swiftly". It suits a courier.

**The premise.** Nessa couriers to make ends meet. A delivery goes wrong, a prototype drone binds itself to her, the recipient won't take the loss, and the mode is about paying off the debt. Honest day deliveries never quite cover it, so there are night runs too. Those are always her choice. "Hopeless at saying no" is the reason she ends up in trouble, not a reason anyone gets to decide for her.

**Why she's 160 cm.** Meghan is the canonical 170 cm, and every woman in the cast is one shared body mesh at a different scale. Nessa at 160 cm (scale 0.941) is the first real test of that scaling path, and her measurements above were taken from the actual mesh at her scale, not invented for the sheet.

![Nessa Virelli](images/2026-11/02-nessa-portrait.png)

---

## One Body, From Blender to a Spawned Character

The month's work went in order, and each step needed the one before it.

### A skeleton, built by hand

The first character skeleton was **built by hand in Blender: 111 bones.** That's 84 main bones, 16 twist bones, and 11 IK and helper bones, all named and parented to match Unreal's MetaHuman and mannequin skeletons, so their animations retarget cleanly.

Joints were placed against the mesh, not by eye: the knee from cross-section slices, the ankle at the midpoint of the two ankle-bone bumps, the toe joints on their edge loops. Every hinge's roll was checked. A retargeted mannequin walk played in Unreal on the first round trip.

Converting the mesh to MetaHuman was tried and dropped, because it distorted the body. The final rig uses Auto-Rig Pro, exported with MetaHuman bone names. One bug from that is worth telling: a bulge at the knee that only appeared after export, traced to stale vertex groups left over from the old rig.

The corrective bones that fix kneeling and raised shoulders are deferred to M3.

### One mesh, every bust size

The body got a **bust shape key** sculpted from the largest size the mesh supports (G) down to AA. Each character sets her value when she spawns, so the whole cast still shares one mesh. Meghan sits at 0.5, which comes out at 78.7 cm and matches her canon sheet. Nessa is also 0.5, a C cup at her height.

Aridecan's method for the small end: work out how far an AA-cup bust projects, move the front of the bust back by that much (about 4.9 cm), then sculpt the rest of the shape around it.

### Ears, lips and knowing when to leave the course

Aridecan has been learning character modelling from a course, and this month he left it on purpose for the first time. The course fakes the ear with simple geometry and paints the shape in with textures. That doesn't fit MGA's art direction, where the characters are lit in real time. So he brought in the detailed ears he sculpted for an earlier attempt at the head, placed them for an anime-like (not full anime) face, and welded them on. The ear root and the hole in the head needed the same number of vertices to join cleanly, so he restored three edges he'd removed earlier to save polygons.

In his words, he's now good enough with the tools to know when to deviate from the course.

The lips got the same attention, including the **philtrum**, the groove above the top lip that gives it its shape.

### Into the real project

The body went into the main project on 20 November, in **two versions, Core and Spicy, exported from one Blender file.** A validator checks every export: skin weights normalized, the bust key as the only morph, and the two versions differing only where they're meant to. The Core body's material never refers to the Spicy textures, and the Spicy body lives only inside the Spicy content pack.

The textures are packed into four images by a script. The zone textures, which tell the material which part of the body each pixel belongs to, are stored without filtering or compression so the zone numbers don't blur into each other.

### A cel-shaded material, wired by hand

`M_Master_Character` was built in the editor by Aridecan. Claude supplied node lists section by section; Aridecan placed and wired every node. That's the working model for the project: he's learning Unreal hands-on.

The material picks a palette colour pair for each zone, blends between them with a blush mask, adds painted soft shadows and highlights, draws the interior lines, and finishes in **Unreal 5.8's new Substrate Toon shading**, with a toon profile for the cel banding. Two findings:

- **The Toon shader has no subsurface input**, which is how skin usually gets its warmth. The warmth comes from a colour ramp in the toon profile instead.
- **A bug in the old palette lookup** decoded the zone texture as if it were a photo, which collapsed every zone to zone 1. It was found and fixed before anything else was built on it.

The face zones got fixed too. The whites of the eyes had been painted with the eyebrow colour, which was caught by mapping the packed texture back onto the mesh. The scalp under the hair is now a face zone of its own.

### The palette, version 2

Aridecan noticed there was no pink-undertoned skin in the palette. Sampling it showed all eight skin tones were the same peach hue, only lighter or darker, including the two that were meant to be pink. Version 2 has **eight light anime skin tones with pink, peach and golden undertones**, which is where most of the cast sits, and moves the darker tones to their own range instead of spreading them thin. The palette's master file is under version control for the first time.

![Skin palette, before and after](images/2026-11/04-skin-palette-before-after.png)

### Eyes

The eyes are now **procedural**: the iris, pupil and highlights are drawn by the material from shapes rather than painted into a texture, so a character's eye colour is just a palette number. Over the eyes there's a translucent shadow layer, the band the upper lid casts. That layer was also the test of whether the Toon shader works in a translucent material. It does.

![Procedural eyes and the eye shadow](images/2026-11/05-eyes-eye-shadow.png)

*The arrows mark the translucent shadow band along the upper lid, over the top of the iris.*

### Hair, built so it can move later

The first hairstyle is in the game, rebuilt this month to the pipeline's spec: **two rigged pieces**, front bangs and back hair, each attached to its own socket on the head. Each piece carries chains of bones along its strands that don't move yet. When hair physics arrives, it's a switch, not a rebuild of every hairstyle.

A small script names the 150-plus strand bones so they stay consistent. The socket's rotation was worked out exactly from the head bone's rest pose, and it matched the value Aridecan had set by eye to within 0.6 degrees.

One design decision: **all hair shares one master material. Each hairstyle gets its own material instance, and each character's hair colours are applied when she spawns.** Two characters can share a style in different colours.

![Front and back hair with strand bones](images/2026-11/06-hair-strand-bones.png)

*The front and back hair pieces with their strand bones, in Blender.*

### Assembled from data

Nessa isn't a hand-placed model. She's **built from a data asset** when she spawns: body mesh, height scale, bust value, front and back hair, and colour palette numbers. A reusable assembly component reads it and runs the documented spawn order:

> scale → bust → hair onto the two head sockets → (clothing, headwear and cloth slots, empty for now) → this character's colours

The same component sits on the playable pawn now, and will go on NPCs later. Aridecan built it in Blueprint. The review of that graph caught a real bug: the hair was attached to a misspelled socket name. Unreal doesn't complain about that. It quietly attaches to the character's origin, at her feet.

### The washed-out character was the camera

In a plain test level, Nessa's soft shading and lines vanished and she looked washed out. The first suspect was the material's glow. Measuring the textures ruled it out: zero emission everywhere. A manual-exposure volume isolated the real cause. **Unreal's default auto-exposure adds a full stop of brightness**, which flattens cel-shaded colours. The project default is now zero. Auto-exposure stays on, and the day/night cycle will drive it later.

That fixes the washed-out look, but the lighting still isn't where Aridecan wants it. It's good enough for a proof of concept. **A full lighting pass** comes once more of the game is in place.

---

## The First Content-Level Swap, Ahead of Schedule

MGA has content levels: **Core**, the Steam and stream-safe game, and **Spicy**, an optional add-on that's never on Steam. Both use the same body, in two versions. Until this month that was a plan. Now it works in the editor.

It's built as a **general asset-override table**. A content pack carries a table that says *"use this asset instead of that one"*, with a rank. When the pack activates, its table is registered; the highest rank wins. The Spicy pack's first table swaps the Core body and its material for the Spicy ones. Turning Spicy off and on in the editor swaps Nessa's body both ways.

This was M2's **stretch goal**, planned as "if the pillars land early, otherwise M3". Aridecan pulled it forward. The one check still open is the packaged one: proving the right body appears in each content configuration of a real build, which needs the character in the cook first.

The rule underneath it hasn't changed: **a content level never changes how the Core game plays.** A higher level can add mechanics of its own on top, but everything in Core works the same with or without it. The CI gate that stops Spicy content ending up in the Steam build stays the enforcing control.

---

## A Discord Server

**MGA has a Discord server now.** It's been there for a while as a small server for friends. This month it was rebuilt for the game and the stream:

- **Pick your interests** when you join: the game, the stream, game development, or any mix. Each opens its own channels.
- **Devlogs are posted there as forum threads**, one per report, and you can reply under each one. This report will be the first.
- **An 18+ section**, opt-in, for adults only, including the Spicy cut of every devlog. Self-confirm in the roles channel to open it.
- **Bug-report forums** with a pinned template, ready for the first public build.
- **A read-only release-notes channel** and an FAQ.

The supporter-only channels exist too, but they open with the tier rework.

---

## How Builds Will Work

Writing down a release process before there's anything to release sounds early. It's cheaper than inventing one under pressure. Now written down:

- **Sprint builds**: the full game at the end of each sprint, for supporters. Each gets one week of bug fixing, then only ship-stoppers are patched.
- **Milestone builds**: a sprint build that marks a milestone, with a longer bug pass where the bar rises in stages.
- **Weekly builds**: untested, straight from CI, for a higher tier, starting after M2.
- **Three bug classes.** **A** stops publishing: a crash, a lost save, a blocked quest, or content showing at the wrong content level. That last one is treated as a compliance failure, the way consoles treat a certification failure. **B** is a broken feature with a workaround. **C** is cosmetic.

The **public demo** got scoped too. It covers the test game modes plus the prologue and Chapter 1's main quest. Delivery work, waitressing and repair jobs are complete in it. Bounty hunting, infiltration and hacking are limited to a handful of targets each. The itch.io demo includes the Spicy level; the Steam demo is Core only.

---

## Design: All-Female Cast

A new-game option, chosen per playthrough: **every character you can see is female.** Characters who are only heard or mentioned keep their canon gender. There's one in-world nod to it, and it's in character for Terridyn: the rich and powerful were especially good at snapping up the men.

Also this month: the familiar formerly known as Milo is now **Mira**. She kept getting gender-swapped in the notes, so the name now settles it.

---

## Design Bits

- **Layer-reveal effects**: a new feature brief for two effects that share one trick. One is the transformation sweep; the other is a holo-scanner that sees through layers (yes, that *Total Recall* scene). Clothing materials are now specified to share one opacity mask for damage and reveal effects.
- **Controls settings**: mouse acceleration is a setting, off by default (raw input). Dead zones are per stick: left 20%, right 10%.
- **60 fps by default**: the game now ships capped at 60 fps. Players can change it in the settings. Unreal's default is uncapped, and it silently overrode the config file's cap at boot, so the default now lives in the game's own settings code.
- **An in-world script** has its rules and full sound inventory: 69 sounds. Glyph drawing is next. Players will be able to decode in-world text, so everything written in it gets checked for spoilers.

---

## The Stream, Relaunched

The stream has a new identity: **Aridecan the Forgekeeper.** The stopgap theme is replaced by a custom local one: seven scenes in OBS with layouts that glide between each other, overlays driven by Streamer.bot, nine recorded in-character voice lines, and multistreaming to Twitch, Kick and YouTube. Kick and YouTube chat appear only on their own outputs, as Twitch's rules require.

The acceptance run did its job and caught two real bugs: two voice masters saved under each other's names, and the overlay server inheriting Streamer.bot's port, so a mid-stream restart couldn't recover. Separately, OBS 33's newer embedded browser silently refused to load overlays from local files. The overlays are now served from a tiny local web server instead.

The first relaunch stream is next.

---

## Housekeeping

**Engine and tools.** Both build machines are on **Unreal 5.8.4**, with updated city, road and movement plugins. A plugin update then quietly broke every local C++ build for ten days. It went unnoticed because the editor kept running on prebuilt binaries. The fix was marking the plugin precompiled and making its manifest files writable. The WorldBLD AI tools for the city and road plugins are installed. They don't expose the road bake, so baking roads to static meshes stays a manual step.

**Owned assets: 1,130 products** on Fab, after an audit that caught six months of pickups missing from the list. The newest are two **Black Friday mocap packs from Gamma Studio**: female unarmed movement (169 clips) and female crouch (69 clips), recorded on a Vicon optical system and hand-cleaned. They're the data for **Motion Matching**, where stride follows speed continuously instead of blending between fixed walk and run loops. That's what Nessa's real locomotion will use. Still missing: prone and belly crawl, rolls, ledge hangs.

---

## By the Numbers

- **18** source submissions in November, after **3** months at **0**
- **1** green CI build, the first since July
- **111** bones in the first skeleton, built by hand
- **0.6°**: the gap between the computed hair-socket rotation and Aridecan's by-eye value
- **150+** hair strand bones, named by script
- **G to AA**: the bust range on one mesh; **0.5** for both Meghan and Nessa
- **160 cm**, scale **0.941**: Nessa, the first real test of the cast scaling
- **4** texture images per character, **8** light skin tones in palette v2
- **+1 stop**: Unreal's auto-exposure default; **0**: the project's
- **60 fps**: the new default cap
- **1** content-level body swap working, **1** milestone stretch goal pulled forward
- **3** bug classes, **3** kinds of build
- **69** sounds in an in-world script
- **1,130** owned Fab products, **238** new mocap clips
- **1** Discord server, rebuilt

---

## What's Next

- **Nessa in the megablock.** Move her from the test level into the city slice.
- **Her real locomotion**: the Gamma Studio set through Motion Matching, replacing the stand-ins.
- **Get the city through the cook.** The packaged game still has no city in it, and M2 isn't done until it does.
- **The character in the cook**, and the packaged check that each content configuration shows the right body.
- **Footsteps**, so M2's "with sound underfoot" is true.
- **The supporter tier rework**, then billing.
- **The first relaunch stream.**

October ended with a finished body that wasn't in the engine. November ends with her in the engine, assembled from data, swapping bodies by content level, and walking. What's left for M2 is putting the ground under her: the city, through the cook, with sound.

---

*MGA is a solo-developed adult action RPG currently in pre-production. Follow development on the [public dev board](https://github.com/users/Aridecan/projects/1), on the [Discord server](https://discord.gg/4z2azFHC9f), on [Patreon](https://www.patreon.com/c/aridecan), or at the [Project Tangent SubscribeStar](https://subscribestar.adult/aridecan). This is the Core cut of the report. The Spicy cut is the same report plus a few sections and pictures from the Spicy content level. It's in the members post, and in the Discord's 18+ section, free for adults who opt in.*

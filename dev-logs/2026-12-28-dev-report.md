# MGA Dev Report — December 2026

![MGA Dev Report, December 2026](images/2026-12/00-banner.png)

*Ordinary Girl Meghan / Magical Girl Ava*

**MGA has a Discord server: [https://discord.gg/4z2azFHC9f](https://discord.gg/4z2azFHC9f)** (the invite doesn't expire). Every devlog is posted there as a thread you can reply to.

---

## Billing and Supporter Tiers

**Patreon billing is still paused**, and it stays paused until there's a first, small demo to ship. MGA is a long-term project, and there's no date for that yet.

The tier rework from November's list is done: four tiers, the same on Patreon and SubscribeStar.

- **Nuts & Bolts ($3 a month) is open now** on both. It's a tip jar, and it doesn't include the game.
- **Shop Floor, Test Bench and Blueprint are ready, but not switched on.** They open when that demo goes out, and get their own post then.

---

## The Honest Number

**Source submissions since the last report: 142.** November had 18.

Six of those were made by the build machine on its own, overnight. That's new this month too, and there's more on it below.

---

## A Correction: The Voices Are AI

June's report said that *"not one game asset has been made by AI"*, and that MGA's content *"is, and will stay, human-made"*. **That's no longer true for one thing: the voices.**

- **MGA's first release will ship with AI-generated voices.** The script is large and will keep changing, and one developer can't pay to re-record it every time it does.
- **Human voice actors are the goal afterwards**, if funds allow once the script is finished.
- **No real person's voice is copied.** Nessa's voice was designed from a written description. The tools refuse any voice sample that doesn't trace back to one designed that way.
- **Everything else stays human-made:** meshes, textures, materials, characters, world and music. AI still helps build tools and write code, as before.

If that matters to you when deciding whether to play or support MGA, you should hear it from here first.

---

## Milestone 2 Is Done: She Has a City

November ended with Nessa walking in a test level, and a packaged game with no city in it. **CoreX-M2 closed on 13 December.** You can now start the game, choose Delivery Girl from the menu, and walk Nessa out of her front door into New Terridyn City, with sound.

![New Terridyn City from street level](images/2026-12/01-megablock-street.png)

**The bend in that street is there on purpose.** The city is too big to load all at once, so the game loads it in squares about 500 metres across, around wherever you are. On a long straight road, you'd see buildings pop in at the far end. So the main streets turn about 10 degrees every 500 metres or so, and the towers at each turn block the view past it. From street level, the loading happens out of sight.

### Nine superblocks

The first **megablock** is in: nine superblocks and **1,870 buildings**, from six-storey apartments to 40-storey towers. They're greybox, meaning plain walls with simple windows and no interiors. A few blocks are empty on purpose, reserved for places that will be built by hand.

Each superblock went through the same steps: outline the blocks to follow the ground, generate the buildings, convert them to static meshes, bake the roads, package the game, then walk it. Aridecan walked all nine in packaged builds before the milestone closed.

The conversion matters because the city tools are editor plugins and can't ship with the game. A new check now fails the build early if anything in the game still depends on them.

At Nessa's home, the finished megablock runs at **132 fps** on the development PC (RTX 4090, 1080p, frame cap off). That's a high-end machine, so take it as a starting point and not a promise.

### Sound underfoot

Footsteps change with the surface: asphalt, concrete and grass so far. Behind them there's wind and a low, distant hum. New Terridyn City is mostly empty, so it's meant to sound that way.

### The right body in every build

November left one check open: proving that a packaged game shows the correct body in each content configuration. **All four configurations pass**, and the test now runs on every release build. A failure blocks the release.

The Core body also has built-in underwear now. A check on every export measures that it covers what it has to.

---

## Milestone 3: She Moves

*Video: Nessa walking, jogging, running, crouching and climbing in the parkour test level. It's in the Discord, Patreon and SubscribeStar posts of this report.*

The stand-in mannequin animations are gone from her walk and run. **Nessa now moves with Motion Matching:** instead of blending a few fixed loops, the game searches a library of captured movement many times a second for the pose that best fits where she's heading. The library is the Gamma Studio set bought in November, with **216 clips** moved onto her skeleton.

It took some work to get right:

- **Her feet slid at first.** The animations moved her body away from the point the game was tracking, then snapped it back. Locking the clips in place fixed it.
- **Her height matters.** She's 160 cm, so her stride is shorter than the performer's. Her walk, jog and run speeds are now scaled to match her.
- **A half-pushed stick picks a walk.** In-between speeds have no matching animation, so she no longer uses them.
- **Turning keeps its pace.** She used to stop on gentle turns while running.

She can also **crouch**, and won't stand up under a low ceiling. Curbs no longer make her snap up and down, and she no longer slides when landing from a running jump. The jump itself is still a stand-in.

### One climb

Face a ledge between **120 and 150 cm** high, press jump, and she climbs it. It's a single move, but it proves that animation can drive her to an exact point in the world under our movement system. The rest of the parkour set depends on that.

The heights come from a new **parkour test level**, a gym of colour-coded boxes, gaps and stairs used to measure what a 160 cm woman can plausibly do.

---

## Milestone 3: She Speaks

[▶ Video: Nessa's first spoken line, with sound](images/2026-12/03-first-line.mp4)

Nessa has a voice, a face that moves, and **one line**: *"I don't think that's a good idea."*

- **52 face shapes.** Aridecan built the standard facial set on her head this month, including teeth and tongue.
- **Lip sync from audio.** Epic's tool turns a recording into face movement, but only for its own MetaHuman characters. We wrote the step that translates the result to Nessa's face.
- **Blinking.** She blinks whether or not she's talking.
- **Voices are a separate download.** Every language, English included, is its own pack, so the base game contains no voice files. A recording and its face animation always travel together.

### Choosing the voice

Two voice tools were compared in a blind test of **84 clips**, rated by Aridecan live on stream without knowing which tool made which. The winner, Qwen3-TTS, had the most usable takes and sounded the most like Nessa. Its weak spot was happy lines, where none of three takes was usable. A second blind test found two better samples, one for excited lines and one for warm ones.

The whole process is written down with exact versions, and the line in the game can be regenerated exactly.

---

## Builds That Make Themselves

**On Monday 21 December, at 3:30 in the morning, the build machine made a release with nobody touching it.** It built the game, checked it, uploaded it and posted the link to Discord in about 23 minutes. It was the first scheduled run of the weekly pipeline.

One thing went wrong: the "what's new" section came out empty, because none of the changes had been marked for it. They are now.

**On Monday 28 December it did it again.** That's two hands-off weekly releases in a row, which was the goal. This one took 47 minutes, about half of it a slow upload to the backup host. Its "what's new" section was too short: it counted from a test build made during the week, not from the last weekly release, so it left out most of the week's changes. That's fixed for the next one.

Around that weekly build:

- **A nightly job** rebuilds any stale terrain and distant scenery, then submits the result. Every scheduled night since 19 December has passed.
- **If a step fails, no build is posted.** The alert goes to the moderators and staff on the Discord instead. Today that's only Aridecan, but as the team grows, anyone on it can spot a failure he's missed and let him know.

### Why this came first

Months went into the build system before there was a game to put in it. In Aridecan's words:

> I am so glad that I decided to spend time getting the CI set up first. It's made this so much easier, and less stress on me. I now have three things that can fail, and effectively all three would have to fail for the project to be stopped.

The three are **Odachi**, the development PC, **Katana**, the build machine, and **Blade**, the storage server.

That was tested a little this month. One of Katana's hard drives is failing, so its work moved to another drive.

---

## Colour and Light

### Palette, version 3

November's palette fixed the skin tones. This one fixes the rest. The old base colours were 64 steps around the colour wheel at nearly the same strength, with no darks, no pastels, no browns and no real yellow.

**Version 3 has 144 slots**, arranged by hue and brightness, with true primary colours and a row of earth tones for the city. Every material was renumbered to match. Two numbers had been typed directly into the ground materials and were missed, so for a short while the city's ground was pink.

![The base colours in palette version 2 and version 3, side by side](images/2026-12/04-palette-v2-v3.png)

### Sunlight, again

November's report blamed Nessa's washed-out look on Unreal's automatic exposure. That was only part of it. In full sun she still went white, and measuring showed why: **the sunlight on her cel-shaded skin was far too strong.** It's now a quarter of what it was.

She also has **outlines**, 2 mm on the body and face and 1 mm on the hair, and her skin has a third, warmer band between light and shadow.

![Nessa in full sun, before the fix and now](images/2026-12/05-full-sun-before-after.png)

---

## Unreal 5.9

Both machines moved to **Unreal 5.9** on 21 December, the same day the first scheduled build passed on 5.8. The order was deliberate: it left a known good build to compare against. Rebuilding the city's terrain and distant scenery for the new version took Katana about six hours. The first packaged 5.9 build passed its checks the next day.

---

## Design: Where Core Ends

The line between MGA's **Core** and **Spicy** content levels got clearer this month:

- **Clothing wears out in Core.** It gets dirty, scorched and frayed, stops protecting you, and needs repair, but it stays on. Clothing that tears or is destroyed is Spicy.
- **Restraints in Core are what police and bounty hunters carry:** handcuffs, zip straps and ankle cuffs.
- **Delivery Girl in Core is the daytime job.** Spicy adds quests of its own. Day work alone can still clear Nessa's debt, just slowly.

The main rule stands: **a content level only adds. It never changes how Core plays.**

---

## Housekeeping

- **The stream is back.** The first relaunch stream was the blind voice test above. The next job is making streams regular. A new page helps with that: it sets the title and details for Twitch, Kick and YouTube in one go.
- **Shoulders:** a new helper bone stops Nessa's shoulders collapsing when she raises her arms. It works in the editor and goes into a build after this week's.
- **Hair:** the shared base for every future hairstyle has its front and back pieces modelled. The first style comes next.
- **Saves and settings** will go in Windows' Saved Games folder.

---

## By the Numbers

- **142** source submissions, up from **18**; **6** of them made by the build machine
- **2** milestones closed
- **9** superblocks, **1,870** buildings, up to **40** storeys
- **132 fps** in the finished megablock, on a high-end PC
- **216** movement clips on her skeleton
- **120 to 150 cm**: the ledges she can climb
- **52** face shapes, **1** spoken line
- **84** voice clips in the first blind test
- **144** palette slots
- **4** content configurations checked on every release
- **23 minutes** for the first hands-off weekly build
- **1** correction to an earlier report

---

## What's Next

**CoreX-M3 closed today, 28 December.** The two hands-off releases were its last big test. The final check was a fresh copy of the project, with no stale terrain in the city.

### Three pillars per milestone

From Milestone 4 on, we're going to try giving every milestone three goals, one of each kind:

- **Code:** for Milestone 4, more ways to move, and full camera controls.
- **Art:** clothes and hair, and how they affect the body.
- **Pipeline and infrastructure:** the voice pipeline.

### Milestone 4: Nessa Dresses and Climbs

With Milestone 3 closed, this one officially starts now. Some of the groundwork is already in.

✅ done | 🔨 started | ⬜ not started

**Engine**

- ✅ Upgrade to Unreal Engine 5.9, tested in a packaged build

**Code: movement**

- 🔨 Climbing animations: retargeting works, and the first clip (the low ledge) is in the game
- ⬜ High ledges: jump, grab, pull up
- ⬜ Ledge hang, with sideways movement
- ⬜ Restraints: cuffed and chained movement
- ⬜ Full camera controls: today it only orbits and zooms

**Art: clothes and hair**

- ✅ Extra body geometry, so clothing straps can press in
- 🔨 Shoulder fix, so raised arms keep their shape
- ⬜ First outfit: fitted top, skirt, open jacket, runners
- ⬜ Wardrobe menu: swap clothes instantly
- ⬜ Wear and dirt on the fitted top, as a first test of clothing damage
- ⬜ Breast jiggle that responds to what she's wearing
- ⬜ Strap dents
- 🔨 New hair base that all future hairstyles build on
- ⬜ Two new hairstyles, one long and one short

**Pipeline: voice**

- ✅ Nessa's AI voice designed and chosen, with samples for several moods
- ✅ Voice tool chosen by blind test
- 🔨 Text-to-voice pipeline: the scripts work, and the first line is in the game
- ⬜ About 20 spoken lines with lip sync

### Everything else

Everything on November's list is done except **the three higher supporter tiers** and **billing**. Both wait for the first small demo. Streaming regularly joins the list.

After Milestone 4, Milestone 5's pipeline goal is an **experimental Linux build**. Nothing has been compiled for Linux yet.

November ended with a character who needed ground under her. December gave her a city, her own way of moving, and something to say. Next she gets something to wear.

---

*MGA is a solo-developed adult action RPG currently in pre-production. Follow development on the [public dev board](https://github.com/users/Aridecan/projects/1), on the [Discord server](https://discord.gg/4z2azFHC9f), on [Patreon](https://www.patreon.com/c/aridecan), or at the [Project Tangent SubscribeStar](https://subscribestar.adult/aridecan). This is the Core cut of the report. The Spicy cut is the same report plus a few sections and pictures from the Spicy content level. It's in the members post, and in the Discord's 18+ section, free for adults who opt in.*

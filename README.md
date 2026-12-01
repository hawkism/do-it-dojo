# Do-It Dojo

A family game where real life makes your hero stronger. Built with ADHD brains in mind.

**Play:** **https://hawkism.github.io/do-it-dojo/** (or open `index.html` from the folder). On iPhone/iPad: open the
link in Safari, then Share → Add to Home Screen. Everything saves on the device.

## The loop
1. **Do something real** (Quests tab). Tap a quest card the moment you finish it: brush teeth, homework, a walk,
   help a sibling. Instant XP, a stat boost and ⚡ energy.
2. **Get stronger.** Each quest kind trains one stat:
   - 💪 **Body** quests → **Power** (more damage per hit in the Dojo)
   - 🧠 **Brain** quests → **Focus** (longer Dojo rounds)
   - 💛 **Heart** quests (helping, kindness, family) → **Heart** (shields that forgive mistakes)
3. **Level up and earn belts:** white → yellow → orange → green → blue → purple → red → brown → black.
4. **Spend ⚡ in the Dojo:** a 30-second tap round. Break 🪵 boards and 🧱 bricks, and don't hit the 🐣 chicks.
5. **Family boss:** every Dojo round damages the boss the whole family fights together (Snooze Bot, Mess Monster...).
   Beat it and everyone gets a trophy.

## 🎥 Film it!
On the Quests tab, **🎥 Film it!** opens the camera (iPhone/iPad: the real camera in video mode). Film yourself doing
the quest and it counts with **2× XP**. You can also film "something cool" with no quest. Videos are saved in
**🎬 Clips** on the Family tab (IndexedDB `dojo-clips`, this device only). **📤 Save** opens the share sheet, so a clip
can go to Photos. Safari can clear website data that hasn't been used for a while, so keep favourites in Photos.

## 🌙 Survival
In the Dojo, Survival (⚡ 2) is an endless run where **you** have to survive the night. Your hero stands at the campfire
and 🦝 raccoons (1 tap) and 🐻 bears (more taps; a tap knocks them back) walk toward you out of the dark. Tap them to shoo
them away. 🐣 chicks wander past: don't bonk them. Each critter that reaches you, and every chick you hit, costs a ❤️.
You start with 3 ❤️ plus 1 for every 4 💛 Heart (up to 5 more). Each night lasts 20 seconds and is faster than the one
before; the campfire heals 1 ❤️ after every night. Your best number of nights is saved. Survival points hit the family
boss too.
The stakes stay inside the game: real-life quests never take anything away.

## Why it's ADHD-friendly (design rules)
- **Instant payoff.** Every tap gives feedback right away: sound, confetti, numbers going up.
- **Tiny quests count.** A 2-minute quest still gives XP. Starting is the hard part, so starting gets rewarded.
- **Break it up.** "Big job? Break it into steps" turns one scary task into small checkboxes, each with its own reward.
- **Focus timer** (5/10/15/25 min) with a big visual ring, so time is something you can *see*. "Together" mode lets the
  family start one timer at the same time (body doubling).
- **No punishment.** No streaks that break, no lost progress, no nagging. The week view shows days you *showed up*.
- **Short rounds.** Dojo rounds are 30–45 seconds, so playing doesn't become the new distraction.
- **Novelty.** Random cheers, bosses that change, belts to chase.

We make no medical claims: this is a fun helper, not a treatment.

## Family content
No magic, spells or spooky things. Opponents are silly robots and blobs; the "friends" are chicks.

## 3D
The Dojo, Survival and the hero card are 3D (three.js r128 from cdnjs, the same as Paint and Seek), so the first load
needs internet. If three.js can't load, the game falls back to the flat 2D board. One WebGL renderer is shared and moved
between the hero card and the arena (iPhone limits how many WebGL views a page may have). Tap your 3D hero to make it kick.
- Quick round: a dojo with boards on blocks and stacked bricks (one brick breaks off per hit).
- Survival: a campsite at night, with a campfire, tents, trees and fireflies.

## Files
- `index.html`: the whole game (one file). This repository is public and GitHub Pages serves it from `main` (root).
- Save data: browser `localStorage` key `dojo-v1`.

## Ideas for later
- Grown-up 👍 approval for kids' quests (optional).
- Shop: headbands, gi colors, dojo decorations bought with coins.
- Sync between family devices (like Paint and Seek's Play together).
- App Store build (needs a Mac or a cloud build service, same path as Paint and Seek).

# FLANK

> FLANK is a post-apocalyptic mobile minigame collection built by a 16-person student team; I was a game designer and fully designed its Stealth minigame.

## Quick facts

| | |
|---|---|
| **Type** | Academic (Digital Bros Game Academy course project, Team 3) |
| **Genre / platform** | Casual game, minigame collection, Android |
| **My role** | Game Designer, owner of the Stealth F minigame |
| **Team** | 16 people: 6 designers (one of them acting as producer), 5 artists, 5 programmers |
| **Duration** | 10 March - 24 April 2026 (about six and a half weeks) |
| **Tools** | Unity 6.2 (6000.2.12f1, URP), GitHub with Fork, Notion |
| **Links** | Source, build and documentation are not public. Only screenshots and GIFs from the playthrough video can be shared (see Materials) |

## Context and goal

The brief ("Progetto Mobile - Casual Game") was set by the course teachers on 10 March 2026. It asked for a casual Android game made of single-mechanic minigames linked by a common theme, in 3D with a 2D mascot in the main menu.

The main constraints were:

- A maximum of one input per minigame and tutorials without text.
- Monetization, social features and metrics only simulated in the app, but fully documented.
- APK under 100 MB, Mi A2 Lite as the reference device, and audio limited to FreeSound or Creative Commons content.
- Fixed milestones: pitch on 17 March, Alpha on 29 March, Beta on 10 April, Release on 24 April 2026, with playtests on 30 March and 14 April.

"Shipping" meant delivering a playable APK plus the full documentation set (Unity project, technical documentation, pitch, GDD with navigation design, monetization/social/metrics design, walkthrough and trailer, promo art, art bible, Play Store copy) by 24 April 2026. The game was not published.

The team's answer was FLANK: the player controls Flank, a robot in a post-apocalyptic world, through three minigames.

- **Big F**: a turret shooter controlled with a single hold input.
- **Stealth F**: a stealth game controlled with an analog stick, where Flank has to reach the exit door without entering the vision cones of patrolling drones.
- **Flank Ninja**: a swipe game where Flank slices enemy robots while sparing allied ones.

Around the minigames sit a trophy system (trophy clues bought from a merchant robot with coins), a daily Special Operation and a shop.

## My role and responsibilities

I worked as a game designer. I did not hold a producer or coordination role on this project.

**My own contribution**

- Designed the Stealth F minigame end to end: its GDD sections (Stealth F mechanics, level structure) and the asset list for the minigame.
- Specified the two drone movement types for Stealth F: a closed path that restarts from its origin, and a "ping-pong" path between two points.
- Made level mockups and built 4 of the 6 Stealth F levels in Unity (3 standard levels and the Special Operation level), including level structure and enemy movement patterns.
- Tuned enemy speed, vision angle and vision range, plus movement values, through the Unity inspector.
- Wrote the whole Social section of the GDD.
- Co-wrote the Live Ops and Game Metrics sections with a teammate, and stepped in at the end to make sure they were finished.
- Proposed the concepts for the Stealth and Ninja minigames. For Flank Ninja I combined Fruit Ninja with the swipe sword play of Wii Sports Resort; I then handed development to colleagues and did not work on its production.
- Co-wrote part of the pitch content with a teammate and structured the slide order. I did not present it.
- Implemented the Quest screen, the trophy room and the trophy inspection screen in Unity in the last two days before delivery.
- Resolved 4 of the 5 feedback items logged on Stealth F.

**Work of the team, not mine**

- Producer and department leads planned tasks and priorities.
- The other GDD sections were written by other designers.
- Programmers implemented the mechanics and systems, including the player detection system and the fixes to Flank's responsiveness.
- Artists created the assets; a teammate implemented the rest of the UI.
- A teammate built the two other standard Stealth F levels.

## Process and methodology

The team used a hybrid of Kanban and Scrum. Each milestone (Pitch, Alpha, Beta, Release) worked as a sprint, with tasks to be completed by its end. The producer and the department leads planned the tasks.

Work flowed between departments in a fixed order. Designers wrote the GDD, programmers built mechanics and systems from it and consulted designers on delicate parts, and artists produced assets from the GDD, mainly in contact with each minigame's designers and, for the UI, with programmers.

The team held a stand-up every three days, lasting about 30 minutes. The producer wrote the reports. I attended every stand-up and every internal meeting of the design department.

I took part in both playtests (30 March and 14 April, each with ten to fifteen testers): I played other teams' games and watched different people play FLANK.

**Tools and how I used them:** Notion held task management, meeting reports, and two tracking databases, one for bugs (38 items) and one for feedback (20 items). Both databases recorded status, component (for example UI/UX, Gameplay, Level), priority (from Critical to Low), severity (from Blocker to Trivial) and a description. Code was versioned on GitHub, managed with Fork.

**Materials:** screenshots of the Notion meeting reports, bug tracker and feedback tracker (see Materials and links).

## Challenges and decisions

### A rough start: two concepts rejected as out of brief

- **Situation:** early in the project the teachers rejected two concepts because they were outside the brief: an autoscroller in which the minigames appeared as random events, and an arcade cabinet with several games.
- **Options considered:** the two rejected concepts, and a new direction. The team already knew it wanted the robot as the mascot but had no concept around it yet.
- **Decision:** the team converged on a post-apocalyptic world built around the robot. Within that setting I proposed a stealth game and a swipe game, which fit the world particularly well.
- **Outcome:** FLANK was approved at the pitch.

### Player detected through walls in Stealth F

- **Situation:** my spec said that walls block the drones' line of sight, but in early builds the player was detected through walls. The vision cone was a trigger mesh that passed through every other object.
- **Options considered:** I proposed that the programmers use raycasts to check what stood between each drone and the player. The programmers proposed using Unity's event system together with the trigger mesh to detect any obstacle between the two.
- **Decision:** the team went with the event-based solution, mainly for performance reasons raised by the programmers. The programmers implemented it.
- **Outcome:** the feature needed several iterations and stopped causing problems only in the Beta.

### Stealth F was too easy after the Alpha

- **Situation:** I already felt the minigame was too easy, and the testers agreed. In general they asked for longer levels, while giving mostly positive comments.
- **Options considered:** follow the testers' request for clearly longer levels, or keep levels short and raise the difficulty through enemy density. I wanted levels to stay short (under 30 seconds for the fastest players) to fit the "bite-sized" mobile session.
- **Decision:** a moderate lengthening of the levels (about 30%) combined with about 60% more enemies, plus narrower passages between walls and vision cones. After testing some of the final levels in the Beta, I judged the enemies' vision range too short and extended it.
- **Outcome:** fast players can finish a level in under 30 seconds, while a less experienced player takes about a minute. The comments from the second playtest confirmed that the difficulty felt right.

### Late assets and the last-minute UI

- **Situation:** the art assets for the Quest screen, trophy room and trophy inspection arrived at the end of the project, while the programmers were busy with bug fixing and optimization. The UI and the Metrics/Live Ops sections had been assigned to two different teammates.
- **Options considered:** asking the programmers, which was not realistic given their workload, or having a designer implement the assets in Unity.
- **Decision:** the lead decided that I would implement the assets in Unity while a teammate built the rest of the UI. I also stepped in on Metrics and Live Ops to make sure both were finished for delivery.
- **Outcome:** the UI work was done two days before delivery and the project was delivered on time. The cost was that the Metrics and Live Ops sections were left for the last stretch: they were written in about an hour and delivered in that form.

## Outcome

- All deliverables required by the brief were handed in, and all milestones (pitch, Alpha, Beta, Release) were met on time. FLANK was approved at the pitch.
- The build respected the technical limits of the brief (the APK was 64 MB against a 100 MB limit) and was tested on the reference phone.
- The final build included three minigames, with Stealth F at six levels (five standard levels and a Special Operation). Trophies and the shop with in-game currency worked. Premium currency, social features and leaderboards were simulated, as the brief allowed, and documented in the project documentation.
- 38 bugs and 20 feedback items were tracked in Notion. All were closed at release; some feedback items were discarded after review rather than implemented.
- The Stealth F feedback item that was not implemented asked for the camera to move ahead of the player. We judged it a good idea but dropped it because of the complexity it would have required from the programmers in the time left.

## What I learned

**What I would repeat.** Talking constantly with the lead designer about the features I owned, looking for improvements, and running playtests as an iterative loop: each new session with different players taught me something new about the game.

**What I would do differently.** I would organize the work so that nothing important is left to the end. The Metrics and Live Ops sections were postponed, and I had to step in at the last minute to make sure they were finished for delivery.

**A skill I developed.** Level design. I started with no real idea of how to build levels for a game. I iterated many times to find layouts compatible with the mechanics and systems I had designed, and I ended with a result I was satisfied with, balancing different play styles.

**What it taught me about production.** This was my first project outside a game jam in a structured team, with a producer and department leads. Before it I had worked in teams without leads or a producer, on deliveries of one week to ten days. Here I came to understand the role of each team member. It also showed me that priorities and deadlines across departments need firm, confident leadership, otherwise bottlenecks block the people downstream. In the producer role I took on afterwards, I structured tasks and sprints sequentially so that work was always open when a task finished, while leaving 2-3 days of flexibility.

## Materials and links

- Gameplay screenshots and GIFs: main menu, Stealth F levels (to be added)

- Process screenshots: meeting reports, bug tracker, feedback tracker (to be added)

- Source, build and GDD: not public

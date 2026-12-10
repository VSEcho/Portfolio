# FLANK

> FLANK is a post-apocalyptic mobile minigame collection created by a team of 16 students. I worked as a game designer, responsible to design the Stealth minigame and the Social interactions. I also assisted with the game LiveOps planning and Metrics tracking

## Quick facts

| | |
|---|---|
| **Type** | Academic (Digital Bros Game Academy campus course project, Team 3) |
| **Genre / platform** | Casual game, minigame collection, Android |
| **My role** | Game Designer, owner of the Stealth F minigame and Social Interactions |
| **Team** | 16 people: 6 designers (one of them acting as producer), 5 artists, 5 programmers, with one lead for department |
| **Duration** | 10 March - 24 April 2026 |
| **Tools** | Unity 6.2 (6000.2.12f1, URP), GitHub with Fork, Notion, Google Workspace |
| **Links** | Source, build and documentation are not public. Only screenshots and GIFs can be shared (see Materials) |

## Context and goal

The brief was issued by the course teachers on 10 March 2026. It required a Casual minigame collection for Android, composed of single-mechanic games that shared a common theme, rendered in 3D and featuring a 2D mascot in the main menu.

The main constraints were:

- Only one input per minigame and tutorials without text.
- Monetization and social features simulated in the app (not actually working), but fully documented (along with metrics and LiveOps).
- APK under 100 MB, Mi A2 Lite as the reference device and audio limited to FreeSound or Creative Commons content.
- Set Milestones: pitch on 17 March, Alpha on 29 March, Beta on 10 April, Release on 24 April 2026, with playtests on 30 March and 14 April.

The objective was to deliver a playable APK and to document the entire development process - Unity project, technical documentation, pitch, GDD, monetization, social and metrics design, walkthrough and trailer, promo art, art bible, Play Store front page and description - by 24 April 2026. The game was not published.

The team answered with FLANK: players control Flank, a robot navigating a post-apocalyptic world, through three distinct minigames.

- **Big F**: a static shooter where a single hold input is used to fight waves of enemies.
- **Stealth F**: a game where an analog stick controls Flank as it must reach the exit without being seen by patrolling drones.
- **Flank Ninja**: a swipe game where Flank slices enemy robots while sparing allied ones.

Around the minigames lies a trophy system (with clues bought from a merchant robot), a daily Special Operation and a shop.

## My role and responsibilities

I only worked as a game designer. I did not hold a production or coordination role on this project.

**My own contribution**

- Proposed the concepts for the Stealth and Ninja minigames. For Flank Ninja I combined Fruit Ninja with the swordplay showdown mode of Wii Sports Resort. I then handed development to colleagues and did not work on its production.
- Fully designed the Stealth F minigame: its GDD sections (Mechanics, level structure) and the asset list for the artists.
- Made level mockups and built 4 of the 6 Stealth F levels in Unity (3 standard levels and the Special Operation level), including level structure and enemy movement patterns.
- Created the two drone movement types for Stealth F: a closed path, and a "ping-pong" path between two points. Every drone follows a spline made in Unity, which was assigned to them, and in every level I made I personally assigned the path to each drone.
- Tuned enemy speed, vision cone and vision range and player movement values, through the Unity inspector.
- Resolved 4 of the 5 feedback items logged on Stealth F.
- Documented the simulated Social interactions on the GDD.
- Co-wrote the Live Ops and Game Metrics sections with a teammate, stepping in at the end to make sure they were delivered on time.
- Co-wrote part of the pitch content with teammates and structured the slide order.
- Implemented the Quest screen, the trophy room and the trophy inspection screen UI in Unity in the last two days before delivery.

**Work of the team, not mine**

- Producer and department leads planned tasks and priorities.
- Other parts of documentation were written by other designers.
- Programmers implemented the mechanics and systems, including the player detection system and the fixes to Flank's responsiveness.
- Artists created the assets; a teammate implemented the rest of the UI.
- The lead designer built the two other standard Stealth F levels.

## Process and methodology

The team used a hybrid workflow of Kanban and Scrum. Each milestone (Pitch, Alpha, Beta, Release) worked as a sprint, with tasks to be completed by its end. The producer and the department leads planned the tasks.

Work flowed between departments in a fixed order. Designers wrote the documentation, programmers built mechanics and systems from it and consulted designers on delicate parts. Artists produced assets based on the GDD, mainly in contact with each minigame's designers and, for the UI, with programmers.

The team held a 30 minutes stand-up every three days. I attended every stand-up and internal meeting of the design team.

I took part in both playtests organized by the academy (30 March and 14 April, each with fifteen testers): I played other teams' games and watched different people play FLANK, taking feedbacks and later reporting them in the tracker on Notion.

**Tools and how I used them:** The team used Notion to held task management, with every department using its own board, meeting reports, and tracking databases, one for bugs (38 items) and one for feedback (20 items). Both databases recorded status, component (for example UI/UX, Gameplay, Level), priority (from Critical to Low), severity (from Blocker to Trivial) and a description. Code was versioned on GitHub, managed with Fork. The game was developed on Unity 6.2 (6000.2.12f1) using the Universal Render Pipeline. Google Workspace was used for documentation (GDD, Art Bible, technical documentation).

## Challenges and decisions

### A rough start: two concepts out of brief

- **Situation:** during the first week, the teachers rejected two concepts because they were outside the brief: an autoscroller with random events as minigames, and an arcade cabinet with several games.
- **Options considered:** the two rejected concepts, and a new direction. The team wanted the robot as the mascot but had no clear concept around it yet.
- **Decision:** the team opted on a post-apocalyptic world built around the robot. Within that setting I proposed the Stealth game and the Ninja game, which fit the world particularly well.
- **Outcome:** FLANK was approved at the pitch.

### Player detected through walls in Stealth F

- **Situation:** my documentation established that walls block the drones line of sight. During development the player was detected through walls. The vision cone was a trigger mesh that passed through every object.
- **Options considered:** I proposed using raycasts to check what stood in front of the drone, activating the game over screen if it was the player. The programmers proposed using Unity's event system and the trigger mesh to detect any obstacle between the two.
- **Decision:** the team went with the event-based solution, as my solution could raise performance issues. The programmers implemented it.
- **Outcome:** the feature needed several iterations to be perfected and was finished in the Beta.

### Stealth F too easy in Alpha

- **Situation:** I already felt Stealth F was too easy. Testers agreed. While giving mostly positive comments on the idea and execution, they asked for longer levels.
- **Options considered:** longer levels, or keep levels short and raise the difficulty through enemy density and positioning. I wanted levels to stay short (under 30 seconds for the fastest players) to fit the "bite-sized" mobile feel.
- **Decision:** adding about 60% more enemies while also sligthly lengthening the levels. I also added narrower passages between walls and vision cones, to make it harder for the player to squeak by drones. During the Beta, I judged the enemies' vision range too short and extended it.
- **Outcome:** fast players finish a level in 30 seconds. Less experienced player needs a minute or longer. Feedbacls from the second playtest confirmed that the difficulty and length were just right.

### Last minute UI, Metrics and LiveOPS

- **Situation:** art assets for the quest screen, trophy room and trophy inspection arrived at the tail end of the project. Programmers were busy fixing bug and with optimization. UI and the Metrics/Live Ops had been assigned to two teammates.
- **Options considered:** asking the programmers to crunch, which was not realistic given their workload. Having designers implement the assets in Unity.
- **Decision:** the lead decided I would help in implementing the assets for the quest screen, trophy room and trophy inspection in Unity while a teammate built the rest of the UI. I also worked on Metrics and Live Ops to ensure they were finished for delivery.
- **Outcome:** UI work was completed two days before delivery. The cost was that Metrics and Live Ops were left for the last stretch. They were written in an hour on the day of delivery.

## Outcome

- All deliverables required by the brief were handed in. All milestones - Pitch, Alpha, Beta, Release - were met on time.
- The build respected the size limits. The APK was 64 MB of the 100 MB limit. It was tested on the reference phone thanks to the Academy.
- The final build had three minigames with multiple levels. Stealth F had six levels - five standard and one Special Operation. Trophies and the shop with free currency were implemented and fully working. Premium currency, social features and leaderboards were simulated, and documented in the project documentation.
- 38 bugs and 20 feedback items were tracked in Notion. Not all were implemented, as some got discarded after review.
- The Stealth F feedback item that was not implemented asked for the camera to move ahead of the player. We judged it a good idea but dropped it because of time constraints the programmers were under.

## What I learned

**What I would repeat.** I would keep talking and reviewing constantly with the lead designer about the features I owned while looking for improvements. I would run playtests as an iterative loop: every new session with different players taught me something new about the game.

**What I would do differently.** I would organize the work so that nothing important is left to the end. I had to step in at the last minute to finish the Metrics and Live Ops sections for delivery.

**A skill I developed.** Level design. I started with no idea how to build levels for a game. I iterated many times to find layouts compatible with the mechanics and systems I had designed. I ended with a result I was satisfied with, balancing different play styles.

**What it taught me about production.** This was my first project in a structured team, with a producer and department leads. Before it, I had worked in teams that delivered in one week to ten days like game jams. Here I learned the role of each team member and how to divide work between colleagues. I also learned that èriorities and deadlines across departments need firm confident leadership. Bottlenecks are a production worst enemy, and can easily block downstream work. In the producer role I took at the end of the academic year, I structured tasks and sprints sequentially so that work was always open when a task finished, while also adding some time for flexibility.

## Materials and links

- Gameplay screenshots and GIFs: main menu, Stealth F levels (to be added)

- Process screenshots: meeting reports, bug tracker, feedback tracker (to be added)

- Source, build and GDD: not public

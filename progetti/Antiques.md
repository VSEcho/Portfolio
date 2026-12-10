# Antiques - The Last Owner
 
> A first-person restoration simulator created by a team of 14 students. I worked as producer, managing the team at a high level, handling features and parts of the game development as a whole, while departments lead created the tasks for the single persone.
 
## Quick facts
 
| | |
|---|---|
| **Type** | Academic (Digital Bros Game Academy course project, Team 2) |
| **Genre / platform** | First-person restoration simulator, PC |
| **My role** | Producer |
| **Team** | 14 people: 6 designers (one of them acting as a producer), 4 programmers, 4 artists, with one lead for department |
| **Duration** | 5 May – 3 July 2026 |
| **Tools** | Unity 6.2 (6000.2.12f1, URP), GitHub with Fork, ClickUp, Google Workspace |
| **Links** | Source, build and documentation are not public. Only screenshots and GIFs can be shared (see Materials) |
 
## Context and goal
 
The professors issued the brief (Project #5, "Twister") on 5 May 2026, asking each team for a fully 3D first-person simulator for PC, built around a randomly assigned theme. The game had to include a twist, either a gameplay mechanic or a narrative motif. 

The brief set the technical constraints 
- URP and the new Input System
- FreeSounds or Creative Commons audio
- a tutorial inside the game

We had a tight milestone schedule: pitch on 12 May; pre-alpha on 21 May; alpha on 5 June; pre-beta on 15 June; beta on 23 June and release on 3 July 2026. The Academy ran two playtest sessions after the pre-alpha and the pre-beta. The goal for the project was delivering a playable build together with full documentation -GDD, pitch, walkthrough and trailer, art bible, 3D tech document and Steam page store Art and description.

Our theme was restorer. After two days of consultation, the team came up with the idea for Antiques - The Last Owner, a restoration game with paranormal elements: the player must help trapped ghost to find peace and a new home through a rite of exorcism. In the game, the player runs an antique restoration shop over six workdays. The gameplay is divided in three two-day cycles, one for each ghost. Every day a package arrives with an object to restore. On the first day of a cycle the object is possessed: the ghost blocks the restoration until the player traps it through a timed typing ritual. On the second day the player restores another object linked to the same ghost, with no ritual. While restoring the varius objects, the ghosts talk about their past and how the objects are connected to them. 
 
## My role and responsibilities
 
I was the producer and one of the six designers. Each department (design, art, programming) had a lead who assigned the tasks. My job was to connect the leads and to work directly with individual members in meetings.

**My own contribution**
 
- I built the general roadmap of the game in ClickUp, using the Gantt view.
- I handled communication between departments and coordinated all team meetings, writing the meeting notes into ClickUp documents.
- I created the feedback and bug tracking sheet in Google Sheets and analyzed every item that came into it.
- I made the call on the placeholder objects at alpha (see Challenges).
- In the last stretch before release, I worked alongside designers and artists to add the missing objects in Unity.
 
## Process and methodology
 
We worked in sprints, using a mix of Kanban and Scrum, the same approach as on FLANK. Each milestone worked as a sprint, with tasks to be completed by its end. I prepared the systems at higher level (like character, UI, VFX, etc...) and the department leads planned the specific, microlevel tasks. I structured the sprints sequentially, so that work was always open when a task finished, while leaving some time for flexibility.

The work flow between departments was a little tougher than last time, as we had multiple issues with the restoration mechanics. Designers wrote the documentation, prototyped some mechanics and prepared the mock Up for UI, while programmers built the final iterations for mechanics and systems, while always keeping an eye on documentation. Artists produced the core assets based on the GDD, but had a lot of freedom in decorating the shop with props based on their own taste and vision of what would fit in an antique shop.

Fixed standups took place every three days and lasted about 40 minutes. I coordinated all meetings, not only the standups, gathering feedbacks and informations about the state of the work for every team member. 
 
**Tools and how I used them:**
 
- **ClickUp:** the Gantt view held the roadmap, and the documents section held the meeting notes. The team also used it for task tracking. The macro-level task list had 19 tasks, from the pitch and the GDD through core mechanics, level construction, UI, sound, the save system, balancing and polishing, up to each milestone. All of them were marked completed at the end.
- **Google Sheets:** after the pre-beta playtest, 15 testers produced feedback that I logged in a sheet with four columns: the feedback text, its type (feedback or bug), a status (useful or ignored), and a planning field. In the planning field, "planned" meant the item was already on a department's list, "extra work" meant it had not been discussed before, and bugs were marked separately. I reviewed the feedback with the department leads. My rule of thumb was to mark as ignored the feedback that was too vague to act on, for example "the game is repetitive" (see Materials for the screenshots).

- **Google Docs:** the team used google docs to write documentation and the GDD. I helped in structuring the various sections and translating it from italian to english. 
 
 
## Challenges and decisions
 
### Limited and uneven time in the programming department
 
- **Situation:** Of the four programmers, two worked part-time and one commuted long distances, which took a large share of his time on public transport. The time available for the project was short and unevenly spread, so finding moments when the whole department could work together was difficult.
- **Options considered:** Giving different priorities to some tasks, mainly to protect the main loop.
- **Decision:** I set fixed working hours with the programmers, so that at least a couple of them could work together while the others worked asynchronously. I managed the work only at the macro level (milestones and major systems, see the task list in Materials and links), and the programmers organized their individual tasks themselves.
- **Outcome:** The programmers completed their tasks within the planned time, despite many difficulties. The game showed the same restoration bug more than once during the project.
 
### Alpha without the final objects
 
- **Situation:** At alpha, the objects to restore were not ready, and a placeholder cube stood in for them.
- **Options considered:** Adding the final object meshes at the last minute, or keeping the cube for the alpha.
- **Decision:** I decided to keep the cube. Adding the meshes at the last minute could have broken the restoration mechanic and made the game unplayable.
- **Outcome:** The alpha was delivered on time with the placeholder. The objects were integrated later (see the next challenge).
 
### Beta with phases that could not be tested end to end
 
- **Situation:** At beta, the phases after day two were not testable because some objects and tools were still missing.
- **Options considered:** None. We had already cut a lot of scope earlier in the project.
- **Decision:** Designers, artists and I added the missing objects in Unity until the end, taking care not to break the mechanics that already worked.
- **Outcome:** The missing content was integrated before the release deadline.
 
### Turning playtest feedback into work
 
- **Situation:** The pre-beta playtest produced a large amount of feedback and bug reports, with very different levels of detail.
- **Decision:** I separated bugs from feedback, marked each item as useful or ignored, and flagged whether it was already planned or extra work. I discussed the useful items with the department leads, and set aside vague ones.
- **Outcome:** The sheet logged 11 bugs and 43 feedback items. All the bugs were closed, along with about thirty of the feedback items.
 
## Outcome
 
The team met every milestone date, with compromises at alpha and beta as described above. The final build was delivered on time with some known bugs unfixed. On some objects the restoration tools were harder to use proprerly than on others because of their geometry, which made it easy to make mistakes.
 
The professors' feedback was generally positive, though they pointed out that progressing through the game was difficult in some places. The course did not assign a grade.
 
## What I learned
 
**What I would repeat.** I would keep the fixed meetings and the way we arrived at fixed working hours with the programmers, which allowed us to meet our deadlines right on time.
 
**What I would do differently.** I would change three things. Early in the project I had a disagreement with a designer about how documentation was written, and I raised it without enough tact: the mistake was mine, and I would handle it with more care. I would also be more demanding with the programmers, who rarely updated their tasks in ClickUp. Finally, I would call more meetings, even when not everyone could attend, to keep the whole group updated and motivated more often.
 
**A skill I developed.** Time management, closely tied to the programming department challenge: planning around the limited and uneven hours people actually had.
 
**What it taught me about production.** A large part of the producer role is how you communicate things to your teammates. I learned to act as a bridge between the misunderstandings of the different departments, while respecting the sensibilities of everyone in the group.
 
## Materials and links
 
- Gameplay screenshots and GIFs (to be added)
 
- Process screenshots: roadmap (Gantt view in ClickUp), macro-level task list in ClickUp, feedback and bug tracking sheet in Google Sheets (to be added)
 
- Source, build and GDD: not public
 
- Part of the project documentation (the art and programming folders on the team Drive) is no longer available.

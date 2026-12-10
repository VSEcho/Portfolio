# Antiques - The Last Owner
 
> A first-person restoration simulator built by a team of 14 at Digital Bros Game Academy, where I worked as producer.
 
## Quick facts
 
| | |
|---|---|
| **Type** | Academic (Digital Bros Game Academy course project) |
| **Genre / platform** | First-person restoration simulator, PC |
| **My role** | Producer |
| **Team** | 14 people: 6 designers (including me), 4 programmers, 4 artists, with one lead per department |
| **Duration** | 5 May – 3 July 2026 (brief launch to release) |
| **Tools** | ClickUp, Google Sheets, Unity |
| **Links** | Source, build and documentation are not public. Only screenshots and GIFs can be shared (see Materials) |
 
## Context and goal
 
The academy brief (Project #5, "Twister") asked each team for a fully 3D first-person simulator for PC, built around an assigned theme and a twist, either a gameplay mechanic or a narrative one. Our theme was restorer. Our twist was a ritual and the presence of ghosts.
 
In the game, the player runs an antique shop over six workdays, organized in three two-day cycles, one for each ghost. Every day a package arrives with an object to restore. On the first day of a cycle the object is possessed: the ghost blocks the restoration until the player traps it through a timed typing ritual. On the second day the player restores another object linked to the same ghost, with no ritual.
 
The brief set the technical constraints (URP, the new Input System, Creative Commons audio, a tutorial inside the game) and a milestone schedule: pitch on 12 May, pre-alpha on 21 May, alpha on 5 June, pre-beta on 15 June, beta on 23 June and release on 3 July 2026, with playtest sessions after the pre-alpha and the pre-beta. Shipping meant delivering a playable build together with the documentation the brief required (GDD, pitch, walkthrough and trailer, art bible).
 
## My role and responsibilities
 
I was the producer and one of the six designers. Each department (design, art, programming) had a lead who assigned the tasks. My job was to connect the leads and to work directly with individual members in meetings.
 
- I built the general roadmap of the game in ClickUp, using the Gantt view.
- I handled communication between departments and coordinated all team meetings, writing the meeting notes into ClickUp documents.
- I created the feedback and bug tracking sheet in Google Sheets and analyzed every item that came into it.
- I made the call on the placeholder objects at alpha (see Challenges).
- In the last stretch before release, I worked alongside designers and artists to add the missing objects in Unity.
 
Task assignment belonged to the department leads, not to me.
 
## Process and methodology
 
We worked in sprints, using a mix of Kanban and Scrum, the same approach as on FLANK. Fixed standups took place every three days and lasted about 40 minutes. I coordinated all meetings, not only the standups. I structured tasks and sprints sequentially, so that work was always open when a task finished, while leaving some time for flexibility.
 
**Tools and how I used them:**
 
- **ClickUp:** the Gantt view held the roadmap, and the documents section held the meeting notes. The team also used it for task tracking. The macro-level task list had 19 tasks, from the pitch and the GDD through core mechanics, level construction, UI, sound, the save system, balancing and polishing, up to each milestone. All of them were marked completed at the end.
- **Google Sheets:** after the pre-beta playtest, about 15 testers produced feedback that I logged in a sheet with four columns: the feedback text, its type (feedback or bug), a status (useful or ignored), and a planning field. In the planning field, "planned" meant the item was already on a department's list, "extra work" meant it had not been discussed before, and bugs were marked separately.
 
I reviewed the feedback with the department leads. My own rule was to mark as ignored the feedback that was too vague to act on, for example "the game is repetitive".
 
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
 
The team met every milestone date, with compromises at alpha and beta as described above. The final build was delivered on time. Some known bugs remained at release, and on some objects the restoration was harder than on others because of their geometry, which made it easy to make mistakes.
 
The professors' feedback was generally positive, though they pointed out that progressing through the game was difficult in some places. The course did not assign a grade.
 
## What I learned
 
**What I would repeat.** I would keep the fixed meetings and the way we arrived at fixed working hours with the programmers, which allowed at least a couple of them to work together while the others worked asynchronously.
 
**What I would do differently.** I would change three things. Early in the project I had a disagreement with a designer about how documentation was written, and I raised it without enough tact: the mistake was mine, and I would handle it with more care. I would also be more demanding with the programmers, who rarely updated their tasks in ClickUp. Finally, I would call more meetings, even when not everyone could attend, to keep the whole group updated more often.
 
**A skill I developed.** Time management, closely tied to the programming department challenge: planning around the limited and uneven hours people actually had.
 
**What it taught me about production.** A large part of the producer role is how you communicate things to your teammates. I learned to act as a bridge between the misunderstandings of the different departments, while respecting the sensibilities of everyone in the group.
 
## Materials and links
 
- Gameplay screenshots and GIFs (to be added)
 
- Process screenshots: roadmap (Gantt view in ClickUp), macro-level task list in ClickUp, feedback and bug tracking sheet in Google Sheets (to be added)
 
- Source, build and GDD: not public
 
- Part of the project documentation (the art and programming folders on the team Drive) is no longer available.

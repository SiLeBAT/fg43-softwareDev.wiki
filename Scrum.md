# Introduction
Detailed here are the specifics of our Scrum.  For a general introduction check out here: https://en.wikipedia.org/wiki/Scrum_(software_development)#Sprint

The software team operates over one Sprint cycle, combining the development of both the mibi-portal and the fcl-portal.
The cadence is set to 2,5 weeks, staring on a Friday with the Sprint Planning meeting and ending on a Wednesday two and a half weeks later with the Sprint Review and Retrospective.
A developer working full-time should therefore manage approximately 72 man-hours of work during one sprint (assuming a daily focus of 6 hours).

# Roles
|Project|Product Owner (PO)|Scrum Master (SM)|Development Team (Devs)|
|-------|-------------|------------|----------------|
|MiBi-Portal|AF|DT|AF, IG|
|fcl-Portal|MG|DT|MG, DT, BL, MR, AF|

# Events

## Grooming 
* Go through Tickets in the New Issues lane and groom. During the grooming process, the ticket details are discussed and enough information regarding the desired feature is gathered to allow for the developers to estimate the feature.
* Tickets in New Issues are then moved and prioritized by the Product owner to it's appropriate place in the Product Backlog (PB). That is the ordering of tickets in the PB is determined by the Product owner.
* Tickets in the Bug and Technical Backlog are prioritized.
* Tickets in the Product, Bug and Technical Backlog are estimated using Planning poker.
* The goal of the grooming is to have a full enough PB to cover ~2 Sprints.

## Sprint Planning 
* Once the Product Backlog is sufficiently full (~2 Sprints), tickets for one Sprint are moved into the Sprint Backlog and assigned to the developers.
* If need be, a Story ticket can be sub-divided into technical subtasks.
* Some tickets (decided during the planning) from the Bug and Technical Backlog are also moved to the Sprint Backlog and assigned to a developer.

## Daily Scrum (Mon, Wed, Fri @13:00)
* What did I complete yesterday that contributed to the team meeting our sprint goal?
* What do I plan to complete today to contribute to the team meeting our sprint goal?
* Do I see any impediment that could prevent me or the team from meeting our sprint goal?

## Sprint Review
1. Everyone gathers in font of a computer with ZenHub open.

2. Create a new Sprint (milestone in ZenHub)

3. A Developer from the project takes command of the computer

4. For each ticket Developer worked on in the DONE lane:
   1. Open ticket.
     Sanity Check: Is the ticket assigned to the current Sprint?
     Is the ticket assigned to the right Release?
     Has the ticket been estimated?
     If not fix these errors if necessary.

   2. Provides context for the ticket and shows the functionality on the appropriate QA Server.

   3. The Product Owner approves or disapproves of the functionality.
     If the Product Owner disapproves, Developer creates a new ticket with an appropriate heading and place the ticket at the bottom of the 
     NEW ISSUES lane.

   4. Close the Ticket
5. Once Developer has closed all her/his tickets in the DONE lane, control of the computer passes to the next Developer in the project.
The next Developer proceeds as described above (Step 3).
Once all Developer have presented their work, the DONE lane should be empty.

6. A Tester from the project takes command of the computer

7. For each ticket assigned to Tester in the REVIEW/QA lane, briefly discuss reasons
for not finishing QA in order to identify bottlenecks in the process of underlying structural problems in the workflow.
Dependent on circumstances deal with the ticket appropriately (Is it no longer necessary - just close it. Should the review still take place - move the ticket to a new Sprint etc.)
**Amend the Tickets Milestone attribute and Release attribute as necessary.**

8. Once Tester has amended all her/his tickets in the REVIEW/QA lane, control of the computer passes to the next Tester in the project.
The next Tester proceeds as described above (Step 6).
Repeat until all tickets in the REVIEW/QA lane have been amended.

9. A Developer from the project takes command of the computer

10. For each ticket assigned to Developer in the CODE REVIEW lane, briefly discuss reasons
for not finishing CR in order to identify bottlenecks in the process of underlying structural problems in the workflow.
Dependent on circumstances deal with the ticket appropriately (Is it no longer necessary - just close it. Should the code review still take place - move the ticket to a new Sprint etc.)
**Amend the Tickets Milestone attribute, Release attribute as necessary.**

11. Once Developer has amended all her/his tickets in the CODE REVIEW  lane, control of the computer passes to the next Developer in the project.
The next Developer proceeds as described above (Step 9).
Repeat until all tickets in the CODE REVIEW lane have been amended.

12. A Developer from the project takes command of the computer

13. For each ticket assigned to Developer in the IN PROGRESS lane, briefly discuss reasons
for not finishing coding in order to identify bottlenecks in the process of underlying structural problems in the workflow.
Dependent on circumstances deal with the ticket appropriately (Is it no longer necessary - just close it. Is the code change still necessary - move the ticket to a new Sprint etc.)
**Amend the Tickets Milestone attribute, Release attribute as necessary.**

14. Once Developer has amended all her/his tickets in the IN PROGRESS  lane, control of the computer passes to the next Developer in the project.
The next Developer proceeds as described above (Step 12).
Repeat until all tickets in the IN PROGRESS lane have been amended.

15. Product Owner from the project takes command of the computer

16. For each ticket in the SPRING BACKLOG lane, Team briefly discusses if the ticket is still a priority against the other
Backlog items and act accordingly (Either keep the Ticket in the SPRING BACKLOG  or move back to the PRODUCT/BUG/TECHNICAL BACKLOG )
**Amend the Tickets Milestone attribute, Release attribute as necessary.**

17. Once Product Owner has clarified the position of each ticket in the SPRINT BACKLOG, the sprint should be closed:
Go to Reports, Burndown report and select: Close this Milestone.
SANITY CHECK: Are Milestone Start and Due dates properly set?

18. Repeat the Steps 3 - 13 with the remaining Project.

19. Proceed to the Sprint Retrospective.

## Sprint Retrospective
* Sprint Retrospective: What went well during the sprint? What did not go well? What could be improved for better productivity in the next sprint?

## Board lanes

### New Issues
* Tickets: User Stories, non-technical Tasks
* Created by: Product Owner
* Grooming: 
  * Discussed, estimated, prioritized
  * Splitted in sub User Stories if necessary
  * Moved to: Product Backlog by Product Owner

### Bug Backlog
* Tickets: Bug tickets
* Created by: Product Owner, Developers
* Grooming: Discussed, estimated, prioritized
* Sprint Planning:
  * Moved to: Sprint Backlog by Developers
  * Assigned to a developer

### Technical Backlog
* Tickets: Refactoring Tickets, technical Tasks
* Created by: Developers
* Grooming: Discussed, estimated, prioritized
* Sprint Planning:
  * Moved to: Sprint Backlog by Developers
  * Splitted in sub tasks if necessary
  * Assigned to a developer

### Product Backlog
* Tickets: User Stories
* Sprint Planning:
  * Moved to: Sprint Backlog by Developers
  * Splitted in sub tasks if necessary
  * Assigned to a developer

### Sprint Backlog
* Tickets: User Stories, Bugs, Refactoring Tickets, Tasks, Sub Tasks
* Moved to: In Progress by Developers

### In Progress
* Tickets: User Stories, Bugs, Refactoring Tickets, Tasks, Sub Tasks
* Moved to: Review by Developers

### Review
* Tickets: User Stories, Bugs, Refactoring Tickets, Tasks, Sub Tasks
* Moved to:
  * User stories, Bugs to QA by Developers
  * Refactoring Tickets, Tasks to Done by Developers
  * Sub Tasks to Closed by Developers

### QA
* Tickets: User Stories, Bugs
* Moved to: Done by Testers

### Done
* Tickets: User Stories, Bugs, Tasks, Refactoring Tickets

## Open Points
* Story points or hours for estimation?
* Definition of Done needed? 
* Definition of Ready needed?
* Acceptance criteria needed?
* Releases and Release Backlog
* Lost Thursday (2 Grooming sessions: fcl & mibi? Bug Triage?)
* Should Sprint Goals be defined?
* Should we add a documentation lane for modifying or add wikis and docs?
* Should we split Sprint planning in first Part with Product Owner (Picking tickets) and second part without Product Owner (Create Sub Tasks, Assign Developers to Tickets)?
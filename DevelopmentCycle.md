<!-- Name: DevelopmentCycle -->
<!-- Version: 7 -->
<!-- Author: miguel -->
## Overview
HemeLB's development process is based on agile methods. We use concepts from Scrum and eXtreme Programming. Development is managed with a central repository of tickets (product backlog: user stories, bug reports, etc.) and an iterative process of ticket triage and short development cycles, namely sprints (2 week long).

## Ticketing
We use Trac to keep a centralised product backlog. We aim at managing all HemeLB related activities as Trac tickets. This includes coding-related activities (bugs, proposed improvements, and user stories) as well as grant and paper writing and any other activity that may benefit from the environment. Whenever possible, tickets should have a concise description of the task and a clear measure of accomplishment. New tickets are created `Unscheduled` and will be included in a future sprint if considered priority in a planning meeting.

Once a ticket has been assigned to a sprint, a single developer will be responsible for it. Work in the ticket is done in an incremental manner with as many commits and code reviews as needed. See wiki:HowToUseTracWithHemeLB for a description of the code review process.

## Planning meeting
At the beginning of each sprint, a planning meeting is held to decide which tickets from the backlog are included in the new sprint (ticket triage). This is based in short- and mid-term HemeLB collective and individual goals. Ideally, management is represented in the meeting so their input can be brought in.

## Sprint
A sprint is the basic development cycle unit. Ideally, it is two week long in duration. Each developer gets assigned a number of tickets in the planning meeting. Developers aim at having completed them by the end of the sprint. No new tickets are brought in mid way through the sprint.

If during the sprint, a developer realises that the initial ticket allocation is overambitious, tickets can be reassigned to another developer or unscheduled. Developers are expected to develop the experience necessary to come up with realistic allocations at the planning meeting.

## Scrum master
Each sprint has a scrum master assigned. This role is taken by one of the developers in a round robin fashion. The main tasks for the scrum master are: ensure that daily scrum happens, write the sprint report, and more generally take responsibility for the success of the sprint. 

## Retrospective meeting
A retrospective meeting is held at the end the sprint. Sprint success is evaluated in terms of sprint goals achievement. Things that went well or can be improved are also identified and discussed. This exercise is the base for the sprint report.

## Sprint report
A sprint report summarising the outcome of the sprint is produced at the end of it by the scrum master. Ideally, it includes the list of sprint goals and the progress made. Examples in SprintReports. The report should be send to management as soon as possible after the end of the sprint.

## Daily scrum
A 5 min. standup meeting in held everyday at 11am, either face to face or on Skype. Developers briefly summarise their progress since the last scrum meeting and state what they are planning to do until the next one. Tasks blocking developers should be identified and whenever possible addressed.

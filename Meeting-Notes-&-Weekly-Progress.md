Meeting Notes & Weekly Progress


This page documents our team’s meetings, discussions, and overall progress throughout Project Part 2 of the Event Lottery System.
Attendees: Siya, Aymone, Vasu, Yashit, Pavan, Krishika
Platform: Zoom
Duration: - 1 hour

 Agenda:

Review progress on all deliverables (CRC cards, UI mockups, storyboard, product backlog).
Confirm consistency between documents.
Discuss submission procedure and GitHub structure.
Address any pending questions from the TA.


 Key Discussion Points:
Ensured all CRC cards covered responsibilities, collaborators, and relevant classes.
Reviewed all UI mockups and storyboards to confirm alignment with project requirements.
Agreed to differentiate between organizer, attendee, and admin roles in the storyboard only, not in UI mockups (per TA advice).
Verified that all PDFs would be uploaded under a single /docs folder in the GitHub repo.
Decided to record meeting summaries and design choices in the Wiki for TA review.


  Decisions Made:


UI mockups and storyboard finalized by Vasu and Yashit.
Product backlog finalized by Pavan and Krishika.
CRC cards finalized by Siya and Aymone.
Siya will upload all PDFs and create the README.md file.
Vasu will structure the Wiki and add links to deliverables.


 Pair Meetings


Vasu & Yashit:
Collaborated multiple times during the week to refine Figma UI screens and connect each storyboard transition.
Ensured that navigation arrows and layout flow matched the app’s functional description.


Aymone & Siya:
Worked together to define all class responsibilities and collaborators for CRC cards.
Reorganized some classes for clarity (e.g., splitting Event and Lottery System).
Siya formatted and exported the final CRC PDF.


Pavan & Krishika:
Created the product backlog using user stories divided by user roles.
Added story points, risk levels, and release notes for the checkpoint.
Confirmed all requirements matched the project outline.


 Ongoing Communication

Discord & TA Questions:
Asked whether role-specific UI mockups were required — TA confirmed it’s only needed in the storyboard.
Asked if team discussions should be documented — TA confirmed to use the Wiki for this.
Confirmed that all project files must be self-contained in GitHub, not Google Docs.


Group Chat:
Maintained daily communication to share progress, check on each other’s parts, and give feedback.
Shared screenshots of mockups and snippets of CRC drafts for team review.
Used group chat to remind about deadlines and small updates.

### Team Neeting @ 7 Nov Notes (Joined by Vasu, Siya, Yashit, Krishika):
We met together to work on our code for project part 3. We implemented features, made sure the code was working and pushed the final code for project part 3. 

### Team Meeting @12 Nov Notes:
We talked about dividing our roles for the project. Everyone will now work on a particular functionality in the app and will be responsible for coding that feature, creating xml for it, java docs etc.
1. Pavan is working on Explore Events Page.
2. Vasu on Notifications
3. Krishika on Event Poster
4. Siya on Profile icon
5. Yashit on Upcoming/past events toggle.

We'll start working on it right away, and should be done ideally by sunday evening. We'll meet again on Sunday and check on the progress.

Team Meeting Notes (Chronological Summary)
Team Meeting @ 12 Nov (4:30 PM – 5:00 PM)
Attendees: Siya, Krishika, Pavan, Vasu
We aligned on the MVP feature list and clarified the responsibilities for each member. We reviewed the basic app flow and finalized the structure for the Explore Events and Create Event pages. We also discussed early UI changes that needed to be made before implementing backend functionalities. Everyone shared their blockers and we set goals for the upcoming week.

Team Meeting @ 17 Nov (8:00 PM – 9:00 PM)
Attendees: Pavan, Siya, Krishika, Vasu
We further talked about our progress on the project including issues and concerns. We discussed our plan of action for implementing the next set of features. We planned to meet again on Nov 18 and work on the project together.

Team Meeting @ 18 Nov (5:30 PM – 8:00 PM)
Attendees: Pavan, Siya, Krishika, Vasu, Yashit, Aymone
We continued discussing project progress, issues, and concerns. Pavan needed help with the Explore Events page, so he and Siya worked together on layout fixes and event card rendering. The rest continued implementing their assigned components. We also reviewed the new Firebase structure and adjusted our code accordingly.

Team Meeting @ 20 Nov (Time Noted Earlier)
Attendees: Aymone, Siya, Krishika, Yashit, Vasu
We discussed ongoing progress and blockers. Siya and Krishika worked together on the lottery system implementation, focusing on ticket validation and draw logic. Pavan continued working on admin functionalities. Others kept working on UI integrations and logic for their assigned pages.


Team Meeting @ 21 Nov (Friday, 5:00 PM)
Attendees: Team Members Available
We reviewed the app navigation flow and fixed minor UI inconsistencies between pages. We updated the Firestore rules to support new data fields. Yashit shared updates on geolocation research, and we refined the plan for integrating the user's live location with event distance filtering. We also revisited the Git branching strategy to keep the repo clean.


Team Meeting @ 25 Nov (4:00 PM – 5:00 PM)
We further discussed progress and concerns. We finalized our plan for the next features.
• Yashit continued implementing the geolocation feature.
• Aymone worked on profile functionalities such as editing user info and profile picture updates.
• Others worked on integrating frontend UI with Firestore queries.
We scheduled a follow-up meeting for Nov 27.


Team Meeting @ 27 Nov (10:00 AM – 10:45 AM)
We discussed current blockers and validated our progress towards the final deliverables. Pavan was working on test cases and setting up unit tests for major components. Other team members continued polishing their features. We also reviewed the event creation workflow to ensure consistency.

Team Working Session @ 27 Nov (11:00 AM – 4:00 PM)
This was a longer working session focused on implementation.
• We collaborated on the Manage Event button—ensuring only event creators can see and access management options.
• Added UI for editing event details and updating event status.
• Fixed bugs related to asynchronous Firestore reads that caused delays in loading event data.
• Improved navigation from event details → manage event → update confirmation screen.
Everyone contributed to debugging and refining the flow to make the feature fully functional.


Team Meeting @ 29 Nov
Attendees: Yashit, Krishika, Siya, Vasu, Pavan, Aymone
We discussed progress and focused mainly on geolocation and event management integration. Yashit shared updates about the relocation/geolocation logic and how user coordinates should be fetched and stored. As a team, we worked on merging the Manage Events feature with the Geolocation feature to ensure compatibility and smooth navigation. We also resolved merge conflicts and tested the combined functionality to confirm that event filtering and event management buttons worked correctly across devices.
Team Meeting @ 30 Nov


Attendees: Full Team
We discussed remaining tasks before final submission and aligned on all deliverables. The main topics included:
• Reviewing and writing test cases for core functionalities
• Completing SNFROIS tests to ensure proper UI interaction and behaviour
• Updating the UML diagrams to reflect recent architectural changes
• Refining the Storyboard to match the final user flow
• Updating the Product Backlog and ensuring all items were either completed or properly documented
• Verifying that the app meets all required implementation and rubric expectations

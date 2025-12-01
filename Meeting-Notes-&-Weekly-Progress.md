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

Team Meeting Notes 
Team Meeting @ 12 Nov (4:30 PM – 5:00 PM)
Attendees: Siya, Krishika, Pavan, Vasu
We went over the MVP features and made sure everyone understood their responsibilities. We also walked through the basic app flow and finalized how the Explore Events and Create Event pages should look. Some early UI adjustments were identified before we could start backend work. Everyone shared what they were stuck on, and we set small goals for the coming week.


Team Meeting @ 17 Nov (8:00 PM – 9:00 PM)
Attendees: Pavan, Siya, Krishika, Vasu
We checked in on our progress and talked through any new issues that had come up. We also planned out the next set of features we wanted to implement. By the end, we decided to meet again on Nov 18 and continue working together.


Team Meeting @ 18 Nov (5:30 PM – 8:00 PM)
Attendees: Pavan, Siya, Krishika, Vasu, Yashit, Aymone
We continued reviewing everyone’s updates and challenges. Pavan needed help with the Explore Events page, so he and Siya worked on improving the layout and getting the event cards to render properly. The rest of the team kept working on their parts, and we also took some time to look at the updated Firebase structure and made changes to match it.


Team Meeting @ 20 Nov
Attendees: Aymone, Siya, Krishika, Yashit, Vasu
This meeting focused on ongoing issues and next steps. Siya and Krishika worked together on the lottery system, mainly on ticket validation and how the draw should work. Pavan continued with the admin features, and others worked on UI connections and logic needed for their pages.


Team Meeting @ 21 Nov (Friday, 5:00 PM)
Attendees: Team members available
We reviewed the navigation flow for the app and fixed a few visual inconsistencies. We also updated our Firestore rules to support new fields added earlier. Yashit gave an update on the geolocation work, and we clarified how event distance filtering would be handled. We also revisited our Git workflow to avoid clutter and keep the branches organized.
Team Meeting @ 25 Nov (4:00 PM – 5:00 PM)
We continued discussing progress and decided on what to focus on next.
• Yashit worked on the geolocation feature.
• Aymone worked on the user profile section, including editing profile details and profile pictures.
• The rest of the team continued connecting UI components to Firestore data.


Team Meeting @ 23 Nov
The team met to check in on everyone’s progress and go over a few UI issues that had come up. Most of the discussion focused on the Explore Events and Event Details pages, making sure they looked consistent across different screen sizes and devices. We also walked through the navigation flow from the home page to individual event actions to make sure it felt smooth. Everyone shared what they planned to complete before the next meeting so we could keep things moving.


Team Meeting @ 24 Nov
In this meeting, we spent time making sure the backend and frontend were aligned. We reviewed our Firestore collections and confirmed which fields were needed for the lottery feature, event editing, and the geolocation work. We also talked about cleaning up unused code and reorganizing some of the files so the project structure would be easier to maintain. Before wrapping up, we reviewed a few unfinished UI areas, especially around the profile editing and event creation pages.


Team Meeting @ 25 Nov (4:00 PM – 5:00 PM)
We continued discussing our progress and clarified what still needed to be completed for the upcoming deadlines. Yashit updated us on improvements to the geolocation feature, while Aymone continued refining the profile page and connecting it properly to Firestore. The rest of the team focused on wiring up UI components to the backend and fixing smaller layout issues. We also briefly talked about the documentation we would need later in the week and confirmed our plan to meet again on Nov 27.


Team Meeting @ 26 Nov
This meeting was mostly focused on polishing the work done so far. We spent time testing the latest features together, including the event creation flow and the updated profile components. A few delays in Firestore reads were causing screens to load slowly, so we discussed adding proper loading states and reorganizing some logic to fix it. We also reviewed pull requests to make sure everything matched the project’s style and structure. Before ending the meeting, we outlined what each person needed to finish before the longer work session scheduled for Nov 27.


We planned to meet again on Nov 27.
Team Meeting @ 27 Nov (10:00 AM – 10:45 AM)
We checked in on everyone’s current tasks and cleared up some blockers. Pavan focused on writing test cases and setting up unit tests. The rest of the team kept refining their features and we also reviewed the event creation workflow to make sure it was consistent across screens.


Team Working Session @ 27 Nov (11:00 AM – 4:00 PM)
This was a longer working session where we focused on implementation. We worked together on the Manage Event button so that only event creators could access the management options. We also added UI for editing event details and updating event status. Some Firestore delay bugs were fixed, and we improved the navigation flow between event details, manage event, and confirmation screens. Everyone pitched in to debug and clean things up.

Team Meeting @ 29 Nov
Attendees: Yashit, Krishika, Siya, Vasu, Pavan, Aymone
We mainly discussed geolocation and event management updates. Yashit explained the relocation/geolocation logic and how user coordinates would be handled. As a team, we merged the Manage Events implementation with the geolocation feature to make sure everything worked smoothly together. We also fixed merge conflicts and tested the combined changes to confirm that event filtering and management buttons behaved correctly on different devices.

Team Meeting @ 30 Nov
Attendees: Full team
This meeting focused on preparing for the final submission. We reviewed the remaining tasks and made sure everything was on track.
• We looked at the test cases and added missing ones.
• Completed SNFROIS tests to verify UI behaviour.
• Updated the UML diagrams to reflect recent changes.
• Refined the Storyboard to match the final app experience.
• Updated the Product Backlog and checked off completed items.
• Confirmed that the app met all required implementation details for the project.

Attendees: Full Team
We discussed remaining tasks before final submission and aligned on all deliverables. The main topics included:
• Reviewing and writing test cases for core functionalities
• Completing SNFROIS tests to ensure proper UI interaction and behaviour
• Updating the UML diagrams to reflect recent architectural changes
• Refining the Storyboard to match the final user flow
• Updating the Product Backlog and ensuring all items were either completed or properly documented
• Verifying that the app meets all required implementation and rubric expectations

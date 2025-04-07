# Scenario
A Day in the Life of Noah
Morning
Noah opens their laptop to finalize plans for an upcoming road trip. The trip has been on the calendar for weeks, but the details still feel a bit scattered. There are hotel reservations saved in an email, notes about restaurants scribbled in a notebook, and a vague list of stops stored on Noah’s phone.

Scrolling through emails, Noah mutters, “Where did I put that confirmation number?” After a few minutes of searching, it turns up—but the process has already eaten into the morning.

Late Morning
Noah takes a coffee break and opens a map app to double-check the driving route. It seems straightforward, but some of the stops feel a bit out of the way. Noah wonders if there’s a better way to organize everything into a single plan, something that lists the destinations day by day.

A coworker mentions using an online planner for trips, but Noah shakes their head. “I don’t want to sign up for another app. I just need something simple to keep my stops in order.”

Lunch
At lunch, Noah scrolls through restaurant reviews for one of the planned stops. A few options sound promising, but there’s no easy way to save them for later. A napkin becomes the default solution, with a hastily scribbled list of “pizza,” “tacos,” and “coffee.”

Noah laughs at the growing stack of random notes. “This isn’t helping.”

Afternoon
Noah gets a call from a travel buddy, asking about the itinerary. “When are we supposed to check in at the hotel again?” they ask. Noah flips through papers and opens the notes app on their phone but can’t find the exact time. “I’ll check and text you later,” Noah says, trying not to sound annoyed.

After the call, Noah adds another sticky note to the pile: “Consolidate trip details.”

Evening
Sitting at the dining table, Noah looks at the scattered notes, emails, and screenshots. There’s a list of stops, some vague restaurant ideas, and hotel details—but it’s all fragmented. The excitement for the trip is turning into stress, but Noah doesn’t have the energy to fix it tonight.
***
# Business Requirement

Create a simple, centralized, and lightweight trip planning assistant in the form of a console application using .NET 8. The tool should help users like Noah consolidate all trip-related information into one place without requiring internet access, sign-ups, or complex installations.

The app should allow users to:
- Organize hotel booking details
- Save and categorize restaurant ideas
- Plan trip stops in order
- Review a full itinerary
- Share the itinerary easily with others


***
# Use Cases

- UC1: Add and View Hotel Details
    - [FR1: Add/Edit/Delete hotel details (🔴 High)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/1)
    - [NFR1: Should not require sign-in (🔴 High)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/6)
    - [NFR2: Should be easy to navigate via console prompts (🟡 Medium)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/7)

- UC2: Add and View Restaurant Ideas
    - [FR2: Add/Edit/Delete restaurant suggestions (🟡 Medium)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/2)
    - [NFR1: Should not require sign-in (🔴 High)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/6)
    - [NFR2: Should be easy to navigate via console prompts (🟡 Medium)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/7)

- UC3: Manage Trip Stops
    - [FR3: Add/Edit/Delete trip stops (🔴 High)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/3)
    - [NFR1: Should not require sign-in (🔴 High)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/6)
    - [NFR2: Should be easy to navigate via console prompts (🟡 Medium)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/7)

- UC4: Generate Trip Itinerary
    - [FR4: View itinerary (🔴 High)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/4)
    - [NFR2: Should be easy to navigate via console prompts (🟡 Medium)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/7)

- UC5: Share Itinerary
    - [FR5: Export itinerary as text (🟡 Medium)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/5)
    - [NFR2: Should be easy to navigate via console prompts (🟡 Medium)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/7)
    - [NFR3: Should save file in common text format (e.g., .txt) (🟢 Low)](https://github.com/Drthrasher84/CS690-Project-NoahTripPlanner/issues/8)

***
# Constraints

- Must use .NET 8
- Must be a console application 

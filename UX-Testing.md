Here we will document our user testing, this comes from the HCI part of the course where we learnt how to form tests based on job stories and ask participants to complete them and provide notes and feedback.
Scenarios have been based on User Stories and links to stories have been noted.
Success Criteria are based on each User Stories own acceptance criteria.

# User Test Consent Script
## Introduction:
"Thank you for participating in my development testing. It will take about 10-15 minutes. I'm testing my meal logging interface, not you. Please attempt the tasks however you see fit, there are no right or wrong answers."
## Action:
“I will ask you to complete 4 tasks in relation to the meal logging app (e.g. log. a meal). I will note how long it takes you to complete each task and write down any observations I have or comments you have.”
“No recording will be made.”
## Data:
- “All data will be stored on a local public git repository on my laptop.”
- “Only myself, my team, and module teaching staff with see the data.”
- “Data will be stored until the end of Semester 2 (Jul 2026).”

## Rights:
( Wait for verbal confirmation for each point to ensure participant understands)
- “Your participation is voluntary and you have the right stop at any time without giving a reason.”
-  “Have I explained the purpose clearly?”
-  “Your data will be anonymous. I'll use a code (like P1) instead of your name.”
- “I may take screenshots and notes. I'll remove any identifying information.”
- “Do you consent to participate?”

## Opt-Out Process:
If you change your mind about the evaluation, you can opt out at any time.
-	Email me at mkcm7139@leeds.ac.uk
-	Include the date of participation and pseudonym (if remembered)
-	I will delete all notes related to your session
-	I will confirm deletion via email

## Record consent time: [e.g. "P1: 30/11/25"]
(recorded in participant consent table below)
Participant Consent
Participant Number	Read consent script to the participant?	Date and time that consent was given:
P1	YES	20/03/2026 10:10
P2	YES	20/03/2026 10:33
 Limitations:
- Small sample

# Sprint-03: Log Meal Tests
## Task 1
Scenario: “You have just had breakfast, ‘50g Brown Bread, 25g Peanut Butter, 15g Honey’, and you want to log it in your meal diary
### Actions
-	Use the interface to enter the correct quantities and items to you meal
-	Log the meal entry
### Success Criteria
-	User should see confirmation message at the top
-	User should see the entry in their food diary

Target Time: <30 seconds

Linked to: US-01

## Task 2
Scenario: “Your nutritionist suspects you are eating too much beef, in your meeting with him you are asked to search your food diary for the last time you ate beef’
### Actions
-	Use the filters and/or search function in the diary
-	Read out the latest date that beef was consumed on
### Success Criteria
-	User should only see entries containing items with beef
-	User should see 3 entries
-	User should see most recent entry of 20/03/2026

Target Time: 15-25 seconds

Linked to: US-07
 
## Task 3
Scenario: “Your nutritionist is asking about the meals you ate the other day, 20/03/2026, you need to give him an insight into each meal you ate that day”
### Action:
-	Use the date filter to show only meals recorded ‘20/03/2026’
-	Click into each meal and share the macro breakdown of each with your nutritionist
### Success Criteria:
-	Sees 3 meals from 20/03/2006
-	Clicks on each
-	Describes macros for each meal

Target Time: 1-2 Minutes

Linked To: US-07

## Task 4
Scenario: “You are in a rush and have just eaten lunch, 100g bagel, 50g smoked salmon, 50g cucumber, you need to quickly log it on from home screen”
### Action:
-	User clicks ‘Log Meal’
-	Enters details for the meal
-	Saves the meal to diary
### Success Criteria:
-	User sees confirmation message
-	User sees entry in diary

Target Time: <30 seconds

Linked To: US-10
  
## Participant 1
### Details of Participant:
User used keyboard and mouse to access the app
### Notes:
- On Task 3 whenever they clicked on the meal and then back to diary it reset the filter, ‘I found it very frustrating when I had to re-enter the date filter every time’
- Ordering of foods when searching was very confusing, ‘I struggled to find the food I wanted when they popped up in weird orders’
### Timing & Confidence:
- Task 1: 27.42s, 4/5
- Task 2: 11.21s 5/5
- Task 3: 1:26.85s, 2/5
- Task 4: 22.93s 4/5
 
## Participant 2
### Details of Participant
User used keyboard and mouse to access the app
### Notes
Bread measured by gram was weird usually by slice, ‘bread, brown was required but didn’t show up when I typed brown bread’
-	Slices vary so difficult to normalise
-	Barcode scanner or similar database that myfitnesspal uses
- when I typed 'honey' Honey cereals came up before honey – it should be top , alphabetical over relevance
- Instead of pressing add button could make it so I could press enter or space
- Task 2 – Easy to find and use, no enter which I liked but didn’t understand date bar
- Task 3 – Calendar drop down instead of date typing (scroll through days and dates) remember date, typing was confusing, ‘better if I could click the whole card rather than the whole thing’, ‘I like the colours and information was clear on meal macros’, ‘no decimals for calories’ – pizza name was confusing said retail afterwards
- Task 4 – Food search is confusing, button is easy to log with button at the bottom of search bar, be able to change units litres for liquids, pounds and ounces for international audience
Different units for height, weight, grams etc.
### Timings and confidence 
- Task 1: 1:00.18, 4/5
- Task 2: 5.87, 5/5
- Task 3: 1:27.67 2/5
- Task 4: 42.91 3/5

|Tasks|	Target Time	|Mean Time	|Range of Times	|Target - Mean|
|------|:----------:|:-----------:|:--------:|:--------:|
|Task 1| 30     |43.80  |32.76	|-13.80|
|Task 2	|15	|8.54	|5.34	|6.46|
|Task 3	|1:15	|1:27.26|0.82	|-12.26|
|Task 4	|30	|32.92	|19.98	|-2.92|
	
# Changes based on feedback

1. Search algorithm has been improved through use of fuzzy search and points based prioritisation (room still for improvement) as suggested by P1 & P2 in Task 1
2. Decimals in calories has been removed from meal card overview as suggested by P2 in Task 3
3. Date drop down instead of typing date is available when calendar icon is clicked as suggested by P2 Task 3
4. Filters remain on even when clicking into meals and back as suggested by P1 Task 3

# MVP UX Testing
## Consent
All participants read consent script from top of page
## Record consent time: [e.g. "P1: 30/11/25"]
(recorded in participant consent table below)
Participant Consent
Participant Number	Read consent script to the participant?	Date and time that consent was given:
P1	YES	08/05/2026 10:16
P2	YES	08/05/2026 11:24
P3      YES     08/05/2026 11:41
 Limitations:
- Small sample

## Task 1
Scenario: "You have just heard of this app and want to register account as a new user and get your nutrition profile"
### Action:
- User registers an account
- User navigates to settings
- User enters required profile details
### Success Criteria:
- User sees confirmation

Target Time: 1-2mins

Linked To: US-09

## Task 2
Scenario" "You have just eaten one of your favourite and most regular meals, it is already in your favourites and you want to log that you have eaten it"
### Action:
- User Navigates to favourites page
- User clicks quick log meal
### Success Criteria
- User sees newly logged meal in diary

Target Time: <30 seconds

Linked To: US-03


## Task 3
Scenario: "You are a nutritionist starting your day and you want to comment on one of your clients meals from yesterday"
### Action:
- User logs in as professional
- User navigates to professional dashboard
- User navigates to client diary
- User comments on a meal
### Success Criteria:
- User sees client diary entries for the previous day

Target Time: <1 min

Linked To: US-04, US-06, US-20

## Task 4
Scenario: "You have just had a bad day in terms of your diet and want some reassurance from your nutritionist, message him letting him know"
### Action:
- User navigate to messages
- User writes a message to Lucas
- User sends message
### Success Criteria:
- User sees message appear in conversation

Target Time: <1 min

Linked To: US-20

## Task 5
Scenario: "You joined the app the other day and created an account but now it has logged you out, you want to log in to log a meal"
### Action:
- User logs in
- User logs their most recent meal
### Success Criteria:
- User gets confirmation
- User sees it in diary

Target Time: <1 min

Linked To: US-01, US-07

## Participant 1
### Details of Participant:
User used keyboard and mouse to access the app
### Notes:
- Task 4 when messaging my nutritionist I got confused how to as the button said reply but I was the one who most recently sent a message
- Task 5 the search food doesn't appear with the exact food I want it right at the top
### Timing & Confidence:
- Task 1: 1:01.13, 4/5
- Task 2: 17.38, 4/5
- Task 3: 26.25,  3/5
- Task 4: 46.97, 3/5
- Task 5: 34.04, 3/5

## Participant 2
### Details of Participant:
User used keyboard and mouse to access the app
### Notes:
- Task 2, link to favourites on the log meal screen
- Task 3, 'leave feedback' button on meal cards rather than going into a meal to leave a comment
- Task 4, Easy and understandable
- Task 5, email box for login too small, switching units (settings as well height etc.)
- Search feature has improved since last time, still some issues with rare items
### Timing & Confidence:
- Task 1: 1:46.40 4/5
- Task 2: 15.70 4/5
- Task 3: 45.29 2/5
- Task 4: 19.86 5/5
- Task 5: 40.92 4/5

## Participant 2
### Details of Participant:
User used keyboard and mouse to access the app
### Notes:
- Message to complete profile not clear, maybe put in box or notification like (flash) or take straight to it
- Task 3, Nutritionist can see addresses - shouldn't be the case. Should say food diary rather than view diary
- Task 4, struggled to see the reply button - couldnt see rest of conversation when writing message
### Timing & Confidence:
- Task 1: 1:54.71, 4/5
- Task 2: 8.65, 5/5
- Task 3: 1:22.01, 3/5
- Task 4: 53.09, 4/5
- Task 5: 1:04.84, 5/5

|Tasks|	Target Time	|Mean Time	|Range of Times	|Target - Mean|
|-------|:----------:|:-----------:|:--------:|:--------:|
|Task 1 |1 min 30    |1 min 34.08 seconds |53.58s |-4.08s |
|Task 2	|30 seconds  |13.91s |8.73s |16.09 |
|Task 3	|1 min       |51.18s |55.76s | 8.82s|
|Task 4	|1 min       |39.97s |33.23s |20.03s |
|Task 5 |1 min       |46.60s |30.80s |13.40s |

# Actions to complete from feedback
1. Remove client addresses from professional view
2. Move reply button to bottom of conversation and change to say message
3. Add leave feedback button to meal cards in professional view (this takes professional to comment page)

# Feedback Implemented
1. Removed client email address from professional view

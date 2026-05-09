Here you can find the User Stories & Acceptance Criteria for all of our personas.
These have been tracked in the Backlog of the project board, and each sprint is based off of User Stories to ensure features added have backing from personas.
The Acceptance Criteria will be used to form the tests for each sprint, e.g. if sprint 01 is backed by user stories 1,2,3 then the acceptance criteria for user stories 1,2,3 will be used for form the basis for the tests for sprint 01 such that it is sufficiently tested before being merged with the implementation branch

# User Stories and Acceptance Criteria

## Stephen

### US‑01: Quick Meal Logging
As a busy professional
I want to log meals in under 30 seconds
So that I can keep tracking my diet even on hectic days

### Acceptance Criteria

Given the user is on the meal logging screen
When the user logs a meal
Then

The meal can be logged in under 30 seconds
The meal is saved successfully
A confirmation message is shown
The meal appears immediately in the food diary




### US‑02: Meal Logging Notifications
As a busy professional
I want notifications reminding me to log my meals
So that I don’t forget to log them
### Acceptance Criteria

Given the user has enabled meal notifications
When it reaches the scheduled time
Then

The app sends a notification
Tapping the notification opens the meal logging screen




### US‑03: Save Frequent Meals
As someone with limited time
I want to save frequent meal presets
So that I can log regular meals faster
### Acceptance Criteria


Given the user has logged a meal


When they click Save Meal


Then the meal is saved to a list of saved meals


Given the user is logging a new meal


When they select a saved meal


Then

The meal is logged successfully
A confirmation message is shown
The meal appears in the food diary




### US‑04: Nutritionist Sync
As someone with a nutritionist
I want my food diary to sync automatically
So that I don’t need to manually share updates
### Acceptance Criteria


Given the user has linked their nutritionist


When a meal is logged


Then it appears in the nutritionist’s app


Given the device is offline


When the user logs a meal


Then the meal syncs once the device is back online



### US‑05: Weekly Summary
As someone who forgets to review progress
I want an automatic weekly summary
So that I can understand my patterns and improve
### Acceptance Criteria

Given the user has logged meals for at least one week
When the week ends
Then

A weekly summary is generated automatically
The summary is sent via notification
The summary includes patterns such as:

Meal frequency
Timing
Calories
Macro balance






### US‑06: Nutritionist Meal Comments
As someone working with a nutritionist
I want them to comment directly on my meals
So that I can learn and improve daily
### Acceptance Criteria


Given the user is linked to a nutritionist


When the nutritionist selects a meal


Then they can add a comment


Given a comment is added


When the user opens the meal entry


Then

The comment is visible
A notification is sent to the user




### US‑07: Search Food Diary
As someone who tracks meals regularly
I want to search and browse my diary
So that I can easily find past meals
### Acceptance Criteria


Given the user is on the food diary page


When they search or apply filters


Then only matching entries appear


Given the user selects an entry


When the entry loads


Then full meal details are displayed



### US‑08: Trend Charts
As someone trying to improve diet quality
I want weekly and monthly trend charts
So that I can see progress over time
### Acceptance Criteria

Given the user has logged at least 5 meals
When they open the Trends page
Then charts are shown for:

Calories
Macros
Meal frequency




### US‑09: Nutrition Score
As someone who wants simple guidance
I want a nutrition score
So that I know how well I’m doing
### Acceptance Criteria

Given the user has logged meals for a full week
When the weekly score loads
Then a score from 0–100 is displayed based on nutritional guidelines


## Jessie

### US‑10: Fast Food Logging
As a busy content creator
I want to quickly log food
So that I don’t interrupt my workflow
### Acceptance Criteria

Given I am on the home screen
When I choose “Log food”
Then

I can save a food in ≤ 30 seconds
Search + one confirmation is sufficient
Entries can be edited and deleted




### US‑11: Common Food Search
As someone who eats out often
I want common foods to be searchable
So that I don’t manually enter nutrition details
### Acceptance Criteria

Given a food name is entered
When search is used
Then a list of matching common foods appears


### US‑12: Indulgent Days
As a content creator
I want indulgent days accounted for
So that my diet remains realistic
### Acceptance Criteria

Given the user logs a filming‑day meal
When it is tagged as “Special”
Then a “remedy” suggestion may be generated the next day


### US‑13: Lightweight Guidance
As someone who dislikes strict dieting
I want gentle guidance
So that healthy eating feels manageable
### Acceptance Criteria

Given the user consistently consumes too few calories
Then a reminder is shown explaining risks of rapid weight loss


### US‑14: Custom Food Entries
As an international user
I want to log culturally specific foods
Acceptance Criteria

### Given a food search has no results
When this occurs
Then the user can add a custom food entry


### US‑15: Macro Alerts
As someone who wants balance
I want gentle macro alerts
### Acceptance Criteria

Given the user has logged meals for 3+ days
When macro balance trends high or low
Then a non‑judgmental alert is sent


### US‑16: Recipe Library
As a user who needs inspiration
I want access to recipes
### Acceptance Criteria

Given the Recipe Library is opened
When viewing the list
Then

Recipes show images and nutrition
Selecting one shows ingredients and instructions




### US‑17: Favourite Recipes
As someone who repeats meals
I want to favourite recipes
### Acceptance Criteria

Given the user is on the meal screen
When “Favourite” is tapped
Then the recipe appears in favourites


### US‑18: Meal Planning
As someone who wants to be organised
I want to plan meals weekly
### Acceptance Criteria

Given the user is in the Planner
When meals are added to the plan
Then planned meals can be logged with one tap


### US‑19: Grocery Lists
As someone who wants efficient shopping
I want a grocery list from my meal plan
### Acceptance Criteria

Given a weekly plan exists
When a grocery list is generated
Then

Ingredients are grouped by category
Items can be checked off




## Jordan

### US‑20: Trainer Visibility
As a personal trainer
I want to track client dietary progress
### Acceptance Criteria

Given my client updates their diary
When I log in
Then

I see the diary in real time
I can leave feedback




### US‑21: Age‑Specific Nutrition Advice
As an older user
I want personalised nutrition advice
### Acceptance Criteria

Given I enter my personal details
When I view the advice page
Then relevant guidance is shown clearly and quickly


### US‑22: Simple Cooking Recipes
As someone who lacks cooking confidence
I want curated recipes
### Acceptance Criteria

Given I need low‑carb dinner recipes
When I search
Then relevant recipes appear first


### US‑23: Encouragement & Feedback
As someone with low self‑esteem
I want encouragement
### Acceptance Criteria

Given excessive food intake is logged
Then clear, constructive feedback is provided


## Olivia
### US‑24: Recipe Library for Home Cooks
As a home cook
I want nutritious recipes
### Acceptance Criteria

Given I am on the recipe page
When I browse
Then

Recipes show images, servings, and nutrition
Full instructions and ingredients are viewable




### US‑25: Favourite Recipes
As a home cook
I want to save favourite recipes
### Acceptance Criteria

Given I am viewing a recipe
When I select “Favourite Recipe”
Then it appears in my favourites list


### US‑26: Custom Recipes
As a home cook
I want to add my own recipes
### Acceptance Criteria

Given I select “Add Recipe”
When I enter ingredients and servings
Then

Nutrition per serving is calculated
The recipe is saved




### US‑27: Recipe Reviews
As a home cook
I want to rate and comment on recipes
### Acceptance Criteria

Given I am viewing a recipe
When I submit a rating and comment
Then

The review appears
I can edit or delete it later

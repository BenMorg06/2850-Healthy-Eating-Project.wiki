# Meeting Notes
Here you can find our meeting minutes for every formal meeting we have had.
In our meetings we have discussed topics such as,
- Requirements
- Issues
- Responsibilities
- Designs

# Minutes 25/02/2026
* Group – 27: Healthy Eating
* Date: 25/02/2026 @ 16:30
* Location: Microsoft Teams call
## Purpose
-	Review Personas, User Stories, & Acceptance
-	Share Scope Document
-	Prepare for Product Owner Meeting
-	Implementation Plan
## Attendance
- Ben Morgan, Bakarina Kebe, Alex Blake, David Huang
## Issues Covered
-	Personas, User Stories & Acceptance – Describe what app should be doing, main goals, pain points to remove
o	User registration, food diary, nutritional feedback
o	Professionals communication with clients
o	Aim for extra so plan
-	Scope Document – Share live doc with team, add everyone’s thoughts and ideas
-	Questions for Product Owner – What to aim for, what tools can we use, recommended tools, meeting afterwards
-	Implementation Plan – Python vs Kotlin, tools to use, who is good at what, do this after scope
## Decisions Made
-	Scope document will be shared with team
o	People can add what should and shouldn’t be included
o	Key list of primary goals and secondary goals for further development
-	Core requirements finalised for Friday
o	Defined in scope document – 3-5 essential goals for the app
-	Team will prepare questions for product owner meeting on Friday
o	Each member has a list of questions regarding product owner wants, recommendations for tools, etc.
## Responsibilities
-	Everyone – Determine core requirements
-	Everyone – Determine extra requirements
-	Everyone – Share scope and add thoughts
-	Everyone – Prepare questions for Friday
## Updates from Previous
-	Personas
-	User Stories
-	Acceptance Criteria
## Unresolved Issues
-	Python vs Kotlin decision pending
-	Wireframes and programming languages (after Friday)
## Date of Next Meeting
-	Friday product owner meeting (Friday 27/02/2026)

# Product Owner Meeting 27/02/2026
* Group - 27: Healthy Eating
* Date: 27/02/2026
* Location: Bragg Study Zone
## Purpose
- Meet with Product Owner
- Share Personas
- Understand Essential Features
- Ask Questions
- Decide on Frameworks
## Attendance
Ben Morgan, Bakarina Kebe, Alex Blake, David Huang
## Issues Covered
- Framework
- Professional Verification
- Nutritional Analysis & Visualisation
- Chat between professional & client
- Weigh up features against personas
- Accessible UI
- Persona Follow Through
## Decisions Made
- Python with Flask was suggested by product owner, using SQLAlchemy & Jinja
- App does not require complex professional verification (out of scope), manual verification is sufficient
- Post-MVP to create an algorithm for analysis, MVP to include visualisation and basic scoring
## Responsibilities
- Review Scope document against personas - Everyone
- Track feature-persona links - Everyone
## Updates from previous
- Wireframes delayed, waiting for scope
## Unresolved Issues
- Wireframes not yet finalised
## Date of next Meeting
- Tuesday 03/03/2026


# Minutes 03/03/2026
* Group – 27: Healthy Eating
* Date: 03/03/2026
* Location: Microsoft Teams Call
## Purpose
-	Finalise features and scope 
-	Discuss database design 
-	Discuss wireframes 
## Attendance
Ben Morgan, Bakarina Kebe, Alex Blake, David Huang, May Gao
## Issues covered
-	Everyone happy with Python
-	Wireframes in progress – HTML
-	Professional – Client interaction: 1 interface for client, 1 for professional
o	Change interface after logging in – register as either professional login	
## Decisions Made
-	Add professional dashboard to wireframe
-	Add analytics tab to wireframe 
## Responsibilities
-	David – Wireframes
-	Everyone – Features missing from wireframe 
-	Ben - Database
## Updates from previous
-	Wireframes almost complete
-	Happy with Features
## Unresolved Issue
-	Professional Interface
-	Analytics – compare intake to nutritional guidelines (over week, month, 6 month)
o	Separate tab
-	Colour Scheme
## Date of next Meeting
-	Saturday 07/03/2026 

# Minutes 07/03/2026
* Group – 27: Healthy Eating
* Date: 07/03/2026 @ 14:00
* Location: Microsoft Teams Call
## Purpose
-	Discuss final wireframes
-	Discuss database
-	Discuss sprints
## Attendance
Ben Morgan, Bakarina Kebe, Alex Blake, David Huang, May Gao
## Issues covered
-	Updates wireframes
o	Professional dashboard added
o	Weekly overview added
## Decisions Made
-	Use Python/Flask w/ SQLite3
## Responsibilities
-	Finish database diagram: Ben
-	Set up Flask project (with Flask & SQLite3): Ben
## Updates from previous
-	Wireframe updated
-	First 2 sprint objectives added kanban
-	User stories w/ acceptance added to kanban
## Unresolved Issue
-	Database
-	Flask webapp
-	Message: Professional - Client
## Date of next Meeting
-	Tuesday 10/03/2026

# Minutes 10/03/2026
* Group – 27: Healthy Eating
* Date: 10/03/26 @ 17:10
* Location: Bragg Study Zone
## Purpose
-	Share database design
-	Create Flask project structure
-	Sprints
## Attendance
Ben Morgan, Bakarina Kebe, Alex Blake, David Huang
## Issues Covered
-	Setting up flask
-	Sprint Definitions
## Decisions Made
-	Defined sprints 1-5 aiming to complete them by Wednesday 18/03/2026
-	HTML created from wireframes
## Responsibilities
-	Set up database in Flask – Ben
-	HTML front end files – David
-	Add sprints to backlog - Alex
## Updates from Previous
-	Database design Complete 
-	Wireframes complete
## Unresolved Issues
-	Further sprints
## Date of Next Meeting
-	Thursday 19/03/2026

# Minutes 19/03/2026
* Group – 27: Healthy Eating
* Date: 19/03/2026
* Location: Bragg Study Zone
## Purpose
-	Decide who works on which sprints
## Attendance
Ben Morgan, Bakarina Kebe, David Huang 
## Issues covered
-	Html not working with flask: solution break down index html into base and feature pages
## Decisions Made
-	Who is responsible for each sprint
## Responsibilities
-	David – Sprint 05 (Edit & Delete meal) 
-	Bakarina – Sprint 01 & 02 (User & Professional Login)
-	Ben – Sprint 03 (Log a meal and view it)
## Updates from previous
-	Basic database features working (basic CRUD for first 5 sprints)
-	Html templates for login created
## Unresolved Issue
-	Alex and May Sprint allocation
## Date of next Meeting
-	Monday 23/03/26 17:00

# Minutes 23/03/2026
* Group – 27: Healthy Eating
* Date: 23/03/2026 @ 17:00
* Location: Bragg Study Zone
## Purpose
-	Allocating sprints to implement the remaining features
## Attendance
Ben Morgan, Bakarina Kebe, David Huang, Alex Blake
## Issues covered
-	Implementing the final essential features: dashboard summary, professionals adding comments, registration and log in for both clients and professionals
-	Assigning roles for the remaining features
## Decisions Made
-	Who will be responsible for each feature
## Responsibilities
-	Ben - Sprint 01 & 02 (User and professional log in)
-	Alex - Sprint 08 (User receives guideline nutrition score daily, weekly, monthly)
-	David - Sprint 05 (Edit & Delete meal) 
-	May - Sprint 06 (User data is linked to dashboard)
-	Bakarina - Sprint 04 (Professional can view clients and add comments)
## Updates from previous
-	Front end completed
## Unresolved Issue
-	Further non-essential features to be implemented
## Date of next Meeting
-	Tuesday 28/04/26 5:00

# Minutes 28/04/2026
* Group – 27: Healthy Eating
* Date: 28/04/2026 @ 17:10
* Location: Bragg Study Zone
## Purpose
-	Finishing off essential features and adding in additional ones
## Attendance
Ben Morgan, Bakarina Kebe, May Gao, Alex Blake
## Issues covered
-	Completing previously assigned sprints
-	Deciding which additional features to add based on user stories
## Decisions Made
-	Aim to create a final working solution by 05/05/2026
## Responsibilities
-	Ben - Sprint 04 & 07 (Professional can view clients and add comments & user can "favourite" a meal)
-	Alex - Sprint 08 and User Story 15 (User receives guideline nutrition score daily, weekly, monthly and macro alerts)
-	Bakarina - User Story 19 (Grocery list from plan)
## Updates from previous
-	Client and professional registration and log in; food item search completed
## Unresolved Issue
-	May and David responsibility allocation
-	Poster creation for demonstration
## Date of next Meeting
-	Monday 04/05/2026

# Minutes 04/05/2026
* Group – 27: Healthy Eating
* Date: 04/05/2026 @ 19:00
* Location: Microsoft Teams
## Purpose
-	Preparation for demonstration and repository submission
## Attendance
Ben Morgan, Bakarina Kebe, May Gao, Alex Blake, David Huang
## Issues covered
-	Roles during demonstration
-	Poster creation
-	Final touches on repository
## Decisions Made
-	Group will meet in person on Wednesday to submit the repository together
-	Three people will prepare for the demonstration while others put final touches on repository
-	Depending on working pace, poster will submitted after repository (Thursday or Friday)
## Responsibilities
-	May and David - Creating the poster for the demonstration
-	Bakarina - Make a plan for the demonstration
-	Alex - Make a pull request for metrics feature to the implementation branch when ready
-	Ben - Fix linter issues
## Updates from previous
-	Metrics feature completed
-	May and David responsibility allocation
## Unresolved Issue
-	Plan and roles for demonstration
-	Agreed time for poster submission
## Date of next Meeting
-	Wednesday 06/05/2026

# Minutes 06/05/2026
* Group – 27: Healthy Eating
* Date: 06/05/2026 @ 15:00
* Location: Bragg Study Zone
## Purpose
-	Preparation for demonstration and repository submission
## Attendance
Ben Morgan, Bakarina Kebe, May Gao, Alex Blake, David Huang
## Issues covered
-	Demonstration roles
-	Anything we're missing from the repository
## Decisions Made
-	Demonstration plan has been mutually agreed upon by all members
-	May and David should continue working on the poster
-	WCAG checks should be made
## Responsibilities
-	May and David - Finishing poster for demonstration
-	Ben - WCAG checks
## Updates from previous
-	Plan and roles for demonstration
## Unresolved Issue
-	Poster and repository submission time
## Date of next Meeting
-	Friday 08/05/2026
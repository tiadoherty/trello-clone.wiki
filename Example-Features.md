# MVP Feature List

NotTrello, a project management app, is a website for users to track tasks and manage project workflow with their coworkers. Users can collaborate within a workspace to create project-related boards, track task completion with project cards, and interact with their coworkers by commenting on cards and sharing tasks with each other. 

## Feature 1: New account creation, log in, log out, and guest/demo login
* Users can sign up, log in, and log out.
* Users can use a demo login to try the site.
* Users can't use certain features without logging in (like accessing project boards and creating/editing cards).
* Logged in users are directed to their personal page where they can see their workspaces and boards.
* Logged out users are directed to the public landing page which prompts a user to either login or sign up.

## Feature 2: Hosting on Render
* The site will be available publicly on Render.

## Feature 3: Project Boards
* Logged in users can create a new board, which will be the main organizational page for a project. 
* Logged in users can edit a board if they are the owner of it, and delete the entire board if it's no longer needed. 
* Logged in users who own a project board can specify other users who can collaborate on that board. 
* Demo user will have a pre-made project board to interact with, because logged out users will not be able to make a board. 

## Feature 4: Task Cards with Due Dates
* Logged in users who are listed collaborators of a project can add cards to a board with a title, description, and due date.
* Logged in users who are listed collaborators of a project can update a card's details.
* Logged in users who are listed collaborators of a project can delete cards from their board. 

# Future Features

## Feature 5: Lists
* Logged in users can make lists to organize their project cards (ex: Current, Finished, etc.)
* Lists will be visible as titled columns within a project board.
* Logged in users can edit the title of existing lists or delete a list that they have created, which will also destroy the list's cards. 

## Feature 6: Comments
* Logged in users will be able to comment on task cards, if they are a collaborator on the project board. 
* Logged in users will be able to delete comments they have left on cards
* Logged in users can see comments that have been left by others on task cards 

# Bonus Features 

## Bonus Feature 7: React dnd Implementation
* Users can click and drag lists to change their orientation within a board
* Users can click and drag cards to move them around within a list, or move them to another list 

## Bonus Feature 8: AWS Implementation
* Users can upload a custom background image or choose from a selection of existing background images for their board.

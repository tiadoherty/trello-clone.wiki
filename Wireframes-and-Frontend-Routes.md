### Styling Choices 
* Font Family: -apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Noto Sans,Ubuntu,Droid Sans,Helvetica Neue,sans-serif;
* Buttons: 
 * Color: #fff
 * Background Color: #0079bf 
* Login Form:
 * Background Color: #FFFFFF

## Public Landing Page
<img width="610" alt="Screenshot 2023-06-13 at 1 01 38 PM" src="https://github.com/tiadoherty/trello-clone/assets/122951341/523f67a9-2e85-4a90-87be-436270e24b90">

## Login Modal
<img width="606" alt="Screenshot 2023-06-13 at 1 01 56 PM" src="https://github.com/tiadoherty/trello-clone/assets/122951341/f9cc3171-31d9-441e-82a4-2b4e0e97786c">

## Signup Modal
<img width="583" alt="Screenshot 2023-06-13 at 1 02 22 PM" src="https://github.com/tiadoherty/trello-clone/assets/122951341/28669468-3915-4eb5-9d55-d82312672bc2">

## Upon Login - Current Boards Page
<img width="601" alt="Screenshot 2023-06-13 at 1 12 36 PM" src="https://github.com/tiadoherty/trello-clone/assets/122951341/1c4ef335-41ea-4a90-b844-bfd6d1f218bd">

## Add Collaborators to Board Page
<img width="586" alt="Screenshot 2023-06-13 at 1 02 55 PM" src="https://github.com/tiadoherty/trello-clone/assets/122951341/587d551a-8a7b-47ec-ac92-84be17fc5473">

## Create/Edit New Board Modal 
<img width="578" alt="Screenshot 2023-06-13 at 1 12 02 PM" src="https://github.com/tiadoherty/trello-clone/assets/122951341/f4108ad9-99b2-430b-a878-4f98aa974720">

## View Single Board Page
<img width="610" alt="Screenshot 2023-06-13 at 1 03 33 PM" src="https://github.com/tiadoherty/trello-clone/assets/122951341/b8942c9c-0a1f-4be6-8622-aa26711c9662">

## Add Card Modal 
<img width="598" alt="Screenshot 2023-06-13 at 1 03 49 PM" src="https://github.com/tiadoherty/trello-clone/assets/122951341/87ae3239-f13d-444d-92e6-3cb43ae10da4">

## Edit Card Modal
<img width="598" alt="Screenshot 2023-06-13 at 1 04 00 PM" src="https://github.com/tiadoherty/trello-clone/assets/122951341/0b8e44bf-9f60-4d7b-b56d-ba45523464e9">

### Splash/Home Page
`GET /`

### See All of the User's Boards
`GET /boards/current`

### See One Specific Board
`GET /boards/:id`

### Make a New Board
`POST /new-board`

### See One Card
`GET /cards/:id`

### Make a Card
`POST /new-card`

### Edit a Card
`PUT /cards/:id`

### Delete a Card
`DELETE /cards/:id`
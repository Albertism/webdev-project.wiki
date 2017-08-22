# App Testing Steps
### 1. user to user: 
* login as any user (alice/alice)
* navigate to any profile page, ie [bob](https://overhub-project.herokuapp.com/project/#!/profile/bob). 
* click the star glyph next to bob's name to favorite him
* navigate back to [alice's profile](https://overhub-project.herokuapp.com/project/#!/profile/alice). it will now list bob as a favorite user. Can also click the username in top right to navigate to profile. 
### 2. user searching for list of domain objects:
* navigate to any board page, ie [Tanks Board Page](https://overhub-project.herokuapp.com/project/#!/boards/599b98aa5f0957000444c967)
* enter something into the search bar. should be an uncommon phrase (not a, the, you, etc.) 
* press search. posts will be filtered by query
### 3. user viewing the details of matching domain objects
* click any post that came up from step 2
### 4. user viewing all domain objects related to a user
* navigate to any user's profile page, ie [bob](https://overhub-project.herokuapp.com/project/#!/profile/bob)
* under "Bob's Posts", profile will list all post domain objects created by bob.
### 5. user views all other users related to a user
* navigate to any user's profile page, ie [bob](https://overhub-project.herokuapp.com/project/#!/profile/bob)
* under "Bob's Favorite Users", profile will list bob's favorited users.
### 6. user related to domain object
* login as any user, ie bob/bob
* navigate to any board page, ie [Tanks Board Page](https://overhub-project.herokuapp.com/project/#!/boards/599b98aa5f0957000444c967)
* click the "create a new post" button on the left and fill in associated fields
* alternatively, click the title of one of the posts, and then the star that appears on the right hand side
* navigate back to [bob's profile page](https://overhub-project.herokuapp.com/project/#!/profile/bob). it will now list the post created or saved by bob. 
### 7. domain object related to a domain object
* login as any user
* navigate to any "post page", for example [this one](https://overhub-project.herokuapp.com/project/#!/boards/599b98aa5f0957000444c967/post/599ba71c34425a000422305a)
* fill in a comment in the text input comment field, and click submit.
* your submitted comment is now permanently tied to the post domain object. 
* alternatively, as an admin user, create a board [from the all boards page](https://overhub-project.herokuapp.com/project/#!/boards) and then create a new post for that board. these domain objects are similarly related. 

An admin creates a user
An admin lists all users
An admin edits/updates a particular user
An admin removes a user

## General Functions for Each User Role
### Role 1 : Member
### Role 2 : Coach
### Role 3 : Admin
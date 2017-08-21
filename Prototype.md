## User - Domain Relations
1. If admin, can create a new board from the [all boards page](https://overhub-project.herokuapp.com/project/#!/boards).
2. As any logged in user, can create a new post on a board page.
3. As any logged in user, can comment on posts. 
4. "", can click the "star" button on a post to favorite that post and save it to your profile.
5. "", can vote on the helpfulness of posts to change their score. 
6. As a logged in user, can edit and delete posts and comments you have created. Can also edit your profile page.
7. As an admin, can edit and delete ANY boards, posts, comments, and profiles.
8. As a coach (bob/bob), can navigate to any non-endorsed post ([like this one](https://overhub-project.herokuapp.com/project/#!/boards/5999ff33c6d88700043fbb19/post/599a2dbf33f99a0004efcc25)) and click "Endorse Post". This post will permanently be marked as coach-endorsed. 

## User - User Relations
1. Any logged in user can navigate to any profile page (#!/profile/:username) and favorite a user. Then, this "favorited user" will be listed on the logged in users' profile page. 
2. A coach user (ie bob/bob) can navigate to any profile page and click the "Endorse User" button. This will permanently mark this user as "Coach Endorsed". (Because <1% of the playerbase will be considered coaches (>4000 ranking), coaches endorsing knowledgeable users helps to create "trusted" users.)
3. Any logged in user can upvote or downvote posts that are not their own, permanently changing their score. 
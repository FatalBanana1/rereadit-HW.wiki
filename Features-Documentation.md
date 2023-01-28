Feature document outlining Rereadit features. (**Completed)

## Feature 1: Subreadits

1. Create:
* POST: Create a Subreadit
* Route: /api/sub

2. Read: 
* GET: Get All Subreadits
* Route: /api/sub

3. Update:
* PUT: Edit a Subreadit
* Route: /api/sub/:subId

4. Delete:
* DELETE: Delete a Subreadit
* Route: /api/sub/:subId


## Feature 2: Posts

1. Create:
* POST: Create a Post
* Route: /api/sub/:subId/posts

2. Read: 
* GET: Get All Posts by Subreadit
* Route: /api/sub/:subId/posts

3. Read: 
* GET: Get Post Details
* Route: /api/sub/:subId/posts

4. Update:
* PUT: Edit a Post
* Route: /api/sub/:subId/posts

5. Delete:
* DELETE: Delete a Post
* Route: /api/sub/:subId/posts


## Feature 2: Comments

1. Create:
* POST: Request Membership to a Group
* Route: /api/sub/:subId/posts

2. Read: 
* GET: Get All Posts by Subreadit
* Route: /api/sub/:subId/posts

3. Update:
* PUT: Edit a Post
* Route: /api/sub/:subId/posts

4. Delete:
* DELETE: Delete a Post
* Route: /api/sub/:subId/posts

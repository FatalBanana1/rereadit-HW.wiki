Feature document outlining Rereadit features. (**Completed)

## Feature 1: Subreadits

1. Create:
* POST: Create a Subreadit
* Route: /api/sub

2. Read: 
* GET: Get All Subreadits
* Route: /api/sub

3. Read: 
* GET: Get Subreadit Details
* Route: /api/sub/:subId

4. Update:
* PUT: Edit a Subreadit
* Route: /api/sub/:subId

5. Delete:
* DELETE: Delete a Subreadit
* Route: /api/sub/:subId


## Feature 2: Posts

1. Create:
* POST: Create a Post
* Route: /api/posts

2. Read: 
* GET: Get All Posts by Subreadit
* Route: /api/posts

3. Read: 
* GET: Get Post Details
* Route: /api/posts/:postId

4. Update:
* PUT: Edit a Post
* Route: /api/posts/:postId

5. Delete:
* DELETE: Delete a Post
* Route: /api/posts/:postId


## Feature 2: Comments

1. Create:
* POST: Request Membership to a Group
* Route: /api/posts/:postId/comments

2. Read: 
* GET: Get All Posts by Subreadit
* Route: /api/posts/:postId/comments

3. Update:
* PUT: Edit a Post
* Route: /api/posts/:postId/comments

4. Delete:
* DELETE: Delete a Post
* Route: /api/posts/:postId/comments

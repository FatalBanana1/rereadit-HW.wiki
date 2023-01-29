Feature document outlining Rereadit features. (**Completed)

## Feature 1: Subreadits

1. ** Create:
* POST: Create a Subreadit
* Route: /api/sub

2. ** Read: 
* GET: Get All Subreadits
* Route: /api/sub

3. ** Read 2: 
* GET: Get Subreadit Details
* Route: /api/sub/:subId

4. ** Update:
* PUT: Edit a Subreadit
* Route: /api/sub/:subId

5. ** Delete:
* DELETE: Delete a Subreadit
* Route: /api/sub/:subId


## Feature 2: Posts

1. Create:
* POST: Create a Post
* Route: /api/sub/:subId/posts

2. Read: 
* GET: Get All Posts by Subreadit
* Route: /api/sub/:subid/posts

3. Read 2: 
* GET: Get Post Details
* Route: /api/posts/:postId

4. Update:
* PUT: Edit a Post
* Route: /api/posts/:postId

5. Delete:
* DELETE: Delete a Post
* Route: /api/posts/:postId


## Feature 3: Comments

1. Create:
* POST: Create a Comment
* Route: /api/posts/:postId/comments

2. Read: 
* GET: Get All Comments by Post
* Route: /api/posts/:postId/comments

3. Update:
* PUT: Edit a Comment
* Route: /api/comments/:commentId

4. Delete:
* DELETE: Delete a Comment
* Route: /api/posts/:postId/comments

## Feature 4: Users


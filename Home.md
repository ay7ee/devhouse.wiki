# _DevHouse APIs_
Base URL: `https://devhouse-5sts.onrender.com`
## USER

#### Register User
- **URL**: `/register`
- **Method**: `POST`
- **Description**: Register a new user.
- **Parameters**:
  - `email` (String): User's email address.
  - `password` (String): User's password.
  - `username` (String): User's username.
- **Example**: `POST https://devhouse-5sts.onrender.com/api/register`
- **Note**: Make sure to include the required parameters in the request body.

#### Get Users by Rank
- **URL**: `/users/rank`
- **Method**: `GET`
- **Description**: Retrieve a list of users ordered by rank.
- **Example**: `GET https://devhouse-5sts.onrender.com/api/users/rank`
- **Response**: An array of User objects.

#### Get User by ID
- **URL**: `/users/{id}`
- **Method**: `GET`
- **Description**: Retrieve a user by their ID.
- **Parameters**:
  - `id` (UUID): User's unique identifier.
- **Example**: `GET https://devhouse-5sts.onrender.com/api/users/{id}`
- **Note**: Replace {id} with the actual user ID in the URL.
- **Response**: A User object representing the requested user.

#### Login
- **URL**: `/login`
- **Method**: `POST`
- **Description**: Authenticates a user and generates an access token.
- **Parameters**:
  - `username` (String): User's username.
  - `password` (String): User's password.
- **Example**: `POST https://devhouse-5sts.onrender.com/login`
- **Note**: Make sure to include the required parameters in the request body.

#### Logout
- **URL**: `/logout`
- **Method**: `POST`
- **Description**: Logs out the currently authenticated user.
- **Example**: `POST https://devhouse-5sts.onrender.com/logout`
- **Note**: Make sure to include the access token in the request headers for authentication.


---

## POSTS
#### Get All Posts
- **URL**: `/api/posts/allPosts`
- **Method**: `GET`
- **Description**: Retrieve all posts.
- **Response**: An array of Post objects.

#### Get Post by ID
- **URL**: `/api/posts/{id}`
- **Method**: `GET`
- **Description**: Retrieve a post by its ID.
- **Parameters**:
  - `id` (Long): Post's ID.
- **Response**:
  - If the post exists: The Post object.
  - If the post doesn't exist: 404 Not Found.

#### Create Post
- **URL**: `/api/posts/createPost`
- **Method**: `POST`
- **Description**: Create a new post.
- **Parameters**:
    - `title` (String): Title of the post.
    - `content` (List<Map<String, Object>>): List of content objects containing images, texts, and codes.
    - `tagName` (String): Tag name associated with the post.
    - `authorId` (UUID): Unique identifier of the author.
- **Response**:
  - If the post is created successfully: The created Post object with a status of 201 Created.
  - If an error occurs during post creation: 500 Internal Server Error.

##### Example
#
```sh
"title" : "some title",
"content[0][image]" : "someimage.png",
"content[1][text]" : "some text",
"content[2][code]" : "somecode",
"content[3][image]" : "someimage2.png",
"tagName" : sometag,
"authorId" : someuserid
```
> Note: There can be any number of codes, texts, images, in `content`.
#### Get Posts by Unanswered
- **URL**: `/api/posts/unanswered`
- **Method**: `GET`
- **Description**: Retrieve posts that are unanswered.
- **Response**: An array of Post objects.

#### Get Recent Posts
- **URL**: `/api/posts/recent`
- **Method**: `GET`
- **Description**: Retrieve recent posts.
- **Response**: An array of Post objects.

#### Get Unaccepted Posts
- **URL**: `/api/posts/unaccepted`
- **Method**: `GET`
- **Description**: Retrieve unaccepted posts.
- **Response**: An array of Post objects.

#### Get Top Posts
- **URL**: `/api/posts/top`
- **Method**: `GET`
- **Description**: Retrieve top posts.
- **Response**: An array of Post objects.


---


## ANSWER

#### Get Answers of Post
- **URL**: `/api/answers/{postId}`
- **Method**: `GET`
- **Description**: Retrieve answers for a specific post.
- **Parameters**:
  - `{postId}` (Long): ID of the post to retrieve answers for.
- **Example**: `GET https://devhouse-5sts.onrender.com/api/answers/{postId}`
- **Response**: An array of objects.

#### Create Answer
- **URL**: `/api/answers/createAnswer`
- **Method**: `POST`
- **Description**: Create a new answer.
- **Parameters**:
    - `title` (String): The title of answer.
    - `content` (List<Map<String, Object>>): List of content objects containing images, texts, and codes.
    - `postId` (Long): The id of post that this answer belongs to.
    - `authorId` (UUID): ID of the user creating the answer.
- **Example**: `POST https://devhouse-5sts.onrender.com/api/answers/createAnswer`
- **Note**: Include the required parameters in the request body.
##### Example 
#
```sh
"title" : "some title",
"content[0][image]" : "someimage.png",
"content[1][text]" : "some text",
"content[2][code]" : "somecode",
"content[3][image]" : "someimage2.png",
"postId" : somePostId,
"authorId" : someuserid
```
> Note: There can be any number of codes, texts, images, in `content`.

#### Set Answer as Correct
- **URL**: `/api/answers/correct/{answerId}`
- **Method**: `PUT`
- **Description**: Set an answer as correct.
- **Parameters**:
  - `{answerId}` (Long): ID of the answer to set as correct.
  - `userId` (UUID): ID of the user performing the action.
- **Example**: `PUT https://devhouse-5sts.onrender.com/api/answers/correct/{answerId}`
- **Response**: Returns an empty response with HTTP status 200 if successful, or an error response with HTTP status 500 if an error occurs.

#### Upvote Answer
- **URL**: `/api/answers/upvote/{answerId}`
- **Method**: `POST`
- **Description**: Upvote an answer.
- **Parameters**:
  - `{answerId}` (Long): ID of the answer to upvote.
  - `userId` (UUID): ID of the user performing the action.
- **Example**: `POST https://devhouse-5sts.onrender.com/api/answers/upvote/{answerId}`
- **Response**: Returns an empty response with HTTP status 200 if successful, or an error response with HTTP status 500 if an error occurs.

#### Downvote Answer
- **URL**: `/api/answers/downvote/{answerId}`
- **Method**: `POST`
- **Description**: Downvote an answer.
- **Parameters**:
  - `{answerId}` (Long): ID of the answer to downvote.
  - `userId` (UUID): ID of the user performing the action.
- **Example**: `POST https://devhouse-5sts.onrender.com/api/answers/downvote/{answerId}`
- **Response**: Returns an empty response with HTTP status 200 if successful, or an error response with HTTP status 500 if an error occurs.


---



## TAG

#### Get All Tags
- **URL**: `/api/tags/getAllTags`
- **Method**: `GET`
- **Description**: Retrieve all tags.
- **Example**: `GET https://devhouse-5sts.onrender.com/api/tags/getAllTags`
- **Response**: An array of `Tag` objects.

#### Get Tag by ID
- **URL**: `/api/tags/{tagId}`
- **Method**: `GET`
- **Description**: Retrieve a tag by its ID.
- **Parameters**:
  - `{tagId}` (Long): ID of the tag to retrieve.
- **Example**: `GET https://devhouse-5sts.onrender.com/api/tags/{tagId}`
- **Response**: Returns the `Tag` object if found, or a not found response with HTTP status 404.

#### Get Tag by Name
- **URL**: `/api/tags/name/{name}`
- **Method**: `GET`
- **Description**: Retrieve a tag by its name.
- **Parameters**:
  - `{name}` (String): Name of the tag to retrieve.
- **Example**: `GET https://devhouse-5sts.onrender.com/api/tags/name/{name}`
- **Response**: Returns the `Tag` object if found, or a not found response with HTTP status 404.

#### Get Popular Tags
- **Method**: `GET`
- **Description**: Retrieve popular tags based on the number of posts associated with each tag.
- **Example**: `GET https://devhouse-5sts.onrender.com/api/tags/popular`
- **Response**: An array of `Tag` objects sorted by the number of posts in descending order.


#### Get Tags by Alphabetical Order
- **URL**: `/api/tags/alphabetical`
- **Method**: `GET`
- **Description**: Retrieve tags in alphabetical order.
- **Example**: `GET https://devhouse-5sts.onrender.com/api/tags/alphabetical`
- **Response**: An array of `Tag` objects sorted in alphabetical order.


---


## COMMENT

#### Create Comment
- **URL**: `/api/comments/createComment`
- **Method**: `POST`
- **Description**: Create a new comment.
- **Parameters**:
    - `userId` (UUID): ID of the user creating the comment.
    - `answerId` (Long): ID of the answer the comment belongs to.
    - `comment` (String): The content of the comment.
- **Example**: `POST https://devhouse-5sts.onrender.com/api/comments/createComment`
- **Note**: Include the required parameters in the request body.
- **Response**: Returns the created `Comment` object.

#### Stream Comments by Answer ID
- **URL**: `/api/comments/commentByAnswer/{answerId}`
- **Method**: `GET`
- **Description**: Get comments in real-time for a specific answer.
- **Parameters**:
  - `{answerId}` (Long): ID of the answer to stream comments for.
- **Example**: `GET https://devhouse-5sts.onrender.com/api/comments/commentByAnswer/{answerId}`
- **Response**: Returns a stream of `List<CommentDTO>` objects in Server-Sent Events (SSE) format.


---


## STARRED

#### Save Starred Post
- **URL**: `/api/starred/createStarred`
- **Method**: `POST`
- **Description**: Save a post as starred for a user.
- **Parameters**:
    - `userId` (UUID): ID of the user saving the post.
    - `postId` (Long): ID of the post to be saved.
- **Example**: `POST https://devhouse-5sts.onrender.com/api/starred/createStarred`
- **Note**: Include the required parameters in the request body.
- **Response**: Returns the created `StarredDTO` object.

#### Get Starred Posts by User ID
- **URL**: `/api/starred/user/{userId}`
- **Method**: `GET`
- **Description**: Retrieve the starred posts for a specific user.
- **Parameters**:
  - `{userId}` (UUID): ID of the user to retrieve starred posts for.
- **Example**: `GET https://devhouse-5sts.onrender.com/api/starred/user/{userId}`
- **Response**: Returns an array of `Starred` objects representing the starred posts.

#### Remove Starred Post
- **URL**: `/api/starred/{starredId}`
- **Method**: `DELETE`
- **Description**: Remove a starred post by its ID.
- **Parameters**:
  - `{starredId}` (Long): ID of the starred post to be removed.
- **Example**: `DELETE https://devhouse-5sts.onrender.com/api/starred/{starredId}`
- **Response**: Returns no content with HTTP status 204.


#### *StarredDTO*
- `starredId` (Long): ID of the starred post.
- `user` (User): User object representing the user who saved the post.
- `post` (Post): Post object representing the starred post.


---


## SUMMARIZATION

#### Generate Summary
- **URL**: `/api/summary/{id}`
- **Method**: `POST`
- **Description**: Generate a summary for an answer based on its ID.
- **Parameters**:
  - `{id}` (Long): ID of the answer to generate the summary for.
- **Example**: `POST https://devhouse-5sts.onrender.com/api/summary/{id}`
- **Response**: Returns the generated summary as a string.
> Note: This method can take some time to generate with `chatGPT`.


---


## NOTIFICATIONS
#### Update Notification Status
- **URL**: `/api/notifications/update/{notificationId}`
- **Method**: `PUT`
- **Description**: Update the status of a notification by its ID.
- **Parameters**:
  - `{notificationId}` (Long): ID of the notification to update to seen (by default not seen).
- **Example**: `PUT https://devhouse-5sts.onrender.com/api/notifications/update/{notificationId}`
- **Note**: This operation does not return any response.

#### Clear All Notifications
- **URL**: `/api/notifications/clear/{userId}`
- **Method**: `DELETE`
- **Description**: Clear all notifications for a specific user.
- **Parameters**:
  - `{userId}` (UUID): ID of the user to clear notifications for.
- **Example**: `DELETE https://devhouse-5sts.onrender.com/api/notifications/clear/{userId}`
- **Note**: This operation does not return any response.

#### Stream Notifications (Server-Sent Events)
- **URL**: `/api/notifications/sse`
- **Method**: `GET`
- **Description**: Stream notifications for a specific user using Server-Sent Events.
- **Parameters**:
  - `userId` (UUID): ID of the user to stream notifications for.
- **Example**: `GET https://devhouse-5sts.onrender.com/api/notifications/sse?userId={userId}`
- **Note**: This endpoint uses Server-Sent Events to continuously stream notifications as they occur. The response is of type `text/event-stream` and contains the streamed notifications.


---


## SEARCH
#### Search
- **URL**: `/api/search/search`
- **Method**: `GET`
- **Description**: Perform a search based on the provided query.
- **Parameters**:
  - `query` (String): The search query.
- **Example**: `GET https://devhouse-5sts.onrender.com/api/search/search?query={query}`
- **Response**: Returns search results as an `Object`.
- **Note**: Use `@` symbol to find users, `#` symbol to find tags. If no symbol is used, posts will be searched.


***Hell Yeah!***


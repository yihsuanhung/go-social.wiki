View the full UI wireframe in **tldraw:**

[tldraw](https://www.tldraw.com/v/UVn_c_7vxjOqbixYATGov6O82i?viewport=856,1597,2563,1528&page=page:dNHBBxA0cHIXb2Rlk0x-R)

# Purpose

The purpose of the "Articles" component is to allow users to share their thoughts in the form of articles, and to read and engage with articles posted by others.

We can divide the main purpose of the "Articles" component into the following detailed functions:

- Article Reading: A place to read the full article.
- Article Editing/Creating: An editor to edit/create a new article.
- Article List: A place to show all articles and allow users to filter articles by keyword, date, etc.
- Interaction: Allow users to interact with others by liking, sharing, or commenting on the article.
- Author: A place to display the article author.
- Metadata: A place to display metadata such as visitor and traffic statistics.

# Detail

Based on the purpose, the user interface of Articles will be like:

![Screenshot 2023-04-22 at 9.17.36 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e5517a38-4ef1-4967-bd4f-14537d845536/Screenshot_2023-04-22_at_9.17.36_PM.png)

The article list will display articles within a "card-like" container, sorted in reverse chronological order. Each card will feature the article's title on the first line with a larger font size, followed by a preview of the article (around 2 lines) and a "more" button for navigating to the detailed page. Clicking the title will also take the user to the detailed page. If the article includes images, the first image (or the selected image) will be displayed at the top of the card.

At the end of each card, there will be additional functions such as "Like," "Share," and "Comment," as well as metadata such as the article's creation/update time. "Like" allowed users to mutate the article counter. "Comment" brings the user to the detail page of the article and scrolls to the comment section. "Share" gives the user a URL which can navigate to the detail page.

The initial display view will show approximately 10 articles. When the user scrolls to the end of the list, the system will load the next 10 articles using lazy loading. 

The article list will also include a search functionality that allows users to filter articles by title or content.

![Screenshot 2023-04-22 at 9.17.20 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a1caf06b-2baf-4cb0-ac98-fb81125b0810/Screenshot_2023-04-22_at_9.17.20_PM.png)

On the right-hand side of the article list, from top to bottom, there are: the author information, the "create article" button, article filters (text search, date filter, and tag filter), and recently visited with some meta-data. Clicking on the author name brings the user to the author page. The "create article" button will bring the user to the "create article" page.

The filters allow the user to re-filter the article list on the left in specific ways. The text search filter can filter by "title" or "content." The date filter can filter by the "creation month" of the article. The tag filter can filter by the "tags" of the article. The logical operator between different filters is "AND."

The recently visited users are the users who have visited the app recently. At the bottom, there are total traffic statistics for today and since the app's creation.

![Screenshot 2023-04-22 at 9.17.10 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/eb87fc66-b757-4a50-a6d0-2c90e9513427/Screenshot_2023-04-22_at_9.17.10_PM.png)

The create/edit article page allows the user to post a new article or edit an existing one. The editor supports rich text, and the tags section allows users to create or update their tags.

The read article page (article detail page) not only allows the user to read the full article with images and tags but also allows them to "like" or "share" the article, just like the actions on the article list page. If you are the author of the article, you can edit or delete it.

Below, there is a comments section where users can leave comments and see others' comments.

# Tables

## Article

| Field       | Type   | Key | Misc             |
| ----------- | ------ | --- | ---------------- |
| id          | id     | PK  |                  |
| title       | string |     |                  |
| content     | string |     | TBD: rich text format |
| preview     | string |     |                  |
| cover image | string |     | src              |
| author      | id     | FK  | user id          |
| created at  | date   |     |                  |
| updated at  | data   |     |                  |

## Article-Tag

Relationship between Articles and Tags

| id         | id     | PK  |                  |
| ---------- | ------ | --- | ---------------- |
| article id | id     | FK  |                  |
| tag id     | id     | FK  |                  |

## Tag

| id   | id     | PK  |      |
| ---- | ------ | --- | ---- |
| name | string |     |      |
| color| string |     |      |

## Like

| id         | id     | PK  |      |
| ---------- | ------ | --- | ---- |
| article id | id     | FK  |      |
| user       | id     | FK  | user id |

## Comment

| id         | id     | PK  |         |
| ---------- | ------ | --- | ------- |
| article id | id     | FK  |         |
| user id    | id     | FK  |         |
| is updated | boolean|     | init: X, after updated: O |
| content    | string |     |         |

## User

| id |       |     |     |
| -- | ----- | --- | --- |
|    |       |     |     |
|    |       |     |     |
|    |       |     |     |
|    |       |     |     |

## Visited User

| id             | id     | PK  |      |
| -------------- | ------ | --- | ---- |
| host user id   | id     | FK  | user id |
| visitor user id| id     | FK  | user id (visitor id) |
| last visited at| date   |     | 2023-01-01 |
| today’s count  | number |     |      |
| total count    | number |     |      |

Explain: 

If a user named "Jack" visits for the first time (visitor ID == Jack's ID not found), add a record:

| id    | host user id | visitor id | last visited at | total count | today’s count |
| ----- | ------------ | ---------- | --------------- | ----------- | ------------- |
| 12345 | Simon        | Jack       | 2023-01-01      | 1           | 1             |

If Jack has visited and today is his first visit (by checking the last visited date):

- Increase the total count by 1.
- Set today's count to 1.

If Jack has visited and today is not his first visit (by checking the last visited date):

- Increase the total count by 1.
- Increase today's count by 1.

If the user is not logged in, use a reserved ID, such as `unregistered_user`, and follow the same logic.

```mermaid
flowchart TD
    A([Visitor]) --> B{Visitor ID<br> in table?<br>.}
    B -->|Yes| C{Today's first time?}
    C -->|Yes| D[[Update record<br>total count += 1<br>today's count = 1<br>.]]
		C --> |No| F[[Update record<br>total count += 1<br>today's count += 1<br>.]]
    B --->|No| E[[Create record<br>total count = 1<br>today's count = 1<br>.]]

```

# API

## Articles

- **GET** `/articles` — Get articles at once
    
    **Permission**
    
    - `permission(view, articles)`
    
    **Parameters**
    
    | page | number | query | page number, default: 1 |
    | --- | --- | --- | --- |
    | size | number | query | page size, default: 10 |
    | q | string | query | text search |
    | scope | string | query | text search scope, should be title, content, or all. Default all. |
    | from | string | query | calendar filter |
    | to | string | query | calendar filter |
    | tags | string | query | tag filter, if there are many tags to filter, use duplicated parameters, e.g. /articles?tags=tag1&tags=tag2&tags=tag3 |
    | order | string | query | the order of the articles, should be "desc" or "asc". "desc" means reverse chronological order and "asc" means chronological order. default is "desc." |
    
    **Response**
    
    - **200** Success
        
        ```tsx
        [
        	{ Article }, { Article }, ...
        ]
        ```
        
    - **400** Invalid parameters
    
- **GET** `/articles/{id}` — Get one by ID, return Article
    
    **Permission**
    
    - `permission(view, articles)`
    
    **Parameters**
    
    - **id*** `string` *(path)* — Article ID
    
    **Response**
    
    - **200** Success
        
        ```tsx
        { Article }
        ```
        
    - **404** Article not found
    
- **POST** `/articles` — Create an article
    
    **Permission**
    
    - `permission(edit, articles)`
    
    **Parameters**
    
    - **body*** *(body)* — Article data to create
        
        ```tsx
        {
        	title: string;
        	...
        }
        ```
        
    
    **Response**
    
    - **200** Success
        
        ```tsx
        { Article }
        ```
        
    - **400** Invalid parameter (body error)
    
- **PUT** `/articles/{id}` — Update an article
    
    **Permission**
    
    - `permission(edit, articles)`
    
    **Parameters**
    
    - **id*** `string` *(path)* — Article ID to update
    - **body*** *(body)* — Article data to update
    
    **Response**
    
    - **200** Success
        
        ```tsx
        { Article }
        ```
        
    - **400** Invalid parameters (body error)
    - **404** Article not found
    
- **DELETE** `/articles/{id}` — Delete an article
    
    **Permission**
    
    - `permission(edit, articles)`
    
    **Parameters**
    
    - **id*** `string` *(path)* — Article ID to delete
    
    **Response**
    
    - **204** Success
    - **404** Article not found
    
- **GET** `/articles/metadata/{id}` — Get visitors and traffic statistics
    
    **Permission**
    
    - `permission(view, article-meta)`
    
    **Parameters**
    
    - **id*** `string` *(path)* — user ID
    
    **Response**
    
    - **200** Success
    
        ```tsx
        { Visitor }
        ```
    
    - **404** Article not found
    
- **POST** `/articles/like` — Like this article
    
    **Permission**
    
    - `permission(edit, likes)`
    
    **Parameters**
    
    - **body*** *(body)*
        
        ```tsx
        {
        	article: string; // article ID
        	visitor: string; // visitor ID
        }
        ```
        
    
    **Response**
    
    - **204** Success
    - **400** Invalid parameter
    - **500**
    
- **POST** `/articles/reset-like` — Reset "like" status of this article
    
    **Permission**
    
    - `permission(edit, likes)`
    
    **Parameters**
    
    - **body*** *(body)*
        
        ```tsx
        {
        	article: string; // article ID
        	visitor: string; // visitor ID
        }
        ```
        
    
    **Response**
    
    - **204** Success
    - **400** Invalid parameter
    

## Comments

TBD: 權限控制

- **GET** `/articles/{article-id}/comments` — Get all comments by article ID
    
    **Permission**
    
    - `permission(view, comments)`
    
    **Parameters**
    
    - **article id*** `string` *(path)* — article ID to list all comment
    
    **Response**
    
    - **200** Success
        
        ```tsx
        [ 
        	{ Comment }, { Comment }, ...
        ]
        ```
        
    - **404** Article not found
    
- **POST** `/articles/{article-id}/comments` — Create a new comment
    
    **Permission**
    
    - `permission(edit, comments)`
    
    **Parameters**
    
    - **article id*** `string` *(path)* — article ID to list all comment
    - **body*** *(body)*
        
        ```tsx
        {
        	comment: string;
        }
        ```
        
    
    **Response**
    
    - **204** Success
    - **400** Invalid parameter
    - **404** Article not found
    
- **PUT** `/articles/{article-id}/comments/{comment-id}` — Update a comment
    
    **Permission**
    
    - `permission(edit, comments)`
    
    **Parameters**
    
    - **article id*** `string` *(path)* — Article ID to delete
    - **comment id*** `string` *(path)* — Comment ID to update
    - **body*** *(body)*
        
        ```tsx
        {
        	comment: string;
        }
        ```
        
    
    **Response**
    
    - **204** Success
    - **400** Invalid parameter
    - **404** Article or tag not found
    
- **DELETE** `/articles/{article-id}/comments/{comment-id}` — Delete a comment
    
    **Permission**
    
    - `permission(edit, comments)`
    
    **Parameters**
    
    - **id*** `string` *(path)* — Article ID
    - **comment id*** `string` *(path)* — Comment ID to delete
    
    **Response**
    
    - **204** Success
    - **404** Article or tag not found

## Tags

- **GET** `/articles/tags` — Get all tags at once
    
    **Permission**
    
    - `permission(view, articles)`
    
    **Response**
    
    - **200** Success
        
        ```tsx
        [ 
        	{ Tag }, { Tag }, ...
        ]
        ```
        
    
- **POST** `/articles/tags` — Create a new tag
    
    **Permission**
    
    - `permission(edit, articles)`
    
    **Parameters**
    
    - **body*** *(body)*
        
        ```tsx
        {
        	name: string;
        }
        ```
        
    
    **Response**
    
    - **204** Success
    - **400** Invalid parameter
    
- **PUT** `/articles/tags/{id}` — Update a tag
    
    **Permission**
    
    - `permission(edit, articles)`
    
    **Parameters**
    
    - **id*** `string` *(path)* — Article ID to delete
    - **body*** *(body)*
        
        ```tsx
        {
        	name: string;
        }
        ```
        
    
    **Response**
    
    - **204** Success
    - **400** Invalid parameter
    - **404** Tag not found
    
- **DELETE** `/articles/tags/{id}` — Delete a tag
    
    **Permission**
    
    - `permission(edit, articles)`
    
    **Parameters**
    
    - **id*** `string` *(path)* — Tag ID to delete
    
    **Response**
    
    - **204** Success
    - **404** Article not found

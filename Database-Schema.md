## Summary
The goal of this page is to provide an in-depth thought process for designing the database schema for this application. This will start with some common use cases for the application. From that, we will derive some entities that should exist and what their responsibilities are. Then we will consider the relationships between these entities and eventually arrive at a completed ERD Diagram.

## Use Cases
1. Unauthenticated users can create an account with an email, username and password.
2. Unauthenticated users can log in to an existing account with an email or username, and a password.
3. Unauthenticated users who have forgotten their password can reset it through the email that they signed up with.
4. Authenticated users can join communities, groups of people with common interests.
5. Authenticated users can create posts in communities, even ones they have not joined.
6. Authenticated users can comment on posts.
7. Authenticated users can reply to comments.
8. Authenticated users can upvote or downvote on posts.
9. Authenticated users can upvote or downvote comments.
10. Authenticated users can delete their own posts, nobody else's.
11. Authenticated users can delete their own comments.
12. Authenticated users can leave communities.
13. Authenticated users get a feed of recent/popular posts from communities that they belong to.
14. Authenticated users can delete their account
15. Authenticated users can logout

## Some Edge Case Questions
#### 1. What should happen to a user's posts when they delete their account?
A: All their posts should be deleted too.

#### 2. What should happen to a users' comments when they delete their account?
A: All their comments should be deleted too.

#### 3. What should happen to a user's votes when they delete their account?
A: All their votes can stay, set the user attribute to null though

#### 4. What should happen to the comments on a post when it is deleted?
A: All the comments should be deleted

#### 5. What should happen to the votes on a post when it is deleted?  
A: All the votes should be deleted too.

#### 6. What should happen to the replies to a comment when it is deleted?
A: All the replies should be deleted too

#### 7. What should happen to the votes on a comment when it is deleted?
All the votes should be deleted too

#### 8. Should users be allowed to edit a post?
No, users should not be allowed to edit a post

#### 9. Should users be allowed to edit a comment?
A: No, users should not be allowed to edit a comment

## Entities and Non-Relational Attributes

### User Entity
* id
* email
* username
* password (hashed)

### Post Entity
* id
* title
* body
* images (not critical for MVP)

### Community Entity
* id
* name

### Comment Entity
* id
* body

### Vote Entity
* number
* sign

## Relationships
### Users and Communities
A single user can belong to many communities

A single community can have many users

Therefore, this is a **many-to-many** relationship

### Users and Posts
A single user can have many posts

A single post can only belong to one user

Therefore, this is a **many-to-one** relationship

### Users and Comments
A single user can have many comments

A single comment can only belong to one user

Therefore, this is a **many-to-one** relationship

### Users and Votes
A single user can have many votes

A single vote can only belong to one user

Therefore, this is a **many-to-one** relationship

### Communities and Posts
A single community can have many posts

A single post can only belong to one community

Therefore, this is a **many-to-one** relationship

### Communities and Comments
A single community can have many comments

A single comment can only belong to one community

Therefore, this is a **many-to-one** relationship

### Communities and Votes
No relationship between communities and votes

### Posts and Comments
A single post can have multiple comments

A single comment can only be for one post

Therefore, this is a **many-to-one** relationship

### Posts and Votes
A single post can have multiple votes

A single vote can only be for one post

Therefore, this is a **many-to-one** relationship

### Comment and Votes
A single comment can have multiple votes

A single vote can only be for one comment

Therefore, this is a **many-to-one** relationship

### Comments and Comments
A single comment can have multiple comment responses

A single response comment can only be for one comment

Therefore, this is a **many-to-one** relationship

### Schema Diagram
![image](https://user-images.githubusercontent.com/39068407/107981413-425f3e80-6f7f-11eb-9cbd-20d0d7f52ca9.png)



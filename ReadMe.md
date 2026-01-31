# Module 8 – Lab 4: Redis Integration

## Overview
This lab demonstrates how Redis can be incorporated into the blogging system
designed in Lab 1 to improve performance. Redis is added as an in-memory caching
layer while keeping the existing database design unchanged.

---

## Incorporating Redis into the Existing Design

Using the logical database diagram from Lab 1 (User, Post, Comment, Like), an
additional component representing Redis is added to the system architecture.
Redis does not replace the database. Instead, it is used to temporarily store
frequently accessed data so that it can be retrieved more quickly.

---

## Updated System Diagram with Redis

The diagram below shows how Redis fits into the blogging system.  
Arrows indicate the direction of data flow between the application, Redis, and
the main database.

Client
  |
  v
Application Server
  |        \
  v         v
Redis     Main Database
(Cache)  (MongoDB / MySQL)


- The application server checks Redis before querying the database.
- If the data is not found in Redis, the database is queried.
- The retrieved data is then stored in Redis for future requests.

---

## Data Flow Explanation 

### Reading a Blog Post
When a user requests a blog post, the following data flow occurs:

Application Server → Redis
- If the post exists in Redis, it is returned immediately:

Redis → Application Server → Client
- If the post does not exist in Redis, the application queries the database:

Application Server → Main Database → Application Server
Application Server → Redis (cache the post)
Application Server → Client

---

### Liking a Post
When a user likes a post, the data must be permanently stored in the database.

Application Server → Main Database (store like)
Application Server → Redis (update like count)


- The database remains the source of truth.
- Redis stores the updated like count so it can be retrieved quickly.

---

### Viewing Comments
Redis can also cache recent comments for a post.

Application Server → Redis

- If comments are cached, Redis returns them.
- If comments are not cached:

Application Server → Main Database
Main Database → Application Server
Application Server → Redis (cache recent comments)


---

## Summary
Redis is added as an extra component to the blogging system to improve performance.
By caching frequently accessed data such as blog posts, like counts, and recent
comments, Redis reduces database load and improves response times. The arrows
above illustrate how data flows between Redis and the database while maintaining
the database as the primary source of truth.

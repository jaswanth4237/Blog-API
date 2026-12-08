# 📘 Blog API – Node.js + Express + MySQL

A simple and clean RESTful API for managing **Authors** and their **Posts**.  
This project demonstrates:

- Relational database design (One-to-Many)
- Sequelize ORM usage
- Foreign key constraints with cascade delete
- Efficient data querying & nested resource endpoints
- Standard API structure (Controllers, Routes, Models)

---

## 🎯 Problem Statement

Blog applications need a reliable way to store authors and organize multiple blog posts under each author. Managing this data through ad-hoc database scripts makes the system difficult to maintain, reuse, and extend.

The Blog API solves this problem by providing a RESTful interface for:

- Creating and managing author records
- Creating and managing posts for specific authors
- Retrieving related author and post data
- Enforcing the one-to-many relationship between authors and posts
- Automatically deleting an author's posts when the author is deleted

---

## ✅ Solution

This project provides a Node.js and Express REST API backed by MySQL and Sequelize. It separates the application into:

- **Models** for authors and posts
- **Controllers** for request and database operations
- **Routes** for exposing REST endpoints
- **Environment configuration** for database credentials

Sequelize defines the `Author.hasMany(Post)` relationship and uses `author_id` as the foreign key. Cascade delete ensures that posts do not remain in the database after their author is removed.

---

## 🚀 Features

### 👤 Author Management
- Create a new author  
- Get all authors  
- Get a single author by ID  
- Update an author  
- Delete an author (with cascade → deletes all posts)

### 📝 Post Management
- Create a post linked to an author  
- Get all posts  
- Get a single post with author details  
- Update a post  
- Delete a post  
- Get all posts of a specific author  

---

# ⚙️ **Tech Stack**

- **Node.js**
- **Express.js**
- **MySQL**
- **Sequelize ORM**
- **dotenv**
- **Nodemon** (for development)

---

# 🛠️ **Project Setup Instructions**

## 1️⃣ Clone the repository
```bash
git clone <repository-url>
cd Blog-api
```

## 2️⃣ Install dependencies
```bash
npm install
```
## 3️⃣ Create a database in MySQL
Login to MySQL:-
```bash
mysql -u root -p
```
Create the database:-
```bash
CREATE DATABASE blog_api;
```
## 4️⃣ Create .env file
```
Inside project root, create .env:-
DB_HOST=localhost
DB_USER=root
DB_PASS=yourpassword
DB_NAME=blog_api
```

⚠️ .env is ignored in GitHub → use .env.example.

## 5️⃣ Start the server
```bash
npm run dev
```
Server runs at:-
```bash
http://localhost:3000
```
Expected Terminal Output:-
```bash
Database synced
Server running on http://localhost:3000
```

# 📚 API Documentation

---

## 👤 Author Routes

### Create Author
**POST** `/authors`
```json
{
  "name": "Jaswanth",
  "email": "jaswanth@example.com"
}
```

**Success response:** `201 Created`

### Get All Authors
**GET** `/authors`

**Success response:** `200 OK`

### Get Author by ID
**GET** `/authors/:id`

**Success response:** `200 OK`

**Not found:** `404 {"error":"Author not found"}`

### Update Author
**PUT** `/authors/:id`

```json
{
  "name": "Jaswanth Kumar",
  "email": "jaswanth.kumar@example.com"
}
```

**Success response:** `200 OK`

### Delete Author
**DELETE** `/authors/:id`

Deleting an author also deletes its posts through the cascade foreign-key relationship.

**Success response:** `204 No Content`

### Get Posts of an Author
**GET** `/authors/:id/posts`

**Success response:** `200 OK`

---

## 📝 Post Routes

### Create Post
**POST** `/posts`

```json
{
  "title": "Getting Started with APIs",
  "content": "REST APIs make client and server communication easier.",
  "author_id": 1
}
```

**Success response:** `201 Created`

**Invalid author:** `400 {"error":"Author does not exist"}`

### Get All Posts
**GET** `/posts`

Includes author details. Use the following query parameter to filter by author:

**GET** `/posts?author_id=1`

**Success response:** `200 OK`

### Get Post by ID
**GET** `/posts/:id`

Includes the associated author.

**Success response:** `200 OK`

**Not found:** `404 {"error":"Post not found"}`

### Update Post
**PUT** `/posts/:id`

```json
{
  "title": "Updated API Guide",
  "content": "Updated post content."
}
```

**Success response:** `200 OK`

### Delete Post
**DELETE** `/posts/:id`

**Success response:** `204 No Content`

---

## 📋 Endpoint Summary

| Method | Endpoint | Description |
|---|---|---|
| POST | `/authors` | Create an author |
| GET | `/authors` | Get all authors |
| GET | `/authors/:id` | Get an author by ID |
| PUT | `/authors/:id` | Update an author |
| DELETE | `/authors/:id` | Delete an author and cascade-delete its posts |
| GET | `/authors/:id/posts` | Get all posts for an author |
| POST | `/posts` | Create a post |
| GET | `/posts` | Get all posts; optionally filter with `?author_id=:id` |
| GET | `/posts/:id` | Get a post and its author |
| PUT | `/posts/:id` | Update a post |
| DELETE | `/posts/:id` | Delete a post |


## 📊 Database Schema (ERD)

---

```
┌───────────────┐          1        ┌───────────────┐
│    Authors     │──────────────────▶│     Posts      │
└───────────────┘                   └───────────────┘
id (PK)                             id (PK)
name                                title
email (unique)                      content
createdAt                           author_id (FK)
updatedAt                           createdAt
                                    updatedAt
```
✔ One Author → Many Posts
✔ Cascade delete enabled

## 🧪 Postman Collection

---

A Postman collection (postman_collection.json) is included to test all API endpoints.

## 📂 Folder Structure

---

```
Blog-api/
├── config/
│   └── database.js
├── controllers/
│   ├── authorController.js
│   └── postController.js
├── models/
│   ├── Author.js
│   └── Post.js
├── routes/
│   ├── authorRoutes.js
│   └── postRoutes.js
├── .env.example
├── package.json
├── server.js
├── README.md
```

## 👤 Author
  **Jaswanth**

---

## 🏁 Conclusion

The Blog API demonstrates a practical RESTful implementation for managing authors and their posts. Its relational data model, Sequelize associations, controller-based structure, and clear endpoints provide a maintainable foundation for a blog backend.

The API can be extended with authentication, pagination, search, validation, image uploads, comments, or a frontend client.

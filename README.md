# Spring Boot Practical Questions – Summary

This workspace contains separate Spring Boot projects for each practical question plus a bonus API. Each project is a standalone Maven application with an in-memory data store and REST endpoints.

## Project Layout

- `question1-library-api` – Question 1: Library API  
- `question2-student-api` – Question 2: Student Registration API  
- `question3-Restaurant-Menu-api` – Question 3: Restaurant Menu API  
- `question4-E-Commerce-Product-api` – Question 4: E-Commerce Product API  
- `question5-Task-Management-api` – Question 5: Task Management API  
- `bonus-user-profile-api` – Bonus Question: User Profile API  

Run each project individually from its folder with:

- Windows PowerShell: `./mvnw spring-boot:run`

---

## Question 1 – Library API (`question1-library-api`)

**Model:** `Book`  
Fields: `id`, `title`, `author`, `isbn`, `publicationYear`  

**Base path:** `/api/books`  

**Endpoints:**
- `GET /api/books` – Get all books
- `GET /api/books/{id}` – Get book by ID
- `GET /api/books/search?title={title}` – Search books by title (partial match)
- `POST /api/books` – Add new book
- `DELETE /api/books/{id}` – Delete book

Sample data uses Rwanda-style authors and modern tech titles.

---

## Question 2 – Student Registration API (`question2-student-api`)

**Model:** `Student`  
Fields: `studentId`, `firstName`, `lastName`, `email`, `major`, `gpa`  

**Base path:** `/api/students`

**Endpoints:**
- `GET /api/students` – Get all students
- `GET /api/students/{studentId}` – Get student by ID
- `GET /api/students/major/{major}` – Get students by major
- `GET /api/students/filter?gpa={minGpa}` – Students with GPA ≥ `minGpa`
- `POST /api/students` – Register new student
- `PUT /api/students/{studentId}` – Update student information

Seed data includes multiple Rwandan students from local universities with different majors and GPAs.

---

## Question 3 – Restaurant Menu API (`question3-Restaurant-Menu-api`)

**Model:** `MenuItem`  
Fields: `id`, `name`, `description`, `price`, `category`, `available`

**Base path:** `/api/menu`

**Endpoints:**
- `GET /api/menu` – Get all menu items
- `GET /api/menu/{id}` – Get specific menu item
- `GET /api/menu/category/{category}` – Get items by category
- `GET /api/menu/available?available={true/false}` – Filter by availability
- `GET /api/menu/search?name={name}` – Search items by name
- `POST /api/menu` – Add new menu item
- `PUT /api/menu/{id}/availability` – Toggle item availability
- `DELETE /api/menu/{id}` – Remove menu item

Menu includes at least eight Rwandan dishes and drinks across all categories: appetizer, main course, dessert, beverage.

---

## Question 4 – E-Commerce Product API (`question4-E-Commerce-Product-api`)

**Model:** `Product`  
Fields: `productId`, `name`, `description`, `price`, `category`, `stockQuantity`, `brand`

**Base path:** `/api/products`

**Endpoints:**
- `GET /api/products` – Get all products  
  - Optional pagination: `?page={page}&limit={limit}`
- `GET /api/products/{productId}` – Get product details
- `GET /api/products/category/{category}` – Products by category
- `GET /api/products/brand/{brand}` – Products by brand
- `GET /api/products/search?keyword={keyword}` – Search in name or description
- `GET /api/products/price-range?min={min}&max={max}` – Products within price range
- `GET /api/products/in-stock` – Products with `stockQuantity > 0`
- `POST /api/products` – Add new product
- `PUT /api/products/{productId}` – Update product details
- `PATCH /api/products/{productId}/stock?quantity={quantity}` – Update stock quantity
- `DELETE /api/products/{productId}` – Delete product

Seed data includes at least ten “Made in Rwanda” products from various categories (food, handcrafts, fashion, gifts, electronics).

---

## Question 5 – Task Management API (`question5-Task-Management-api`)

**Model:** `Task`  
Fields: `taskId`, `title`, `description`, `completed`, `priority`, `dueDate`  
`priority` values: `"LOW"`, `"MEDIUM"`, `"HIGH"`  
`dueDate` format: `"YYYY-MM-DD"`

**Base path:** `/api/tasks`

**Endpoints:**
- `GET /api/tasks` – Get all tasks
- `GET /api/tasks/{taskId}` – Get task by ID
- `GET /api/tasks/status?completed={true/false}` – Tasks by completion status
- `GET /api/tasks/priority/{priority}` – Tasks by priority
- `POST /api/tasks` – Create new task
- `PUT /api/tasks/{taskId}` – Update task
- `PATCH /api/tasks/{taskId}/complete` – Mark task as completed
- `DELETE /api/tasks/{taskId}` – Delete task

Seed tasks are Rwanda-context to-dos such as Umuganura preparation, Irembo portal updates, and community Umuganda.

---

## Bonus – User Profile API (`bonus-user-profile-api`)

**Model:** `UserProfile`  
Fields: `userId`, `username`, `email`, `fullName`, `age`, `country`, `bio`, `active`

**Response Wrapper:** `ApiResponse<T>`  
Fields: `success` (boolean), `message` (String), `data` (T)

**Base path:** `/api/users`

**Endpoints (all return `ApiResponse`):**
- `GET /api/users` – Get all user profiles
- `GET /api/users/{id}` – Get profile by ID
- `POST /api/users` – Create new profile
- `PUT /api/users/{id}` – Update profile
- `DELETE /api/users/{id}` – Delete profile
- `GET /api/users/search/username?username={username}` – Search by username
- `GET /api/users/search/country?country={country}` – Search by country
- `GET /api/users/search/age-range?minAge={min}&maxAge={max}` – Search by age range
- `POST /api/users/{id}/activate` – Activate profile
- `POST /api/users/{id}/deactivate` – Deactivate profile

**Example response:**

```json
{
  "success": true,
  "message": "User profile created successfully",
  "data": {
    "userId": 1,
    "username": "alice_ineza",
    "email": "alice.ineza@example.rw"
  }
}
```


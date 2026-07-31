# E-Commerce REST API

## Student Information

- Student Name: Dina Aiman Albustanji
- Student ID: 120232211004

## Project Description

This project is a REST API for an e-commerce system developed using Node.js, Express.js, and Neon PostgreSQL.

The API provides endpoints for managing products, categories, and users. It supports creating, retrieving, updating, deleting, and deactivating records.

## Technologies Used

- Node.js
- Express.js
- PostgreSQL
- Neon PostgreSQL
- Postman
- pg
- dotenv
- cors
- nodemon

## Project Structure

```text
src/
├── config/
│   └── database.js
├── controllers/
│   ├── productsController.js
│   ├── categoriesController.js
│   └── usersController.js
├── routes/
│   ├── productsRoutes.js
│   ├── categoriesRoutes.js
│   └── usersRoutes.js
├── middleware/
│   └── errorHandler.js
├── app.js
└── server.js
```

## Installation

Install the project dependencies:

```bash
npm install
```

## Environment Variables

Create a `.env` file in the project root and add:

```env
PORT=3000
DATABASE_URL=your_neon_postgresql_connection_string
```

The real `.env` file must not be uploaded to GitHub or included in the submitted project folder.

A safe example is available in:

```text
.env.example
```

## Running the Project

Run the project in development mode:

```bash
npm run dev
```

Run the project normally:

```bash
npm start
```

The server runs at:

```text
http://localhost:3000
```

## API Endpoints

### Products

- `GET /api/products`
- `GET /api/products/:id`
- `POST /api/products`
- `PUT /api/products/:id`
- `PATCH /api/products/:id/deactivate`
- `DELETE /api/products/:id`

### Categories

- `GET /api/categories`
- `GET /api/categories/:id`
- `POST /api/categories`
- `PUT /api/categories/:id`
- `DELETE /api/categories/:id`

### Users

- `GET /api/users`
- `GET /api/users/:id`
- `POST /api/users`
- `PATCH /api/users/:id/status`

## HTTP Status Codes

- `200 OK` - Request completed successfully
- `201 Created` - Record created successfully
- `400 Bad Request` - Invalid or incomplete request data
- `404 Not Found` - Route or record not found
- `409 Conflict` - Duplicate value or database conflict
- `500 Internal Server Error` - Unexpected server error

## Validation

The API validates:

- Required fields
- Positive record identifiers
- Product names and SKUs
- Product prices
- Product stock quantities
- Category names
- User names and email addresses
- User roles
- User active status
- Duplicate product SKUs
- Duplicate category names
- Duplicate user email addresses
- Missing database records
- Invalid JSON request bodies

## Database Security

All SQL queries that receive external values use parameterized queries such as `$1`, `$2`, and `$3`.

The real Neon connection string and database password are stored only inside the `.env` file.

## Postman Testing

The exported Postman Collection is located at:

```text
postman/Ecommerce API.postman_collection.json
```

The Collection contains successful and failed test cases for products, categories, users, invalid JSON, duplicate values, missing records, and unknown routes.

## Screenshots

Postman test screenshots are stored inside:

```text
screenshots/
```

The screenshots show the HTTP method, endpoint, request body when required, actual status code, and JSON response.

## Main Commands

```bash
npm install
npm run dev
npm start
```
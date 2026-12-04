# Online Store – Full-Stack Web Application

A full-stack e-commerce website built as a team project during my B.Sc. in Computer Science at the College of Management Academic Studies (COLMAN).

The site has two kinds of users:

- **Customers** browse products by category, add items to a cart and place orders.
- **Managers** manage the catalog: create categories, add, update and delete products, and track stock.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Client | HTML, CSS, JavaScript |
| Server | Node.js, Express (REST API) |
| Database | MongoDB with Mongoose |

## Project structure

```
HomePage/    Landing page, sign-up and login
Store/       Store pages for customers and managers
Server1.js   Express server, data models and API routes
```

## Main API routes

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/categories` | List all categories |
| POST | `/categories` | Create a category |
| GET | `/items?category=<name>` | List the products in a category |
| POST | `/products` | Add a product |
| PUT | `/products/:id` | Update a product's name, price, stock or features |
| DELETE | `/products/:name` | Delete a product |

## Data model

- **Customer** – id, username, city, credit
- **Manager** – id, username, city
- **Item** – name, price, category, stock, company, RGB / wireless flags (unique per name + category)
- **Order** – order id, customer id, items, quantity, total price
- **Category** – unique name

## Running locally

1. Install [Node.js](https://nodejs.org) and get a MongoDB connection string (for example from MongoDB Atlas).
2. Install the dependencies:
   ```bash
   npm install express mongoose
   ```
3. Set the connection string as an environment variable:
   ```bash
   # macOS / Linux
   export MONGODB_URI="mongodb+srv://<user>:<password>@<cluster>/"
   # Windows (PowerShell)
   $env:MONGODB_URI="mongodb+srv://<user>:<password>@<cluster>/"
   ```
4. Start the server and open http://localhost:3000:
   ```bash
   node Server1.js
   ```

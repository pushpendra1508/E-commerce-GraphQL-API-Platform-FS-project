🛍️ E-commerce GraphQL Platform
This is a full-stack e-commerce application featuring a robust GraphQL API built with Node.js and a modern, responsive React frontend using Vite and Tailwind CSS. The platform is designed to handle user authentication, product management, and order processing for both customers and administrators.

🚀 Features
Customer Functionality
User Authentication: Register and log in using email and password, secured by JWT.

Product Browsing: View a list of products with built-in search, filtering (e.g., by price, stock), and sorting capabilities.

Order Management: Place new orders, view personal order history, cancel orders that are still pending, and delete cancelled or invalid orders.

Admin Functionality (Role-based Access Control)
Admin Dashboard: A protected area accessible only to users with the "admin" role.

Product CRUD: Create, Read, Update, and Delete products.

Category CRUD: Create, Read, Update, and Delete product categories.

Full Order Management: View all orders and update their status (e.g., pending, paid, shipped, delivered).

🛠️ Tech Stack
Backend (/)
Framework: Node.js/Express.

API: GraphQL with Apollo Server 5 and @as-integrations/express5.

Database: MongoDB (via Mongoose ODM).

Authentication: JWT, bcryptjs for password hashing.

Other Tools: dataloader for efficient data fetching, joi for schema validation.

Frontend (/ecommerce-ui)
Framework: React (using Hooks and Functional Components).

Build Tool: Vite.

State/Data: Apollo Client for connecting to the GraphQL API.

Styling: Tailwind CSS.

⚙️ Prerequisites
Node.js (version 16 or later is recommended, based on project dependencies).

MongoDB Instance (Local or cloud-hosted).

npm or yarn (npm is used in the lockfile).

💻 Installation and Setup
1. Backend Setup
The backend is located in the root directory.

Navigate to the backend directory:

Bash

cd ecommerce-graphql/ecommerce-graphql-6a4e077606408e4d4d3fac5bd9fe40d5d8339ad4
Install dependencies:

Bash

npm install
# or yarn install
Create a .env file in the root directory (/ranvijay9559/ecommerce-graphql/ecommerce-graphql-6a4e077606408e4d4d3fac5bd9fe40d5d8339ad4) and add the following variables:

Code snippet

# Database connection string
MONGO_URI=mongodb://localhost:27017/ecommerce_db 

# Secret key for JWT signing (e.g., a long random string)
JWT_SECRET=your_jwt_secret_key

# Port for the server (default is 4000)
PORT=4000 
The server will start at http://localhost:4000/graphql.

Run the server:

Bash

npm run dev
This uses nodemon to watch for changes.

2. Frontend Setup
The frontend application is located in the ecommerce-ui directory.

Navigate to the frontend directory:

Bash

cd ecommerce-ui
Install dependencies:

Bash

npm install
# or yarn install
Run the application:

Bash

npm run dev
The client application should now be running and connected to the backend API at http://localhost:4000/graphql.

🔑 Admin Access
For testing administrative features:

Manually register a user through the Register page.

In your MongoDB client, find the newly created user in the users collection.

Manually update the user's role field from "customer" to "admin".

Log in with the updated admin account to access the /admin dashboard.
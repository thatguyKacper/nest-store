## Nest Store Application

### Project Overview

The Nest Store is a full-stack web application designed to allow users to browse products, manage a shopping cart, and place orders. The application includes both customer-facing features and an administrative panel for product management.

### Technology Stack

| Component | Technology | Role |
| :--- | :--- | :--- |
| Backend/API | NestJS (Node.js) | Server-side logic, API endpoints, business logic. |
| Database | MySQL | Persistent storage for users, products, and orders. |
| Frontend UI | Bootstrap (CSS Framework) | Responsive styling and layout utility. |
| Templating | Handlebars (HBS) | Dynamic HTML generation on the server. |

### Application Scope (Pages and Features)

| Page | Features | Access Level |
| :--- | :--- | :--- |
| Home | Displays a welcome message and promotional images. | Public |
| About | Provides information regarding the store and the development team. | Public |
| Products | Lists all available products. Clicking a product displays its detailed information. | Public |
| Cart | Displays the list of selected products and calculates the total price. Allows users to remove products and finalize purchases. | User (Requires Login) |
| Login | Form for existing users to authenticate. | Public |
| Register | Form for new users to create an account. | Public |
| My Orders | Displays the purchase history (all orders placed by the logged-in user). | User (Requires Login) |
| Admin Panel | Contains full CRUD (Create, Read, Update, Delete) functionality for managing the store's product catalog. | Admin Only |

### Conceptual Data Model

The core logic of the application revolves around the interaction between four main conceptual entities: User, Product, Order, and Item.

### Class Definitions

- **User:** Represents the customer. Attributes include `id`, `name`, `email`, and `password`. Users place `Orders`.

- **Product:** Represents an item available for sale. Attributes include `id`, `name`, `description`, and `image`.

- **Order:** Represents a successful transaction placed by a `User`. An `Order` is composed of one or more `Items`.

- **Item:** Represents a specific line item within an `Order`, linking the `Order` to a specific `Product` and storing the quantity/price at the time of purchase.
# The Cookbook

**A full-stack recipe management web application combining interactive design, personalized meal discovery, and a scrapbook-inspired user experience.**

Developed as part of CMP 257 — Web Application Programming at the American University of Sharjah, Spring 2026.

## Overview

The Cookbook is an interactive culinary platform designed to help users discover recipes, organize personal recipe collections, and simplify meal planning.

Inspired by traditional homemade cookbooks and scrapbooks, the application combines original digital illustrations with functional web development to create an engaging alternative to conventional recipe management platforms.

The application integrates a Java-based backend, a relational MySQL database, and a responsive frontend built with HTML, CSS, JavaScript, and Bootstrap.

## Key Features

### Interactive Homepage

- Original illustrated navigation elements and background artwork.
- Interactive access to recipes, personal profiles, shopping lists, and recipe recommendations.
- Consistent visual identity inspired by homemade culinary scrapbooks.

### Recipe Discovery

- Searchable recipe collections and category-based filtering.
- Recipe cards containing ingredients, preparation times, nutritional information, ratings, and cooking instructions.
- Dynamic retrieval and rendering of recipe information from a relational database.

### Pick for Me

- Interactive recipe recommendation feature designed to assist users with meal selection.
- Filters based on user preferences, meal categories, and ingredients.
- Rule-based recipe matching supported by curated database records.

### Personalized User Accounts

- User registration, login, and session management.
- Personalized saved recipe collections.
- User profile and account settings.

### Smart Shopping List

- Interactive ingredient selection directly from recipes.
- Automatic shopping list population.
- Downloadable shopping lists.
- Dynamic ingredient illustrations displayed within a virtual grocery basket.
- Persistent shopping list storage for authenticated users and session-based storage for guests.

## Design and User Experience

The Cookbook was designed around a warm, nostalgic scrapbook aesthetic, integrating digital illustrations with interactive functionality.

The visual approach emphasizes consistency, intuitive navigation, visual hierarchy, and an approachable culinary experience.

### Color Palette

| Color | Hex Code | Purpose |
|---|---|---|
| Golden Yellow | #F3C12C | Navigation and interface accents |
| Soft Cream | #FFE99E | Background and supporting elements |
| Deep Navy | #133951 | Typography and branding |

### Design Highlights

- Original illustrated navigation components.
- Scrapbook-inspired layouts and paper textures.
- Consistent typography and visual branding.
- Responsive navigation and recipe grids.
- Receipt-inspired shopping list interface.
- Interactive visual feedback based on user selections.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript, Bootstrap |
| Backend | Java 21, Jakarta Servlets 6.0 |
| Database | MySQL, SQL |
| Database Connectivity | JDBC, MySQL Connector/J |
| Data Exchange | JSON, Jackson, JavaScript Fetch API |
| Application Server | Apache Tomcat 10.1 |
| Development Environment | Eclipse IDE, Visual Studio Code |
| Version Control | Git, GitHub |

## Application Architecture

The application follows a layered client-server architecture that separates interface presentation, application logic, and database operations.

**Presentation Layer**

HTML, CSS, JavaScript, and Bootstrap manage interface design, dynamic content rendering, navigation, and user interactions.

**Controller Layer**

Java Servlets receive HTTP requests, process user actions, and coordinate communication between the frontend and the data access layer.

**Model Layer**

Java classes represent application entities such as recipes, shopping list items, and saved recipe requests.

**Data Access Layer**

Data Access Object (DAO) classes manage database interactions through JDBC, separating SQL operations from application logic.

**Database Layer**

MySQL manages relational data, including user accounts, recipes, ingredients, saved collections, and shopping lists.

This architecture applies object-oriented programming principles, encapsulation, inheritance, and separation of concerns to improve maintainability and code reusability.

## Database Design

The application uses a relational MySQL database named `cookbook_app`.

| Table | Purpose |
|---|---|
| `users` | User account information |
| `recipes` | Recipe details and nutritional information |
| `ingredients` | Ingredient records |
| `recipe_ingredients` | Many-to-many relationships between recipes and ingredients |
| `recipe_images` | Recipe image mappings |
| `saved_recipes` | Personalized recipe collections |
| `shopping_list` | User-selected shopping list ingredients |
| `curated_recipes` | Categorized recipe data supporting recommendations |

The database implementation utilizes primary keys, foreign keys, relational constraints, SQL joins, aggregation, prepared statements, and CRUD operations.

## Repository Structure

- `TheCookbook/` — Main Eclipse web application project.
  - `src/main/java/` — Java application logic, models, servlets, and database access.
  - `src/main/webapp/` — Web interfaces, frontend resources, and web application files.
  - `.settings/` — Eclipse project configuration.
  - `.classpath` — Java build path and library configuration.
  - `.project` — Eclipse project definition.
- `import_all_recipes(with user table).sql` — Database initialization, schema creation, and recipe data.
- `img-mapping.sql` — Recipe image associations.
- `or-file(changed).sql` — Curated recipe categorization and ingredient matching.

## Installation and Local Setup

### Prerequisites

- Java Development Kit 21
- Eclipse IDE with enterprise Java and web development support
- Apache Tomcat 10.1
- MySQL Server
- MySQL Workbench or another MySQL client
- MySQL Connector/J
- Jackson JSON libraries
- Git

### 1. Clone the Repository

`git clone https://github.com/LanaNameer594/The-Cookbook.git`

### 2. Initialize the Database

Open your MySQL client and execute the following SQL scripts in order:

1. `import_all_recipes(with user table).sql`
2. `img-mapping.sql`
3. `or-file(changed).sql`

These scripts initialize the application database, populate recipe information, establish image mappings, and prepare curated recipe data.

**Warning:** The initialization script drops and recreates the `cookbook_app` database. Back up any existing data before executing it.

### 3. Import the Eclipse Project

- Open Eclipse.
- Navigate to File → Import → General → Existing Projects into Workspace.
- Select the `TheCookbook` directory.
- Configure Java 21 and Apache Tomcat 10.1 as the project runtime.

### 4. Configure Dependencies

Ensure MySQL Connector/J and the Jackson Core, Annotations, and Databind libraries are available in the project build path and deployment configuration.

The existing Eclipse configuration may contain machine-specific library paths. Update these paths to match your local development environment.

### 5. Configure the Database Connection

Update the application's database connection configuration with your local MySQL host, port, username, and password.

Do not commit personal database credentials to the repository.

### 6. Run the Application

- Add the project to the configured Apache Tomcat server.
- Start the server through Eclipse.
- Open the deployed application through the `TheCookbook` context path and navigate to the homepage.

The default application context is:

`http://localhost:8080/TheCookbook/`

The exact homepage URL may depend on the deployment configuration.

## Application Demo

https://drive.google.com/drive/folders/1BISUyrfKpbgW9UdvkI2bMWZczT42mIZ4?usp=sharing

## My Contributions — Lana Al-Shaikhli

**Role: UI/UX Designer & Frontend Developer**

As part of a four-member development team, I contributed primarily to frontend development, interactive design, and the application's visual identity.

My individual contributions included:

- Designing and implementing the homepage and its interactive functionalities.
- Creating original illustrations for navigation items, interface elements, and the homepage background.
- Designing the visual layouts of the profile and recipe pages.
- Translating creative concepts into functional HTML, CSS, and JavaScript interfaces.
- Maintaining a cohesive scrapbook-inspired visual experience across my assigned interfaces.
- Collaborating on full-stack application integration and version control using GitHub.

This project allowed me to combine computer science, interface design, digital illustration, and collaborative software development within a functional application.

## Key Learning Outcomes

- Full-stack web application development.
- UI/UX design and interactive interface implementation.
- Object-oriented software architecture.
- Frontend and backend integration.
- Relational database design and management.
- HTTP request handling and JSON data exchange.
- Collaborative development and version control.
- Debugging across frontend, backend, and database layers.

## Future Improvements

- Expand structured recipe filtering and dietary categorization.
- Improve saved recipe management, including the ability to remove bookmarked recipes.
- Refine mobile responsiveness and accessibility.
- Improve recipe recommendation capabilities.
- Introduce environment-based database configuration and more portable dependency management.
- Deploy the application to a publicly accessible hosting environment.

## Project Team

- Jumana Shaikh
- Lana Al-Shaikhli
- Marim Ibrahim
- Yara Santouh

## Academic Context

**Institution:** American University of Sharjah (AUS)

**Department:** Computer Science and Engineering

**Course:** CMP 257 — Web Application Programming

**Semester:** Spring 2026

**Instructor:** Dr. Dana Dghaym

Developed as a collaborative academic software development project.

## Acknowledgments

Recipe data was sourced from the [Better Recipes for a Better Life dataset](https://www.kaggle.com/datasets/thedevastator/better-recipes-for-a-better-life) on Kaggle.

AI-assisted development tools were used during backend planning, debugging, database troubleshooting, and interface refinement, as documented in the final project report.

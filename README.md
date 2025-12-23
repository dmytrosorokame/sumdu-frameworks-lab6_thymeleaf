# Spring Boot Books Application

## Lab 6 - Thymeleaf Templating in Spring MVC

This project demonstrates server-side rendering in Spring MVC using Thymeleaf templating engine, showcasing dynamic HTML page generation, form binding, conditional elements, fragments (layout), and internationalization (i18n).

## Theoretical Overview of Thymeleaf

### What is Thymeleaf?

**Thymeleaf** is a modern server-side templating engine for Java that enables the creation of dynamic web pages. Unlike JSP, Thymeleaf works as a library rather than being part of the servlet container, making it more flexible and independent.

### Role of Thymeleaf in Spring MVC

In Spring MVC, Thymeleaf serves as the **View Layer** (presentation layer):

1. **Integration with Spring MVC**: Thymeleaf automatically integrates with Spring Boot through the `spring-boot-starter-thymeleaf` dependency
2. **Template Processing**: Controllers return template names (e.g., `"books"`), and Spring MVC locates the corresponding file in `src/main/resources/templates/`
3. **Rendering**: Thymeleaf processes the template, substitutes data from the Model, and generates the final HTML
4. **Natural Templates**: Templates can be opened in a browser as regular HTML (with fallback text), simplifying development

### Key Advantages of Thymeleaf

- **Natural Templates**: HTML templates can be viewed in a browser without a server
- **Powerful Syntax**: Support for iterations, conditions, fragments, and internationalization
- **Type-safe**: Integration with Spring Expression Language (SpEL)
- **Easy Integration**: Automatic configuration in Spring Boot
- **Fragments**: Ability to create reusable components (layouts)

## Project Overview

A web application for managing a catalog of books and comments, implemented using Spring Boot with Spring MVC and Thymeleaf:

- **Domain Layer**: Book and Comment domain models
- **Service Layer**: Business logic with validation (BookService, CommentService)
- **Repository Layer**: JDBC implementations for data access
- **Web Layer**: Spring MVC controllers (@Controller) with Thymeleaf templates for view rendering

## Technologies

- **Java**: 17
- **Spring Boot**: 3.2.0
- **Spring MVC**: Controllers, DispatcherServlet, request routing
- **Thymeleaf**: Server-side templating engine for HTML rendering
- **H2 Database**: File-based database
- **Maven**: Build tool
- **Jackson**: JSON serialization (for API endpoints)

## Application Structure and Controller-Template Interaction

The application follows **layered architecture**: Controllers → Templates → Services → Repositories.

**Request Flow Example**:

1. User requests `GET /books` → `BooksController.listBooks()` adds data to Model and returns `"books"`
2. Spring MVC locates `templates/books.html` → Thymeleaf processes template with Model data
3. Template uses `th:each`, `th:if`, `th:text` to render dynamic content
4. Final HTML is sent to client

**Form Binding Example**:

- `GET /books/add` → Controller adds empty `Book` to Model → Template renders form with `th:object="${book}"`
- `POST /books/add` → Spring MVC binds form data to `Book` → Service validates and saves

## Project Structure

```
spring-boot-books-app/
├── pom.xml
├── src/main/java/sumdu/edu/ua/
│   ├── AppInit.java                    # Main Spring Boot application
│   ├── config/
│   │   ├── AppConfig.java             # Custom bean configuration
│   │   └── WebConfig.java             # Spring MVC and i18n configuration
│   ├── core/
│   │   ├── domain/                    # Domain models (Book, Comment, Page, PageRequest)
│   │   ├── port/                      # Repository interfaces
│   │   └── service/
│   │       ├── BookService.java       # Business logic with validation
│   │       └── CommentService.java    # Business logic with validation
│   ├── persistence/jdbc/
│   │   ├── JdbcBookRepository.java   # @Repository implementation
│   │   ├── JdbcCommentRepository.java # @Repository implementation
│   │   └── DbInit.java               # @Component for DB initialization
│   └── web/
│       ├── controller/
│       │   ├── BooksController.java          # @Controller for Thymeleaf views
│       │   ├── CommentsController.java       # @Controller for Thymeleaf views
│       │   ├── BooksApiController.java       # @RestController for JSON API
│       │   ├── CommentsApiController.java    # @RestController for JSON API
│       │   └── GlobalExceptionHandler.java   # @ControllerAdvice for error handling
│       └── http/                     # DTOs (ErrorResponse, CommentRequest, etc.)
├── src/main/resources/
│   ├── application.properties        # Spring Boot configuration
│   ├── schema.sql                    # Database schema
│   ├── initial-data.sql              # Initial test data
│   ├── messages.properties           # Ukrainian localization (default)
│   ├── messages_en.properties        # English localization
│   └── templates/                    # Thymeleaf HTML templates
│       ├── books.html                # Books list page
│       ├── book-form.html            # Book creation form
│       ├── book-comments.html        # Book details with comments
│       └── fragments/
│           └── header.html           # Header fragment (layout)
└── src/main/webapp/WEB-INF/views/   # JSP views (legacy, optional)
```

## Key Concepts

### Thymeleaf Template Features

**Iteration** (`th:each`):

```html
<li th:each="book : ${books}">
  <div th:text="${book.title}">Book Title</div>
</li>
```

**Conditional rendering** (`th:if` / `th:unless`):

```html
<div th:if="${!books.isEmpty()}">...</div>
<div th:unless="${!books.isEmpty()}" th:text="#{books.empty}">No books</div>
```

**Form binding** (`th:object` / `th:field`):

```html
<form th:object="${book}" th:action="@{/books/add}" method="post">
  <input th:field="*{title}" th:placeholder="#{form.title.placeholder}" />
</form>
```

**Fragments** (`th:replace`):

```html
<div th:replace="fragments/header :: header"></div>
```

**Internationalization** (`th:text`):

```html
<h1 th:text="#{books.title}">Books List</h1>
```

Language switching: add `?lang=en` or `?lang=uk` to URL

## Configuration

### application.properties

```properties
server.port=8080
spring.datasource.url=jdbc:h2:file:./data/guest;AUTO_SERVER=TRUE
spring.datasource.driver-class-name=org.h2.Driver
spring.thymeleaf.cache=false  # Disable cache in development
```

## Running the Application

### Prerequisites

- Java 17 or higher
- Maven 3.x

### Build and Run

```bash
# Build the project
mvn clean package

# Run the application
mvn spring-boot:run
```

### Access the Application

- **Books Catalog**: http://localhost:8080/books
- **Add Book**: http://localhost:8080/books/add
- **Book Details**: http://localhost:8080/books/{id}
- **Change Language**: Add `?lang=en` or `?lang=uk` to URL

## Templates Overview

Templates are located in `src/main/resources/templates/`. Each template demonstrates different Thymeleaf features:

### books.html - Books Catalog Page

**Purpose**: Displays a paginated list of books with search and sorting capabilities.

**Key Features**:

- **Iteration** (`th:each`): Loops through books collection
- **Conditional rendering** (`th:if`/`th:unless`): Shows empty state when no books
- **URL generation** (`th:href`): Dynamic links with query parameters
- **Internationalization** (`th:text="#{...}"`): Localized text from message properties
- **Fragment inclusion**: Reuses header fragment

**Example Usage**:

```html
<li th:each="book : ${books}" class="book-item">
  <a th:href="@{/books/{id}(id=${book.id})}">
    <div class="book-title" th:text="${book.title}">Book Title</div>
  </a>
</li>
```

### book-form.html - Book Creation Form

**Purpose**: Form for adding new books with validation.

**Key Features**:

- **Form binding** (`th:object`, `th:field`): Binds form fields to Book model
- **Error display**: Shows validation errors from controller
- **Internationalization**: All labels and placeholders are localized
- **Fragment inclusion**: Reuses header fragment

**Example Usage**:

```html
<form th:object="${book}" th:action="@{/books/add}" method="post">
  <input th:field="*{title}" th:placeholder="#{form.title.placeholder}" />
</form>
```

### book-comments.html - Book Details with Comments

**Purpose**: Displays book information and associated comments with pagination.

**Key Features**:

- **Nested data display**: Shows book info and related comments
- **Date formatting** (`#temporals.format`): Formats comment creation dates
- **Form submission**: Handles comment creation and deletion
- **Conditional delete buttons**: Shows delete option based on business rules
- **Pagination**: Comments pagination controls

**Example Usage**:

```html
<span th:text="${#temporals.format(comment.createdAt, 'dd.MM.yyyy HH:mm')}">
  01.01.2024 12:00
</span>
```

### fragments/header.html - Reusable Header Fragment

**Purpose**: Shared navigation header used across all pages.

**Key Features**:

- **Fragment definition** (`th:fragment`): Defines reusable header component
- **Fragment replacement** (`th:replace`): Includes fragment in other templates
- **Language switcher**: JavaScript-based locale switching
- **Active state**: Highlights current language
- **Navigation links**: Dynamic links with i18n support

**Example Usage**:

```html
<div th:replace="fragments/header :: header"></div>
<div th:replace="fragments/header :: header-styles"></div>
```

## Screenshots

The application supports internationalization with Ukrainian (default) and English languages. Below are screenshots demonstrating the application's functionality:

### Books Catalog

**Ukrainian (default)**:
![Books Catalog - Ukrainian](screenshots/books-catalog-ua.png)

**English**:
![Books Catalog - English](screenshots/books-catalog-en.png)

### Add Book Form

**Ukrainian**:
![Add Book - Ukrainian](screenshots/add-book-ua.png)

**English**:
![Add Book - English](screenshots/add-book-en.png)

### Book Details with Comments

**Ukrainian**:
![Book Details - Ukrainian](screenshots/one-book-ua.png)

**English**:
![Book Details - English](screenshots/one-book-en.png)

## Endpoints

### Web Pages

- `GET /books` - List books (query: `page`, `size`, `q`, `sort`, `lang`)
- `GET /books/add` - Show add book form
- `POST /books/add` - Create book (form data: `title`, `author`, `pubYear`)
- `GET /books/{id}` - Show book with comments
- `POST /books/{id}` - Add comment (form data: `author`, `text`)
- `POST /books/{id}` - Delete comment (form data: `commentId`, `_method=delete`)

### REST API

- `GET /api/books` - List books (JSON)
- `GET /api/books/{id}` - Get book (JSON)
- `POST /api/books` - Create book (JSON)
- `POST /api/comments` - Add comment (JSON)

## Business Rules

- **Book validation**: Title and author required, publication year > 0
- **Comment validation**: Author and text required
- **Comment deletion**: Only allowed within 24 hours of creation

## Conclusions: Advantages of Thymeleaf

### Thymeleaf vs JSP Comparison

#### 1. **Natural Templates**

- **Thymeleaf**: Templates can be opened directly in a browser as static HTML, making design and development easier
- **JSP**: Requires a servlet container to render, making it harder to preview templates

#### 2. **Form Binding Convenience**

- **Thymeleaf**: Seamless integration with Spring MVC form binding using `th:object` and `th:field`
  ```html
  <form th:object="${book}" th:action="@{/books/add}" method="post">
    <input th:field="*{title}" />
  </form>
  ```
- **JSP**: Requires manual form field mapping and more verbose syntax

#### 3. **Internationalization (i18n) Support**

- **Thymeleaf**: Built-in support with `th:text="#{message.key}"` and automatic locale resolution
  ```html
  <h1 th:text="#{books.title}">Books List</h1>
  ```
- **JSP**: Requires additional configuration and JSTL tags for i18n

#### 4. **Fragment Reusability**

- **Thymeleaf**: Powerful fragment system with `th:fragment` and `th:replace` for creating layouts
  ```html
  <div th:replace="fragments/header :: header"></div>
  ```
- **JSP**: Uses JSP includes or tag files, which are less flexible

#### 5. **Type Safety and Expression Language**

- **Thymeleaf**: Uses Spring Expression Language (SpEL) with strong type checking
- **JSP**: Uses JSP EL, which is less powerful and type-safe

#### 6. **Modern Development Experience**

- **Thymeleaf**: Works well with modern IDEs, supports HTML5, and integrates seamlessly with Spring Boot
- **JSP**: Older technology with less modern tooling support

### Key Benefits Demonstrated in This Project

1. **Easy Form Binding**: The `book-form.html` template demonstrates how Thymeleaf simplifies form handling with automatic data binding
2. **Multilingual Support**: The application seamlessly switches between Ukrainian and English using URL parameters (`?lang=en` or `?lang=uk`)
3. **Template Reusability**: The header fragment is reused across all pages, reducing code duplication
4. **Developer-Friendly**: Templates can be previewed in a browser without running the server, improving the development workflow

### Summary

Thymeleaf provides a modern, developer-friendly approach to server-side templating in Spring MVC applications. Its natural template philosophy, powerful expression language, and seamless Spring integration make it an excellent choice for building maintainable web applications with strong support for internationalization and form handling.

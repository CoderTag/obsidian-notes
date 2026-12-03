The eight fundamental "laws" or best practices for designing REST APIs that are clean, predictable, and easy for developers to integrate and maintain.

Here are the eight rules for senior-level API design:

- **1. Design around resources, not actions:** URLs should represent things (nouns like `/users` or `/orders`), not actions (verbs like `/getUsers` or `/createOrder`). The URL should identify the resource, while the standard HTTP method (GET, POST, DELETE) dictates the action being performed.

- **2. Make URLs predictable:** Be consistent with your resource naming. If you use "users" in one place, don't use "customers" or "customer profiles" elsewhere. Pick one convention (like plural nouns for collections) and use it everywhere so developers don't have to guess your structure.

- **3. Use HTTP methods for their actual purpose:** Rely on standard HTTP semantics instead of inventing custom rules.
    - **GET** retrieves data safely.
    - **POST** creates a new resource (and should be handled carefully as repeating it might create duplicates).
    - **PUT** replaces a resource entirely.
    - **PATCH** makes partial updates.
    - **DELETE** removes a resource.

- **4. Make status codes useful:** Never return a "200 OK" success code if the body of the response contains an error. Use standard HTTP status codes to communicate the high-level result, such as 201 for a newly created resource, 400 for an invalid request, 401/403 for permission issues, or 404 for a missing resource.

- **5. Keep errors consistent:** Instead of returning a generic "something went wrong" message, errors should be structured and predictable. Provide a specific error code, a helpful message, and the status. For validation failures, explicitly state which fields need attention.

- **6. Don't put everything in the URL path:** The URL path is strictly for identifying resources. If you need to filter, search, or sort data, use **query parameters** (e.g., `?status=active&sort=price`). However, never use query parameters to trigger actions (like `?action=delete`).

- **7. Treat API changes carefully (Versioning):** You must avoid breaking changes that damage existing clients. While adding a non-required field is usually safe, changing a response's structure requires versioning. Choose a consistent versioning strategy (like putting the version in the URL or request header) to give consumers a smooth migration path.

- **8. Keep request and response formats consistent:** Standardize your formatting across the entire API. If you choose a specific date format, pagination style, or property naming convention (like `created_at` vs. `createdAt`), stick to it.

Ultimately, the goal of a good API is not just to technically follow REST rules, but to **make the next endpoint look familiar**. Once a developer learns how one part of your API works, they should be able to make reasonable assumptions about the rest of it without constantly checking the documentation. Therefore, you should define your naming, error, and versioning patterns _before_ you start building individual endpoints.
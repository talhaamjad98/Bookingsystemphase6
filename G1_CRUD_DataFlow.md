# 1️⃣ CREATE – RResource (Sequence Diagram)

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant F as Frontend (form.js and resources.js)
    participant B as Backend (Express Route)
    participant V as express-validator
    participant S as Resource Service
    participant DB as PostgreSQL

    U->>F: Submit form
    F->>F: Client-side validation
    F->>B: POST /api/resources (JSON)

    B->>V: Validate request
    V-->>B: Validation result

    alt Validation fails
        B-->>F: 400 Bad Request + errors[]
        F-->>U: Show validation message
    else Validation OK
        B->>S: create Resource(data)
        S->>DB: INSERT INTO resources
        DB-->>S: Result / Duplicate error

        alt Duplicate
            S-->>B: Duplicate detected
            B-->>F: 409 Conflict
            F-->>U: Show duplicate message
        else Success
            S-->>B: Created resource
            B-->>F: 201 Created
            F-->>U: Show success message
        end
    end
```

# 2️⃣ READ — Resource (Sequence Diagram)

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant F as Frontend (resources.js)
    participant B as Backend (resources.routes.js)
    participant DB as PostgreSQL

    U->>F: Navigates to /resources
    F->>B: GET /api/resources
    B->>DB: SELECT * FROM resources ORDER BY created_at DESC
    DB-->>B: Returns rows
    alt Success (200)
        B-->>F: 200 OK (JSON Data)
        F-->>U: Render Resource List
    else Database Error (500)
        B-->>F: 500 Internal Server Error
        F-->>U: Show "Database error"
    end
```

# 3️⃣ UPDATE — Resource (Sequence Diagram)

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant F as Frontend (form.js)
    participant B as Backend (resources.routes.js)
    participant V as express-validator
    participant DB as PostgreSQL

    U->>F: Edits resource & clicks "Save"
    F->>B: PUT /api/resources/:id
    B->>V: Validate new data
    V-->>B: Validation result
    alt Validation fails (400)
        B-->>F: 400 Bad Request
    else Validation OK
        B->>DB: UPDATE resources SET ... WHERE id = $6
        DB-->>B: Updated Row
        alt Success (200)
            B-->>F: 200 OK
            F-->>U: Refresh list with updated data
        else Not Found (404)
            B-->>F: 404 Not Found
            F-->>U: Show "Resource not found"
        end
    end
```

# 4️⃣ DELETE — Resource (Sequence Diagram)

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant F as Frontend (resources.js)
    participant B as Backend (resources.routes.js)
    participant DB as PostgreSQL

    U->>F: Clicks "Delete" icon
    F->>B: DELETE /api/resources/:id
    B->>DB: DELETE FROM resources WHERE id = $1
    DB-->>B: rowCount result
    alt Success (204)
        B-->>F: 204 No Content
        F-->>U: Remove item from UI table
    else Not Found (404)
        B-->>F: 404 Not Found
        F-->>U: Show "Resource not found"
    end
```
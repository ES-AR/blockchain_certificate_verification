# Database Design

```mermaid
erDiagram
    CERTIFICATE {
        int id PK
        string student_name
        string reg_number
        string department
        string faculty
        string program
        string level
        string grad_year
        string issue_date
        string institution
        string certificate_file
        string passport_photo
        string certificate_hash UK
        string previous_hash
        int blockchain_index
        datetime uploaded_at
    }

    ADMIN {
        int id PK
        string username
        string email UK
        string password_hash
        datetime created_at
        string school_name
    }

    SUPER_ADMIN {
        int id PK
        string username
        string email UK
        string password_hash
        datetime created_at
    }

    SUPER_ADMIN ||--o{ ADMIN : "manages"
    ADMIN ||--o{ CERTIFICATE : "uploads & manages for institution"
```
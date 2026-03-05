# Structural Diagrams

```mermaid
classDiagram
    class FlaskApp {
        +run()
        +register_blueprint()
    }

    class AdminBP {
        <<Blueprint>>
        +register()
        +login()
        +logout()
        +dashboard()
        +upload_certificate()
        +edit_certificate(cert_id)
        +delete_certificate(cert_id)
        +success(cert_id)
    }

    class SuperAdminBP {
        <<Blueprint>>
        +login()
        +dashboard()
        +add_admin()
        +view_admin(admin_id)
        +edit_admin(admin_id)
        +delete_admin(admin_id)
        +logout()
    }

    class UserBP {
        <<Blueprint>>
        +verify_page()
        +about_page()
        +contact_page()
    }

    class Certificate {
        <<Entity>>
        +int id
        +String student_name
        +String reg_number
        +String department
        +String faculty
        +String program
        +String level
        +String grad_year
        +String issue_date
        +String institution
        +String certificate_file
        +String passport_photo
        +String certificate_hash
        +String previous_hash
        +int blockchain_index
        +DateTime uploaded_at
        +__repr__()
    }

    class Admin {
        <<Entity>>
        +int id
        +String username
        +String email
        +String password_hash
        +DateTime created_at
        +String school_name
        +set_password(password)
        +check_password(password) bool
        +__repr__()
    }

    class SuperAdmin {
        <<Entity>>
        +int id
        +String username
        +String email
        +String password_hash
        +DateTime created_at
        +set_password(password)
        +check_password(password) bool
        +__repr__()
    }

    class Blockchain {
        <<Module>>
        +get_last_hash()
        +add_block(data)
    }

    FlaskApp --> AdminBP : Registers
    FlaskApp --> SuperAdminBP : Registers
    FlaskApp --> UserBP : Registers

    AdminBP ..> Admin : Uses
    AdminBP ..> Certificate : Uses
    AdminBP ..> Blockchain : Uses

    SuperAdminBP ..> Admin : Uses
    SuperAdminBP ..> SuperAdmin : Uses

    UserBP ..> Certificate : Uses
```
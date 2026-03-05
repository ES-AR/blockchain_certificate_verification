# Non-Functional Requirements

### 1. Technology Stack
- **Framework**: The application shall be built using the Flask web framework (Python).
- **Database**: The primary database shall be SQLite (using SQLAlchemy ORM).
- **Templating**: Jinja2 shall be used for server-side HTML rendering.
- **Data Verification**: A custom blockchain data structure or equivalent cryptographic hashing (SHA-256) shall be used to ensure the immutability of certificates.

### 2. Security
- **Authentication**: Role-based access control (RBAC) shall be implemented using Flask sessions to separate Super Admins, Admins, and Guests.
- **Password Protection**: Passwords for Admins and Super Admins shall be securely hashed using Werkzeug (`generate_password_hash` and `check_password_hash`) before being stored.
- **Data Integrity**: Certificates shall be uniquely identified and verified by cryptographic hashes generated from the file contents and student metadata.
- **File Validation**: Uploaded certificates and passport photos must be validated against allowed extensions (`pdf`, `jpg`, `jpeg`, `png`) and use `secure_filename()` to prevent path traversal attacks.

### 3. Usability
- **Error Handling**: The system shall provide clear, user-friendly feedback via flash messages (e.g., success, warning, danger).
- **Search Capabilities**: Admins and Super Admins shall be able to easily search for records on their respective dashboards.
- **Verification Input**: The verification interface must support querying by either a registration number or the direct certificate hash.

### 4. Scalability and Performance
- **Local Storage**: Uploaded files (certificates and passports) are to be saved on the local file system (in `static/uploads/`) rather than the database to optimize database size and response time.
- **Efficient Queries**: SQLAlchemy shall manage database relationships and query execution efficiently to accommodate growing records of certificates.

### 5. Availability and Maintainability
- **Immutability Record**: The blockchain integration logic must be deterministic so that verification continuously works over time.
- **Routing**: Application routes shall be modularized into Blueprints (e.g., `admin_bp`, `super_admin_bp`, `user_bp`, `auth_bp`) to allow for easy maintenance.

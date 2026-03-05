# Certificate Verification System

Welcome to the **Certificate Verification System**! This application is designed to provide a secure, transparent, and verifiable way for institutions to issue student certificates, and for employers or any third party to verify them easily. The system uses a blockchain-inspired data structure to ensure data immutability.

## 🚀 Features

### Core Capabilities
* **Super Admin Dashboard:** Manage the administrative users across various institutions (schools).
* **Institution Admin Dashboard:** Upload, edit, and delete student certificates and details for a specific institution.
* **Public Verification Portal:** Anyone can enter a certificate's hash or registration number to verify its authenticity and view the student's details and passport photo.
* **Blockchain Immutability:** Each uploaded certificate is hashed alongside the student's data and stored as a "block" in a sequential chain, guaranteeing that the records have not been tampered with.

## 🛠️ Technology Stack

* **Backend:** Python, Flask
* **Database:** SQLite with SQLAlchemy ORM
* **Frontend:** HTML5, CSS3, Jinja2 Templating
* **Security:** Werkzeug Password Hashing, Cryptographic Hash Functions (SHA-256) for the Blockchain

## 📁 Project Structure

```
├── app.py                   # Main Flask application entry point
├── config.py                # Configuration settings
├── models/                  # Database models
│   ├── admin.py             # Admin and SuperAdmin models
│   └── models.py            # Certificate model
├── routes/                  # Flask Blueprints (Controllers)
│   ├── admin_routes.py      # Admin dashboard and upload routes
│   ├── super_admin_routes.py# Super Admin dashboard routes
│   ├── user_routes.py       # Public verification routes
│   └── admin_auth.py        # Authentication routes
├── blockchain/              # Blockchain logic
│   └── blockchain.py        # Core blockchain implementation
├── utils/                   # Utility scripts
│   └── hash_generator.py    # Generates unique certificate hashes
├── docs/                    # Architecture and Design Documentation
│   ├── user_requirements.md
│   ├── non_functional_requirements.md
│   ├── use_case_diagram.md
│   ├── use_case_descriptions.md
│   ├── behavioral_diagrams.md
│   ├── structural_diagrams.md
│   └── database_design.md
├── static/                  # Static assets (CSS, JS, Uploads)
│   └── uploads/             # Stores uploaded certificates and photos
├── templates/               # Jinja2 HTML templates
└── requirements.txt         # Python dependencies
```

## ⚙️ Getting Started (For Developers)

Follow these instructions to set up the project locally.

### Prerequisites

* Python 3.8+
* `pip` (Python package manager)

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository_url>
   cd <repository_folder>
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Initialize the Database:**
   The database (`instance/blockchain.db`) will be created automatically when you run the app for the first time. You can use the provided seeding scripts to create initial accounts.
   ```bash
   python seed_super_admin.py
   python seed_admin.py
   ```

5. **Run the Application:**
   ```bash
   python app.py
   ```
   The app will typically be available at `http://127.0.0.1:5000`.

## 📚 Documentation

For an in-depth understanding of the system's architecture, please refer to the markdown files located in the `docs/` directory.

* `user_requirements.md` - Outlines the functional requirements.
* `non_functional_requirements.md` - Details technical constraints.
* `use_case_diagram.md` - Visualizes system interactions (Mermaid flowchart).
* `use_case_descriptions.md` - Provides detailed descriptions of core use cases.
* `behavioral_diagrams.md` - Shows a sequence diagram for certificate verification.
* `structural_diagrams.md` - Displays a class diagram of the application.
* `database_design.md` - Illustrates the Entity-Relationship (ER) model.

## 🛡️ Security Note

Uploaded files (certificates and passport photos) are stored in the `static/uploads/` directory on the local filesystem. Please ensure that this directory has appropriate file permissions and that your web server handles static file serving securely in a production environment.
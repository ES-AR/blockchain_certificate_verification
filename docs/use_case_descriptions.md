# Use Case Descriptions

### 1. Upload Certificate
| Field | Description |
|---|---|
| **Actor** | Admin |
| **Description** | Allows an Admin to upload a new student certificate and passport photo. The system will securely hash the files and metadata, generate a blockchain block, and store the certificate details in the database. |
| **Preconditions** | The Admin must be logged into the system and must provide all required fields (Student Name, Reg Number, Department, Faculty, Program, Level, Grad Year) along with a valid certificate file (PDF, JPG, PNG) and a valid passport photo (JPG, PNG). |
| **Post-conditions** | A new certificate record is stored in the database. The physical files are saved securely on the server (`static/uploads/`). A new block is added to the blockchain structure to ensure immutability. The Admin is redirected to a success page displaying the certificate details. |

### 2. Verify Certificate
| Field | Description |
|---|---|
| **Actor** | Guest / Verifier / Student |
| **Description** | Allows anyone to verify the authenticity of a certificate by providing a unique certificate hash or a student registration number. |
| **Preconditions** | The user must enter a valid text string in the search bar. |
| **Post-conditions** | If the certificate is found, the system displays the complete details of the student along with the certificate and passport photo. If the certificate is not found, the system displays a clear error message. |

### 3. Manage Admins
| Field | Description |
|---|---|
| **Actor** | Super Admin |
| **Description** | Allows the Super Admin to add, view, edit, or delete the accounts of regular Admins who are associated with different schools/institutions. |
| **Preconditions** | The Super Admin must be securely logged into the dashboard. |
| **Post-conditions** | The list of regular Admins is updated. In the case of adding an Admin, a new Admin user is created and granted login privileges for their respective institution. In the case of deletion, the Admin user is immediately revoked access. |

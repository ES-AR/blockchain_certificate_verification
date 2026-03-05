```mermaid
flowchart LR
    %% Actors
    SuperAdmin(["Super Admin"])
    Admin(["Admin"])

    %% System Boundary
    subgraph System ["Certificate Verification System"]
        direction TB
        %% Super Admin Use Cases
        LoginSA("Login Super Admin")
        ManageAdmins("Manage Admins Add View Edit Delete")
        ViewSADashboard("View Super Admin Dashboard")

        %% Admin Use Cases
        LoginAdmin("Login Admin")
        RegisterAdmin("Register Admin")
        ManageCertificates("Manage Certificates Upload Edit Delete")
        ViewAdminDashboard("View Admin Dashboard")

        %% Guest Use Cases
        SearchCert("Search Certificate")
        VerifyCert("Verify Certificate")
        ViewPublicPages("View Public Pages About Contact")
    end

    Guest(["Guest Verifier"])

    %% Super Admin Relationships
    SuperAdmin --> LoginSA
    SuperAdmin --> ManageAdmins
    SuperAdmin --> ViewSADashboard

    %% Admin Relationships
    Admin --> LoginAdmin
    Admin --> RegisterAdmin
    Admin --> ManageCertificates
    Admin --> ViewAdminDashboard

    %% Guest Relationships
    Guest --> SearchCert
    Guest --> VerifyCert
    Guest --> ViewPublicPages
```
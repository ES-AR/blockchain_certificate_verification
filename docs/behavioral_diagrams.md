# Behavioral Diagrams

```mermaid
sequenceDiagram
    autonumber
    actor Guest as Guest / Verifier
    participant UI as Web Interface (Frontend)
    participant UserBP as User Routes (Backend)
    participant DB as SQLite Database

    Guest->>UI: Visit /verify page
    UI-->>Guest: Show verification form
    Guest->>UI: Enter Certificate Hash or Registration Number
    UI->>UserBP: POST /verify (query)
    UserBP->>UserBP: Validate input (check if empty)

    alt If input is empty
        UserBP-->>UI: Return flash message (Warning)
        UI-->>Guest: Display Warning "Please enter query"
    else If input is provided
        UserBP->>DB: Query Certificate (Reg Number OR Hash)
        DB-->>UserBP: Return Certificate Details (or None)

        alt Certificate Found
            UserBP-->>UI: Render result.html with certificate details
            UI-->>Guest: Display Verified Certificate & Student Info
        else Certificate Not Found
            UserBP-->>UI: Render verify.html with flash message (Danger)
            UI-->>Guest: Display Error "No matching certificate found"
        end
    end
```
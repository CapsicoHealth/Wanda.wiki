Wanda implements a rich login work flow, including support for password management, EULAs and Payment requirements. The flow is as follows:<BR>

```mermaid
sequenceDiagram
    participant Browser
    participant WandaLogin
    Browser->>Browser: User clicks the login button
    Browser->>WandaLogin: svc/Login?email&pswd
    
    create participant Password
    WandaLogin->>Password: Validate Password
    alt Invalid ID or password
        Password->>Browser: Invalid ID Or Password
    else Did the password expire?
        Password->>Browser: Password expired, an email was sent to reset
    else Check password rules
        Password->>Browser: Password expired, an email was sent to reset
    end
    destroy Password

    create participant EULA
    WandaLogin->>EULA: Validate Password
    alt EULA required?
        Password->>Browser: Invalid ID Or Password
    else Did the password expire?
        Password->>Browser: Password expired, an email was sent to reset
    else Check password rules
        Password->>Browser: Password expired, an email was sent to reset
    end
```
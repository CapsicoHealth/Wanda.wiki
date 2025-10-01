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
    WandaLogin->>Password: Password validation completed

    create participant EULA
    WandaLogin->>EULA: Validate EULA
    alt EULA required?
        EULA->>Browser: Accept EULA
        Browser->>WandaLogin: svc/Login?eula
    end
    destroy EULA
    WandaLogin->>EULA: EULA accepted

    create participant PAYMENT
    WandaLogin->>PAYMENT: Payment processing
    alt PAYMENT required?
        PAYMENT->>Browser: Pick a plan
        Browser->>Browser: User picks a plan
        Browser->>Browser: User reviews invoice
        Browser->>Browser: User initiates payment
        Browser->>Payment: svc/payments/create-order?paymentProvider&planCode&period&currency
        create participant PAYPAL
        PAYMENT->>PAYPAL:paypal/v2/checkout/orders
        PAYPAL->>Browser:orderId
        Browser->>WandaLogin: svc/Login?planRefnum
        destroy PAYPAL
        WandaLogin->>PAYPAL: Payment completed
    end
    destroy PAYMENT
    WandaLogin->>PAYMENT: Payment completed
```
Wanda implements a rich login work flow, including support for password management, EULAs and Payment requirements. The flow is as follows:<BR>
- Based on the `wanda.conf.json` configuration
  - password rules need to be enforced (password validity of course, but also password age, and verify password requirements in case rules changed).
  - a user may be required to accept a EULA
  - a user may be required to pick a plan and make a payment

## Wanda configuration

- Login rules determine how many times and for how long a user is allowed to attempts a login or a password reset unsuccessfully, and under what conditions an account might be locked.
     ```json
     ,"sessionConfig": {
         "loginOrResetAttempts": 3    // max number of consecutive login or password reset attempts
        ,"withinMins"          : 3    // ...Within a maximum number of minutes...
        ,"lockForMins"         : 1    // ...Causes login to be locked for some number of minutes.
        ,"failedLoginCycle"    : 2    // If the login fails after 2 such cycles...
        ,"lockForeverDays"     : 9999 // ...Lock account for number of days. 
        ,"resetCodeExpiryMins" : 60   // Reset password token expiry timeframe in minutes.
        ,"passwordExpiryDays"  : 365  // Password expiry timeframe in days.
        ,"maxPswdHistory"      : 5    // Number of passwords to keep in history to prevent reuse.
       }
     ```

- Password rules are simple regular expressions that specify password requirements. This drives server-side validation, but also client-side UX by displaying the rules met while users set their password.
     ```json
     ,"passwordRules": [
          {"rule":".{8,}"    , "description":"A minimum of 8 characters." }
         ,{"rule":".*[A-Z].*", "description":"At least one uppercase character." }
         ,{"rule":".*[a-z].*", "description":"At least one lowercase character." }
         ,{"rule":".*\\W.*"  , "description":"At least one non alpha-numeric character." }
       ]
     ```

- EULA rules specify whether or not users are required to accept a EULA (End User License Agreement). Multiple EULAs may be available based on a variety of conditions.
     ```json
      ,"eulas": [
          { "name":"Full Product EULA"                                 // Name/Label for the EULA
           ,"descr":"Full legal product-level EULA for the platform"   // Description
           ,"url":"/static/html/eula.myproduct.full.html"              // URL to static plain HTML fragment file
           ,"activations":[                                            // Activation rules, per tenant (tenantName must be unique)
               { "tenantName":""                                       // Specific tenant or site-side (empty string value)
                ,"renewalDays":"365"                                   // how often, in days, does the EULA need to be re-accepted. 0 means never.
               }
             ]
          }
         ,{ "name":"Short Mini-Product EULA"                           // name and url must be unique
           ,"descr":"Short EULA for the mini product platform"
           ,"url":"/static/html/eula.myproduct.mini.html"
           ,"activations":[
               { "tenantName":""
                ,"renewalDays":"0"
               }
             ]
          }
        ]   
     ```

- Guest registration rules:
     ```json
      ,"guestRegistration": {
          // Type of guest registration: PLAIN | PROMO | NONE ?
          "type": "PROMO" // PROMO"
         ,"defaultPromoCode":"ABC_123"    // Default PromoCode for users who self-register without a link
         ,"buttonLabel": "Register"       // The label for the "register" button. Could be "free trial" for example of a default promo
                                          // is set up with a free trial etc...
         // default apps if PLAIN guest registrations, and ignored otherwise as promo codes include apps definitions
         ,"defaultApps":[
             { "id":"App1"  , "preApproved":true  }
            ,{ "id":"App2"  , "preApproved":true  }
            ,{ "id":"App3"  , "preApproved":true  }
           ]
         ,"tenantIds":[                   // list of tenant(s) guest users get access to by default, if any
           ]
         ,"excludedDomains":[             // list of domains users cannot register from (their emails)
              "gmail.com","googlemail.com","yahoo.com","ymail.com","outlook.com","hotmail.com","live.com","msn.com","aol.com"
             ,"icloud.com","me.com","mail.com","gmx.com","gmx.net","zoho.com","proton.me","protonmail.com","tutanota.com"
             ,"fastmail.com","hushmail.com","yandex.ru","yandex.com","qq.com","163.com","126.com","yeah.net","rediffmail.com"
             ,"mailinator.com","temp-mail.org","guerrillamail.com","10minutemail.com","throwawaymail.com","getnada.com"
             ,"yopmail.com","trashmail.com","fakemail.net","sharklasers.com"
           ]
        }
     ```

- Payment can define multiple "providers"
     ```json
      ,"paymentSystems": [
          { "id":"paypal"
           ,"sandbox": {
               "clientId": "xxxxx"
              ,"secret": "xxxxx"
             }
           ,"prod": {
               "clientId": "xxxxx"
              ,"secret": "xxxxx"
             }
           ,"sandboxMode": true
          }
        ]
     ```
<BR>
<BR>
<BR>

## Technical Login workflow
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

    alt PAYMENT required?
        create participant PAYMENT
        WandaLogin->>PAYMENT: Payment processing
        PAYMENT->>Browser: Pick a plan
        Browser->>Browser: User picks a plan
        Browser->>Browser: User reviews invoice
        Browser->>Browser: User initiates payment
        Browser->>PAYMENT: svc/payments/create-order?paymentProvider&planCode&period&currency
        create participant PAYPAL
        PAYMENT->>PAYPAL: paypal/v2/checkout/orders
        PAYPAL->>Browser: orderId
        Browser->>Browser: User submits order
        Browser->>PAYMENT: svc/payments/capture-order?orderId
        PAYMENT->>PAYPAL: paypal/v2/checkout/orders/${orderId}/capture
        destroy PAYPAL
        PAYPAL->>PAYMENT: status,transactionId
        destroy PAYMENT
        PAYMENT->>Browser: status,transactionId,orderId,planRefnum...
    end
    Browser->>WandaLogin: svc/Login?planRefnum&orderId&transactionId
    WandaLogin->>WandaLogin: authenticated session
    WandaLogin->>Browser: redirect to home page
```
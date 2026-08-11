# System Flows: Sign-Up & Money Sending

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant F as Frontend App
    participant S as Backend Service
    participant N as Notification Service (OTP)
    participant D as Didit (KYC Service)

    %% --- SIGN UP FLOW ---
    Note over U, N: 1. SIGN UP FLOW

    U->>F: Enter Email / Phone Number
    F->>S: Request OTP (1st Contact Method)
    S->>N: Trigger OTP delivery
    N-->>U: Deliver OTP (SMS/Email)
    
    U->>F: Submit OTP
    F->>S: Verify OTP
    S-->>F: OTP Verified

    U->>F: Enter Personal Details (First, Middle, Last Name)
    
    alt Signed up via Email
        U->>F: Provide Phone Number
        F->>S: Request OTP for Phone Number
        S->>N: Trigger SMS OTP
        N-->>U: Deliver SMS OTP
        U->>F: Submit Phone OTP
        F->>S: Verify Phone OTP
    else Signed up via Phone
        U->>F: Provide Email Address
        F->>S: Request OTP for Email Address
        S->>N: Trigger Email OTP
        N-->>U: Deliver Email OTP
        U->>F: Submit Email OTP
        F->>S: Verify Email OTP
    end

    S-->>F: Profile & Contacts Verified
    F-->>U: Redirect to Dashboard

    %% --- MONEY SENDING FLOW ---
    Note over U, D: 2. MONEY SENDING FLOW

    U->>F: Open Transfer Calculator
    U->>F: Set Amount & Delivery Method
    F->>S: Fetch Exchange Rate & Calculate Total
    S-->>F: Return Exchange Rate & Fee Breakdown

    Note over U, D: Sender KYC: Manual Address + Didit ID Verification
    U->>F: Manually Enter Sender Address
    U->>F: Initiate KYC / ID Verification
    F->>D: Request Identity Verification via Didit
    D-->>U: Prompt ID / Document Verification
    U->>D: Complete Verification on Didit
    D-->>S: Return Verification Status (Approved)
    S-->>F: KYC Approved

    Note over U, F: Recipient Order: Payout -> Personal -> Address
    U->>F: 1. Enter Payout Details
    U->>F: 2. Enter Personal Details
    U->>F: 3. Enter Address
    F->>S: Save Recipient

    U->>F: Navigate to Review Page & Choose Transfer Purpose
    F-->>U: Display Payment Screen

    alt Payment Method: Bank Transfer
        F-->>U: Display Bank Details
    else Payment Method: PayID
        F-->>U: Display PayID Details
    else Payment Method: Wallet
        F-->>U: Display Wallet Info
    end

    alt User pays immediately
        U->>F: Select "I have paid"
        F->>S: Confirm Immediate Payment
    else User pays later
        U->>F: Select "I will pay later"
        F->>S: Save as Pending Payment
    end

    S-->>F: Return Transaction Status
    F-->>U: Display Transaction Summary & Receipt (Print/Download)
```

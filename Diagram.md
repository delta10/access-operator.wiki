Here's a mermaid diagram of the current working of the reconcile loop, some error handling has been left off to make it more legible

```mermaid
graph TD
    A[Start Reconcile] --> B
    
    %% Is being deleted?
    B{Is Being Deleted?}
    B --> | No | I
    B --> | Yes | AF
    
    I{CreateOrUpdate Secret}
    I -->|Exists| J[Use Existing Password]
    I -->|New| K[Generate New Password]
    J --> L[Update Secret Data]
    K --> L
    L --> M[Set Controller Reference]
        
    M --> P[Get Current Grants & Users]
    
    P --> Q[Get All PostgresAccess CRs] --> R
    
    R{For Each Config}
    
    R --> S[Get User Password]
    S -->|Success| U

    U{User Exists?}
    U -->|No| V[Create User] --> X
    U -->|Yes| W[Update User Password] --> X
    
    X[Calculate Grant Diff]
    
    X --> Y[Grant Privileges]
    Y -->|Success| Z[Revoke Privileges]
    Z -->|Success| AA[Mark User as Handled]
    
    AA --> R
    R -->|Done| AB{Unhandled Users?}
    
    AB --> AC[Drop Unhandled Users]
    
    AC --> AE[Return - Requeue After 30s]
    
    AF{Has Finalizer?}
    AF -->|No| G
    AF -->|Yes| AG[Get Connection String]
    
    AG -->|Secret Not Found| AH[Remove Finalizer & Return]
    AG -->|Success| AJ[Get Users] -->AK
    
    AK{For Each User}
    AK -->AM[Drop User] -->AK
    
    AK --> |Done| AN[Remove Finalizer]
    AN --> G

    G[Return, do not Requeue]
```
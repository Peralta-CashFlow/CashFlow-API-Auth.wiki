```mermaid
erDiagram
    direction LR
    
    User ||--o{ Profile : contains
    Profile ||--|| Role : contains
    User o{--o{ FinancialProfile : contains
    
    User {
        long id
        string firstName
        string lastName
        string email
        string password
        byte avatar
        string gender
        date birthDay
        string taxNumber
    }
    Profile {
        long id
        string name
    }
    Role {
        long id
        string roleEnum
    }
    FinancialProfile {
        long id
        string occupation
        bigDecimal monthlyIncome
        bigDecimal monthlyExpensesLimit
        string goals
    }
```

# Services
```mermaid
erDiagram
    direction LR

    FinancialProfile o{--o{ User : contained
    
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
    FinancialProfile {
        long id
        string occupation
        bigDecimal monthlyIncome
        bigDecimal monthlyExpensesLimit
        string goals
    }
```

# Services
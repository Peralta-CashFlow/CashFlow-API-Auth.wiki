```mermaid
erDiagram
    direction LR
    
    User ||--|| Profile : contains
    Profile ||--|{ Role : contains
    User ||--o| FinancialProfile : contains
    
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

User domain is the core of the authentication system, it represents the users of the system and contains all the 
necessary information to identify and authenticate them.

Each user has a [profile](https://github.com/Peralta-CashFlow/CashFlow-API-Auth/wiki/Profile) that contains a list of 
[roles](https://github.com/Peralta-CashFlow/CashFlow-API-Auth/wiki/Role) that define the permissions and access levels 
of the user within the system. 
Also, user has a [financial profile](https://github.com/Peralta-CashFlow/CashFlow-API-Auth/wiki/Financial-Profile).

# Services

Here we have detailed information about the services related to `API-Auth` **User** domain such as
request parameters needed, endpoint and flowchart.
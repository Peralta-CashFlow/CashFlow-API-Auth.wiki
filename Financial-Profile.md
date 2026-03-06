```mermaid
erDiagram
    direction LR

    FinancialProfile ||--|| User : contained
    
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

Financial Profile domain is used to represent the financial information of a [user](https://github.com/Peralta-CashFlow/CashFlow-API-Auth/wiki/User), 
it contains details about the user's occupation, monthly income, monthly expenses limit and financial goals.

Financial profile is directly associated with one user, and it is designed to provide a comprehensive overview of the 
user's financial situation, allowing the system to offer personalized insights, recommendations, and financial planning 
tools based on the user's specific circumstances and goals.

# Services

Here we have detailed information about the services related to `API-Auth` **Financial Profile** domain such as 
request parameters needed, endpoint and flowchart.
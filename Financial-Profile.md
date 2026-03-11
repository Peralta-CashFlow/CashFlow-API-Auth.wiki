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

## Edit Financial Profile

To edit the financial profile of a user, you need to provide the following object in the body of the request:

```json
{
  "userId": 1,
  "occupation": "Software Engineer",
  "income": 5000.00,
  "expense": 2000.00,
  "goals": "Save for a house down payment"
}
```

**Rules**:

- **userId**: Required, must be the same as the user ID in the JWT token;
- **occupation**: Optional, if provided, must have at most 50 characters;
- **income**: Optional, if provided, must be a positive number;
- **expense**: Optional, if provided, must be a positive number;
- **goals**: Optional, if provided, must have at most 100 characters.
  
- The system will validate the information received to check if all data is valid and if the user exists.

### Endpoint

`[PATCH] /api/auth/financial-profile`

### Flowchart

```mermaid
flowchart
    A((START)) --> B
    B{Request is valid?} -- Yes --> C
    B -- No --> D[Return 400 Bad Request]
    C{User requesting update is the same as user in JWT token?} -- Yes --> E
    C -- No --> F[Return 403 Forbidden]
    E{User exists?} -- Yes --> G
    E -- No --> H[Return 404 Not Found]
    G[Create / update financial profile] --> I
    I[Return 200 OK]

    style A stroke:#FF6D00
    style D stroke:#D50000
    style F stroke:#D50000
    style H stroke:#D50000
    style I stroke:#00C853
```

## Get Financial Profile

To get a user financial profile you need to provide the userId as a path variable.

Te system will validate if the userId is equal to the one on JWT token.

### Endpoint

`[GET] /api/auth/{userId}`

### Flowchart

```mermaid
flowchart
    A((START)) --> B
    B{User requested is the same as user in JWT token?} -- Yes --> C
    B -- No --> D[Return 403 Forbidden]
    C{User exists?} -- Yes --> E
    C -- No --> F[Return 404 Not Found]
    E[Get user information] --> G
    G[Return 200 OK]

    style A stroke:#FF6D00
    style D stroke:#D50000
    style F stroke:#D50000
    style G stroke:#00C853
```
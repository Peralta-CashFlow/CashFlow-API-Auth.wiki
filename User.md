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

## Registration

To register a new user, you need to provide the following object in the body of the request:

```json
{
  "firstName": "Vinicius",
  "lastName": "Peralta",
  "email": "peralta@dev.com",
  "password": "12345678"
}
```

**Rules**:

- **firstName**: Required, should not exceed 30 characters;
- **lastName**: Required, should not exceed 30 characters;
- **email**: Required, must be a valid email format and unique in the system;
- **password**: Required, must be at least 8 characters long and contain at least one uppercase letter, one lowercase 
letter, one number, and one special character.

The system will validate the information received to check if all data is valid and if the email is not already exists.

### Endpoint

`[POST] /api/auth/user/register`

### Flowchart

```mermaid
flowchart
    A((START)) --> B
    B{Request valid?} -- Yes --> C
    B -- No --> D[Return 400 Bad Request]
    C[Check if email is already registered] --> E
    E{Email already registered?} -- No --> F
    E -- Yes --> G[Return 409 Conflict]
    F[Save new user] --> H[Return 200 Created]

    style A stroke:#FF6D00
    style D stroke:#D50000
    style G stroke:#D50000
    style H stroke:#00C853
```

## Login

To log in a user, you need to provide the following information as request parameters:

- **email**: The email address of the user.
- **password**: The password for the user account.

After this the system will check if the email and password are correct and return user information response which contains
a JWT token if they are. The token will be used to authenticate the user in all future requests.

### Endpoint

`[GET] /api/auth/user/login`

### Flowchart

```mermaid
flowchart
    A((START)) --> B
    B[Query user by email] --> C
    C{User found?} -- Yes --> D
    C -- No --> E[Return 404 Not Found]
    D[Check password] --> F
    F{Password correct?} -- Yes --> G
    F -- No --> H[Return 401 Unauthorized]
    G[Generate JWT token] --> J[Return 200 OK - With UserResponse]

    style A stroke:#FF6D00
    style E stroke:#D50000
    style H stroke:#D50000
    style J stroke:#00C853
```

## Edit Personal Information

To update personal information of a user, you need to provide the following object in the body of the request:

```json
{
  "userId": 404,
  "firstName": "Vinicius",
  "lastName": "Peralta",
  "gender": "M",
  "birthDay": "1999-23-02",
  "taxNumber": "12345678900",
  "avatar": "base64EncodedImageString"
}
```

**Rules**:

- **userId**: Required, must be the same as the user ID in the JWT token;
- **firstName**: Required, should not exceed 30 characters;
- **lastName**: Required, should not exceed 30 characters;
- **gender**: Optional, if provided must be either ("M", "F");
- **birthDay**: Optional, if provided must be a valid date in the format "yyyy-MM-dd";
- **taxNumber**: Optional, if provided must be a valid tax number format (11 digits for CPF in Brazil / 14 digits for CNPJ in Brazil);
- **avatar**: Optional, if provided must be a valid base64 encoded image string.

The system will validate the information received to check if all data is valid and if the user exists.

### Endpoint

`[PATCH] /api/auth/user/personal-information`

### Flowchart

```mermaid
flowchart
    A((START)) --> B
    B{Request valid?} -- Yes --> C
    B -- No --> D[Return 400 Bad Request]
    C{User id from request = JWT id?} -- Yes --> F
    C -- No --> E[Return 403 Forbidden]
    F[Query user by userId] --> G
    G{User found?} -- Yes --> H
    G -- No --> I[Return 404 Not Found]
    H[Update user personal information] --> J
    J[Return 200 OK - With UserResponse]

    style A stroke:#FF6D00
    style D stroke:#D50000
    style E stroke:#D50000
    style I stroke:#D50000
    style J stroke:#00C853
```

## Get Personal Information

You can retrieve your personal information by providing your user ID as the request path.

### Endpoint

`[GET] /api/auth/user/personal-information/{userId}`

### Flowchart

```mermaid
flowchart
    A((START)) --> B
    B{User id from request = JWT id?} -- Yes --> C
    B -- No --> D[Return 403 Forbidden]
    C[Query user by userId] --> E
    E{User found?} -- Yes --> F
    E -- No --> G[Return 404 Not Found]
    F[Map user personal information] --> J
    J[Return 200 OK - With UserResponse]
    
    style A stroke:#FF6D00
    style D stroke:#D50000
    style G stroke:#D50000
    style J stroke:#00C853
```

## Change Password

To change the password of a user, you need to provide the following object in the body of the request:

```json
{
  "userId": 404,
  "oldPassword": "12345678",
  "newPassword": "NewP@ssw0rd"
}
```

**Rules**:

- **userId**: Required, must be the same as the user ID in the JWT token;
- **oldPassword**: Required, must be the current password of the user;
- **newPassword**: Required, must be at least 8 characters long and contain at least one uppercase letter, one lowercase, 
one number, and one special character.

The system will validate the information received to check if all data is valid, if the user exists and if the old password is correct.

### Endpoint

`[PATCH] /api/auth/user/change-password`

### Flowchart

```mermaid
flowchart
    A((START)) --> B
    B{Request valid?} -- Yes --> C
    B -- No --> D[Return 400 Bad Request]
    C{User id from request = JWT id?} -- Yes --> F
    C -- No --> E[Return 403 Forbidden]
    F[Query user by userId] --> G
    G{User found?} -- Yes --> H
    G -- No --> I[Return 404 Not Found]
    H{Current password correct?} -- Yes --> K
    H -- No --> J[Return 401 Unauthorized]
    K[Update user password] --> L[Return 200 OK]

    style A stroke:#FF6D00
    style D stroke:#D50000
    style E stroke:#D50000
    style I stroke:#D50000
    style J stroke:#D50000
    style L stroke:#00C853
```

## Delete Account

To delete a user account, you need to provide the following object in the body of the request:

```json
{
  "userId": 404,
  "password": "12345678"
}
```

**Rules**:

- **userId**: Required, must be the same as the user ID in the JWT token;
- **password**: Required, must be the current password of the user.

The system will validate the information received to check if all data is valid, if the user exists and if the password is correct.

### Endpoint

`[DELETE] /api/auth/user/delete-account`

### Flowchart

```mermaid
flowchart
    A((START)) --> B
    B{Request valid?} -- Yes --> C
    B -- No --> D[Return 400 Bad Request]
    C{User id from request = JWT id?} -- Yes --> E
    C -- No --> F[Return 403 Forbidden]
    E[Query user by userId] --> G
    G{User found?} -- Yes --> H
    G -- No --> I[Return 404 Not Found]
    H{Password correct?} -- Yes --> J
    H -- No --> K[Return 401 Unauthorized]
    J[Delete user account] --> L[Return 200 OK]
    
    style A stroke:#FF6D00
    style D stroke:#D50000
    style F stroke:#D50000
    style I stroke:#D50000
    style K stroke:#D50000
    style L stroke:#00C853
```
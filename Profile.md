```mermaid
erDiagram
    direction LR
    
    Profile ||--o{ User : contained
    Profile ||--|{ Role : contains
    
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
```

Profile domain represents the profiles that can be associated with [users](https://github.com/Peralta-CashFlow/CashFlow-API-Auth/wiki/User), 
each user can have one profile and each profile can be associated with one or more [roles](https://github.com/Peralta-CashFlow/CashFlow-API-Auth/wiki/Role).

Each profile has a name that represents the permissions and access level of the user, it is used to control access to 
certain features and functionalities of the system, allowing for a more secure and organized way to manage user permissions.

For now the Profile domain does not have any services, but it is designed to be flexible and extensible, 
allowing for the addition of new profiles as needed in the future.
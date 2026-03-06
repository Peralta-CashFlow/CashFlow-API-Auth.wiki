```mermaid
erDiagram
    direction LR
    
    Role ||--o{ Profile : contained
    
    Profile {
        long id
        string name
    }
    Role {
        long id
        string roleEnum
    }
```

Role domain is used to represent the roles that can be associated with [profiles](https://github.com/Peralta-CashFlow/CashFlow-API-Auth/wiki/Profile), 
each profile can have one role and each role can be associated with one or more profiles.

Each role has a name that represents the permissions and access level of the profile, it is used to control access to 
certain features and functionalities of the system, allowing for a more secure and organized way to manage user permissions.

For example, an "Admin" role may have access to all features and functionalities of the system, 
while a "User" role may have limited access to certain features.

For now the Role domain does not have any services, but it is designed to be flexible and extensible, allowing for the 
addition of new roles and permissions as needed in the future.
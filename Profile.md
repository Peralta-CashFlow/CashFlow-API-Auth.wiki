```mermaid
erDiagram
    direction LR
    
    Profile o{--|| User : contained
    Profile ||--|| Role : contains
    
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

# Services
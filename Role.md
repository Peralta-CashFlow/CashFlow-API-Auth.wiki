```mermaid
erDiagram
    direction LR
    
    Role ||--|| Profile : contained
    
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
```mermaid
sequenceDiagram
    Admin UI->>Jans Auth Server: /token (via. Admin UI Backend)
    Jans Auth Server->>Admin UI: Access_Token with scopes and user-INUM
    Admin UI->>Config API: Access_Token
    Config API->>Jans Auth Server: /introspection
    Jans Auth Server->>Config API: scopes & user-INUM
    Config API->>Jans Auth Server: get user's role (details) by INUM in Custom scriptand <br> verify the scopes allowed to <br>user by referring rol-to-permission  mapping in Admin UI configuration 
    Jans Auth Server->>ConfigAPI: verdict: access allowed or not
```
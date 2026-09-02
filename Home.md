```mermaid
sequenceDiagram
    Admin UI/ TUI->>Jans Auth Server: /token (via. Admin UI Backend)
    Jans Auth Server->>Admin UI/ TUI: Access_Token with scopes and user-INUM
    Admin UI/ TUI->>Config API: Access_Token
    Config API->>Jans Auth Server: /introspection
    Jans Auth Server->>Config API: scopes & user-INUM
    Config API->>Jans Auth Server: get user's role (details) by INUM in Custom script and <br> verify the scopes allowed to <br>user by referring role-to-permission  mapping in <br> Admin UI configuration 
    Jans Auth Server->>ConfigAPI: verdict: access to Config API endpoint allowed or not
```
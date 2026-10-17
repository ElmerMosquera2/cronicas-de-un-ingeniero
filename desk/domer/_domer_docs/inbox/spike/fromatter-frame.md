---
tipo: fragmento
id: framer-0
descripcion: Desde la ejecución del programa hasta presentar la interfaz de inicio de sesión.
---
```mermaid

flowchart TD
    A["Solicitud de acceso"]
    B{"¿Tiene identidad válida?"}
    C["Login / Registro"]
    D{"¿Tiene rol autorizado?"}
    E["Presentar tablero del rol"]
    F["Denegar acceso"]

    A --> B
    B -->|No| C
    C --> B
    B -->|Sí| D
    D -->|Sí| E
    D -->|No| F

```



---
tipo: dominio
id: dominio-1
version: 1
descripcion: Determinar el formato de los meta datos para notas.
estado: delimitacion
---

### Visión Activa


```yaml
---
tipo: "vision"
id: "VA-1"                 # Si cambia el proposito, aumenta el numero
version: 0.1
descripcion: "fase corta del producto visuionado"
naturaleza: "estudiantil"  # libre, opcional
estado: "borrador"         # activa
---
```

### Dominios

```yaml
---
tipo: "dominio"
id: "dominio-1"            # Si cambia el proposito, aumenta el numero
version: 0.1
descripcion: "Frase corta del area que delimita"
estado: "delimitacion"     # activo
---
```

### Fragmentos

```yaml
---
tipo: "fragmes"
id: "framer-0"                             # 1 en adente son micro del 0
version: 0.1
descripcion: "Framer global del sistema."  # Descripcion corta, y sufiente
estado: "exploracion"                      # definido
---
```

### Decisiones

```yaml
---
tipo: "adr"
id: "adr-1"
version: 0.1
dominio: "mismo campo del <dominio> que delimita el area de descion"
descripcion: "Frase corta de sobre que decide | Decicion que toma (sin explicacion)"
fecha: "2026-10-19"
estado: "evaluacion"   # cerrada
---
```


### Tareas o requisitos

```yaml
---
tipo: "trabajo"
id: "req-1"
version: 0,1
origen: "<id-adr>" # opcional (si deriva)
descripcion: "Frase corta de el resultado esperado"
dominio: "descripcion corta del area que desarrolla" # <id-dominio>
tareas_derivadas: # opcional si requiere desglose
	- "<id-test>" # objetivos especificos cuantificables
	- "<id-test>" # objetivos especificos cuantificables
---
```

### Test

```yaml
---
tipo: "test-case"
id: "tc-x"
estado: "Diseñado" # | automatizado | ejecutado | fallido
responsable: "id-usuario-validador"
req: "<id-req>"
modulo: "Core"
---
```

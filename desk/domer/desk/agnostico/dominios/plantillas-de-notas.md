---
tipo: dominio
id: dominio-2
version: 0.1
descripcion: Determinar la valides de un archivo para clasificar como entidad `domer`.
estado: delimitacion
---

> [!WARNING]
> Estándar de Metadatos Propiedades Frontmatter OBLIGATORIO. 

### 1 Visión Activa (`01_producto/Vision/va-x.md`)

```md

## Que es

## Que no es

## Como funciona

## Reglas generales

```


> [!TIP]
> **Cuerpo mínimo para `estado: Activa`:** qué es y cómo funciona, qué no es, y opcionalmente alternativas cercanas.

### 2 Dominios (`01_producto/dominios/<dominio>.md`)

```md

Reglas y restricciones
— lista.

## Qué es
desarrollo del pilar.

## Qué no cubre "libertades"
— lista.

```

### 3 Fragmes (`03_fragmes/framer-x.md`)

```md

### Hito funcional

![Diagrama del hito|700](../../assets/system-diagram.svg)

### Árbol de decisiones y unidades de trabajo asociadas

- [<id-adr>](path.md): descripcion corta.
	- Decidir el formato de los archivos.
	- Decidir la cantidad de archivos.
	- Definir cómo se relacionarán los datos almacenados.
	REQ-1: descripcion tarea.
- [<id-adr>](path.md): descripcion corta.
	- Definir las clases principales y complementarias.
	- Establecer sus atributos, métodos y relaciones.
	- Seleccionar las estructuras de datos dinámicas.
	- Definir las responsabilidades y operaciones de las clases.
	REQ-2: Crear las definiciones de clases según el UML.
### REQ independientes

- REQ-3: descripcion tarea.

```

> [!WARNING]
> Los fragmentos estan en beta, por lo tanto, aun se carece de la terminologia adecuada para expresarse sin usar un ejemplo. 
### 4 Decisiones (`04_deciciones/adr-x.md`)

````md

# ADR-1: Formato y organización del almacenamiento permanente

## Contexto

¿Cuál es el formato de entrada y salida de los datos?
¿Por qué utilizar este formato y no otro?
¿Cuántos archivos se utilizarán y cómo se distribuirá la información?

## Decisión

1. **Formato:** TOML simplificado.
2. **Cantidad de archivos:** 5.
    - `usuarios.toml`
    - `albumes.toml`
    - `fotos.toml`
    - `relaciones.toml`
    - `mensajes.toml`

CONTENIDO EXPLICITO SI LA DECICION PUEDE CONTENER DOCUMENTACION

## Implicaciones ("buenas" y "malas")

- Archivos legibles, editables y documentables mediante comentarios.
- Separación de la información por entidades.
- Relaciones almacenadas de forma compacta y dispersa, sin duplicar amistades.
- Referencias mediante índices que evitan repetir información.
- Posibilidad de utilizar herramientas externas para validar el formato TOML.
- Carga de usuarios previa a la reconstrucción de sus relaciones.
- Actualizaciones distribuidas entre varios archivos.

## Alternativas consideradas

- **ITEM 1:** DETALLES CONSISOS DE NO ADOPCION
- **ITEM 2:** DETALLES CONSISOS DE NO ADOPCION 
- **ITEM 3:** DETALLES CONSISOS DE NO ADOPCION
  


````

> [!WARNING]
> Los adr estan en beta, por lo tanto, aun se carece de la terminologia adecuada para expresarse sin usar un ejemplo.  [vease un ejemplo aplicado](path)

Cada ADR resuelve **paradigma y tecnología en el mismo documento**: su cuerpo abre con una sección de **Contexto** que plantea de forma simple las preguntas que responde el adr. Cuando el principio de suficiencia requiera detalles de personalización tiene "contenido explicito".


----

[ToDo] Definir las plantillas faltantees

### 5 Requisito (`02_tareas/req-x.md`)

```req
```

**Estados:**

- **Pendiente:** refinado, listo para desarrollarse.
- **En Progreso:** hay un Issue/PR activo; pueden existir andamios de apoyo en el sprint.
- **Aprobado:** el PR fue fusionado en `main`, los criterios están verificados.
- **Deprecado:** cancelado o reemplazado; se mueve a `_Archive/` según la política de conservación.

### 6 Andamio (`05_ciclos/ciclo-x/and-x.md`)

```md

```

Un andamio es el lienzo donde se deja escrita la deducción concreta que precede a construir una pieza de un REQ: _dado que existe este requisito, con estas decisiones relacionadas, se emplea tal enfoque_. No tiene ciclo de estados ni rama propia — vive y muere dentro del ciclo que lo motivó. Una vez construido lo que guiaba, se elimina del vault (queda en el historial de Git, nunca se archiva).

### 7 Caso de Prueba (`05_testing/tc-x.md`)

```yaml
---
tipo: test-case
id: TC-XXX
status: Diseñado           # Diseñado | Automatizado | Ejecutado | Fallido
requisito: REQ-XXX
modulo: Core
---
```

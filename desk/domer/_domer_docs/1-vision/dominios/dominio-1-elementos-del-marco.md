---
tipo: dominio
id: dominio-1
version: 0.1
descripcion: "Delimita los artefactos que componen DOMER, sus responsabilidades y su estructura documental."
estado: delimitacion
---
## Partes que componen el marco

DOMER se compone de siete artefactos y un principio transversal. Cada uno responde una pregunta del gobierno del producto.

### 1. Visión Activa (VA)

- **Qué es:** documento que articula el propósito central del producto y sus límites de evolución.
- **Pregunta:** ¿qué es el producto, qué no es y hasta dónde puede cambiar?
- **Dónde vive:** `1-vision/va.md`

#### frontmatter

```yaml
---
tipo: "vision"
id: "VA-1"
version: 0.1
descripcion: "fase corta del producto visuionado"
naturaleza: "estudiantil"
estado: "borrador"
---
```

#### Cuerpo

```md

## Que es

## Que no es

## Reglas generales (Principios rectores)

```

### 2. Dominios

- **Qué es:** delimitadores de identidad que restringen las decisiones admisibles.
- **Pregunta:** ¿dentro de qué límites puede evolucionar el producto?
- **Dónde vive:** `1-vision/dominios/`

#### frontmatter

```yaml
---
tipo: "dominio"
id: "dominio-1"
version: 0.1
descripcion: "Frase corta del area que delimita"
estado: "delimitacion"
---
```

#### Cuerpo

```md

Reglas y restricciones
— lista.

## Qué es
desarrollo del pilar.

## Qué no cubre "libertades"
— lista.

```

### 3. Framers

- **Qué es:** artefactos de exploración del flujo funcional. Se identifican, no se crean. Son jerárquicos: `framer-0` es el panorama general; los derivados exploran un hito con la profundidad necesaria.
- **Pregunta:** ¿qué hitos componen el producto y qué unidades de trabajo requiere cada uno?
- **Dónde vive:** `2-framers/`

#### frontmatter

```yaml
---
tipo: "frames"
id: "framer-0"
version: 0.1
descripcion: "Framer global del sistema."
estado: "exploracion" # delimitado
---
```

#### Cuerpo

```md

### Hito funcional

Diagrama del hito (UMLs relacionados)

### Árbol de decisiones y unidades de trabajo asociadas

- ADR-n: descripcion corta.
 - REQ-n: descripcion tarea.

### REQ independientes

- REQ-n: descripcion tarea.

```

### 4. Decisiones (ADR)

- **Qué es:** registro de elecciones entre alternativas compatibles con los dominios. Incluyen criterio, paradigma o método; el uso de herramientas y el criterio de elección frente a alternativas evaluadas.
- **Pregunta:** ¿qué forma se decidió adoptar y por qué fue aceptable?
- **Dónde vive:** `4-adr/`

#### frontmatter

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

#### Cuerpo

```md

# ADR-n: descripcion corta

> (Contexto) Preguntas que responde esta decision

> (Decisión) Detalles completos de la desicion

## Implicaciones ("buenas" y "malas")

> (Prevision) Solo se listan las implicaciones previstas

## Alternativas consideradas

- **ITEM n:** DETALLES CONSISOS DE NO ADOPCION

```

### 5. Requisitos (REQ) ==BETA==

- **Qué es:** unidades de trabajo que materializan valor. Pueden depender de un ADR o ser transversales e independientes.
- **Pregunta:** ¿qué trabajo existe y qué valor entrega?
- **Dónde vive:** `3-req/`

#### frontmatter

```yaml
---
tipo: "requisito"
id: "req-1"
version: 0,1
origen: "<id-adr>"
descripcion: "Frase corta de el resultado esperado"
---
```

#### Cuerpo

### 6. Test ==BETA==

- **Qué es:** métodos de verificación de calidad del producto.
- **Pregunta:** ¿cómo se verifica que el producto cumple?
- **Dónde vive:** `5-test/`

#### frontmatter

```yaml
---
tipo: "test"
id: "tc-x"
estado: "proyectado" # | diseñado | automatizado
responsable: "id-usuario-validador"
req: "<id-req>"
modulo: "Core"
---
```

#### Cuerpo ==PENDIENTE==

### 7. Ciclos ==BETA==

#### Definicion

- **Qué es:** ejecución del trabajo en tres formas:
  - **ANDAMIOS (andamios):** archivos temporales de microdesarrollo; su existencia implica que se está trabajando en algo.
  - **PLAN:** organización de uno o varios REQ en fases mediante andamios.
  - **RESULTADO:** validación, descubrimientos, problemas e ideas imprevistas.
- **Pregunta:** ¿qué está en vuelo y qué se descubrió?
- **Dónde vive:** `6-ciclos/`

#### frontmatters ==PENDIENTE==

#### Cuerpos ==PENDIENTE==

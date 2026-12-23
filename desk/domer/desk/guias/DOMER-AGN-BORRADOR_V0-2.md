---
tipo: gobernanza
id: DOMER-AGNOSTICA
Estado: Borrador
version: 0.3
fecha: 2026-10-01
naturaleza: marco de gobernanza
---
# MARCO DE GOBERNANZA DOMER

Abordamos la concepción de un producto como la materialización de ideas, iniciativas, proyecciones, respuesta a dudas y a veces coincidencias todas estas una vez materializadas se definen más adecuadamente como decisiones que dieron vida a un producto como entidad; concepto.

## 1. Definición

DOMER es un marco de gobernanza para productos.

Su propósito es gobernar la evolución de un producto preservando el porqué su forma, mediante el principio de suficiencia.

## 2. Elementos del marco


### 1. Visión Activa (VA)

**Qué es:**
Documento que articula el propósito central del producto, su identidad y sus límites de evolución. Es el ancla de toda decisión posterior: nada que no pueda trazarse a la visión debería existir en el producto.

**Pregunta que responde:** ¿qué es el producto, qué no es, y hasta dónde puede cambiar sin dejar de ser él mismo?

**Por qué existe:** sin visión, las decisiones se toman por criterios cambiantes (urgencia, moda, costo) y el producto se ramifica en versiones conceptualmente distintas que ya no se pueden comparar. La visión es el contrato de identidad que permite saber cuándo un cambio es evolución y cuándo es otro producto.

**Qué contiene:**

- **Qué es** — identidad + propósito + objetivos, todo junto
- **Qué no es** — exclusiones explícitas.
- **Principios rectores** — filtro de admisibilidad de cada cambio.

**Frontmatter:**

```yaml
---
tipo: "vision"
id: "VA-1-nombreProyecto"
version: 0.1
descripcion: "frase corta del producto visionado"
naturaleza: "comercial"     # comercial | investigación | marco | cultural | personal | estudiantil
estado: "borrador"          # borrador | activo | obsoleto
---
```

## 2. Dominios

**Qué es:** Delimitadores de identidad que dividen el producto en pilares y restringen las decisiones admisibles dentro de cada uno. Un dominio no dice "cómo se hace": dice "qué no se puede violar aquí" y "qué pertenece aquí".

**Pregunta que responde:** ¿dentro de qué límites puede evolucionar esta área del producto, y qué decisiones quedan fuera de ella?

**Por qué existe:** la visión dice qué es el producto; los dominios dicen cómo se reparte su identidad en áreas comprensibles. Sin dominios, la visión es un bloque monolítico y las decisiones no tienen un ámbito donde evaluarse.

**Qué contiene:**
- **Reglas y restricciones** — lista de lo que el dominio impone; qué no se puede violar.
- **Qué es** — desarrollo del pilar; qué identidad delimita.
- **Qué no cubre** — libertades: lo que el dominio deja fuera, sea porque pertenece a otro dominio o porque es decisión libre.

**Frontmatter:**

```yaml
---
tipo: "dominio"
id: "dominio-1"
version: 0.1
descripcion: "frase corta del área que delimita"
estado: "delimitacion"      # delimitacion | activo | obsoleto
---
```

### 3. Framers

**Qué es:** Artefactos de exploración del flujo funcional. No describen cómo se implementa el producto: describen qué hitos lo componen y qué unidades de trabajo requiere cada uno. Se identifican, no se crean: no surgen por una ocurrencia, sino por la necesidad operativa de explorar un hito.

**Pregunta que responde:** ¿qué hitos componen el producto, cómo se relacionan, y qué unidades de trabajo requiere cada uno?

**Por qué existe:** sin framers, el trabajo se organiza por urgencia o por intuición, y se pierde de vista qué hitos componen el producto y cuáles están pendientes. El framer es la conciencia del sistema sobre su propio flujo: hace visible el trabajo antes de hacerlo, y permite reconocer cuándo hay trabajo por hacer o decisiones por tomar. También describe escenarios contemplados en la implementación, lo que facilita corregir vulnerabilidades o evitarlas.

**Cómo funciona:** los framers son jerárquicos y se identifican, no se crean:

- **Framer-0** — panorama general: hitos que componen el comportamiento del producto y relaciones entre ellos. Es el primer recorrido y el punto de entrada.
- **Framers derivados** — cada uno explora un hito con la profundidad que resulte necesaria. Se identifican a partir del panorama. Donde las unidades de trabajo se identifican de forma natural pueden hacerse en paralelo; donde requieren trabajo escalonado, se ordenan.

**Qué contiene:**

- **Hito funcional** — descripción del flujo general o del hito explorado. Incluye su diagrama (UML/PlantUML) **inline**, para que el artefacto se
  entienda sin abrir otro archivo.
- **Framers por sección** — navegación a los framers derivados (solo en  framer-0).
- **Secciones transversales** — lo que atraviesa varios hitos (solo en framer-0).
- **Árbol de decisiones y unidades de trabajo asociadas** — ADR con sus sub-decisiones y los REQ que dependen de ellos.
- **REQ independientes** — trabajo transversal que no cuelga de un ADR.

**Autocontención:** el framer delimita su contenido sin obligar a navegar a otra dirección. El diagrama va inline; los derivados profundizan, no completan.

**Frontmatter:**

```yaml
---
tipo: "framer"
id: "framer-n"
version: 0.1
descripcion: "" # Descripcion concisa del hito que describe
estado: "exploracion"       # exploracion | activo | obsoleto
---
```

### 4. Decisiones (ADR)
- **Qué es:** registro de elecciones entre alternativas compatibles con los dominios. Incluyen criterio, paradigma o método; el uso de herramientas y el criterio de elección frente a alternativas evaluadas.
- **Pregunta:** ¿qué forma se decidió adoptar y por qué fue aceptable?
- **Dónde vive:** `4-adr/`

### 5. Requisitos (REQ / ET)
- **Qué es:** unidades de trabajo que materializan valor. Pueden depender de un ADR o ser transversales e independientes.
- **Pregunta:** ¿qué trabajo existe y qué valor entrega?
- **Dónde vive:** `3-req/`

### 6. Test
- **Qué es:** métodos de verificación de calidad del producto.
- **Pregunta:** ¿cómo se verifica que el producto cumple?
- **Dónde vive:** `5-test/`

### 7. Ciclos
- **Qué es:** ejecución del trabajo en tres formas:
  - **ANDAMIOS (andamios):** archivos temporales de microdesarrollo; su existencia implica que se está trabajando en algo.
  - **PLAN:** organización de uno o varios REQ en fases mediante andamios.
  - **RESULTADO:** validación, descubrimientos, problemas e ideas imprevistas.
- **Pregunta:** ¿qué está en vuelo y qué se descubrió?
- **Dónde vive:** `6-ciclos/`


## 3. Uso del marco

```plantuml
@startuml
start
:Vision Activa;
:Dominios;
:Framers (framer-0 siendo el framer global);
repeat
  :Tomar decisiones (ADR);
  :Materializar (REQ);
  :Evaluar resultados;
  if (¿Requiere pulido de la base?) then (Sí)
    :Revisar proyección,\ndecisiones o materialización;
  endif
repeat while (¿Continuar?) is (Sí)
stop
@enduml
```


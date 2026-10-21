---
tipo: gobernanza
id: DOMER-AGNOSTICA
Estado: Borrador
version: 0.3
fecha: 2026-10-01
naturaleza: marco de gobernanza
---
# DOMER Agnóstica

## 1. Definición

DOMER es un marco de gobernanza para productos.

Su propósito es gobernar la evolución de un producto preservando el porqué su forma, mediante el principio de suficiencia.



---

## 2. Área de trabajo

El área de trabajo de DOMER se centra en la carpeta docs segun la siguiente estructura:

```

_docs_[nombre-proyecto]/
├── inbox/                # Entradas a procesamiento, pre-planning
├── vision/
│   ├── dominios/         # Dominios de la visión
│   └── va.md             # Visión Activa
├── req/                  # Elementos de trabajo
├── adr/                  # Decisiones de arquitectura
├── test/                 # Validaciones de producto
└── ciclos/               # Ciclos de planeación

desk/                     # Mesa de trabajo
build/                    # Productos formales (espacio de despliege)
cronicas/                 # Notas crudas, bitácoras y experiencias sin procesar

README.md                 # Estándar Git
CHANGELOG.md              # Estándar Git
```

> Producir consiste en transformar una intención, una necesidad o una decisión en un resultado.

> Gobernar consiste en conservar y relacionar las razones que permiten decidir cómo debe evolucionar ese resultado.

---
# [DOMER] Estructura conceptual

### 1. Visión Activa (VA)

Documento que articula el propósito central del proyecto: la pregunta de conocimiento que se persigue, el fenómeno que se quiere comprender o la solución que se desea construir. Difiere de ser un documento de valores y se enfoca en una descripción simple e intutiva, sobre lo que se desea producir.

### 2. Dominios

Expresan la identidad del sistema y establecen las restricciones que delimitan las decisiones admisibles durante su desarrollo.

### 3. Fragmentos (FRAMER)

Representan los hitos funcionales del sistema y describen su flujo natural.

Permiten identificar decisiones pendientes (`adr`) y unidades de trabajo (`req`) sin necesidad de profundizar en sus detalles.

### 4. Decisiones (ADR)

Registran elecciones entre alternativas compatibles con los dominios.

Su nivel de detalle depende de lo que sea necesario definir. Pueden adoptar convenciones existentes mediante referencias versionadas o especificar soluciones propias cuando sea necesario.

### 5. Requisitos (REQ)

Representan unidades de trabajo cuya formulación depende de la metodología de desarrollo adoptada.

Permiten identificar el trabajo necesario y evidenciar decisiones insuficientemente definidas.

### 6. Andamios

Artefactos que concentran la información necesaria para facilitar la planificación y realización del producto, integrando el contexto relevante de los demás elementos.


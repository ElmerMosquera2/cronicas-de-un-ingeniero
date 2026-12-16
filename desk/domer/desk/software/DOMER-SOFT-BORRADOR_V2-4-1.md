# DOMER software

## 1. Definición

DOMER es un marco de gobernanza para productos.

Su propósito es gobernar la evolución de un producto preservando el porqué su forma, mediante el principio de suficiencia.

---

## 2. Extrucura repositorio

El área de trabajo de DOMER se centra en la carpeta docs segun la siguiente estructura:

```

_docs_[nombre-proyecto]/
├── 0-inbox/                # Entradas a procesamiento, pre-planeacion
├── 1-producto/
│   ├── dominios/           # Dominios de la visión
│   └── va.md               # Visión Activa
|
├── 2-framer/               # fragmentos de flujo de uso
├── 3-req/                  # Elementos de trabajo
├── 4-adr/                  # Decisiones de arquitectura
├── 5-test/                 # Validaciones de producto
└── 6-ciclos/               # Ciclos de planeación

desk/                     # Mesa de trabajo
build/                    # Productos formales (espacio de despliege)
cronicas/                 # Notas crudas, bitácoras y experiencias sin procesar

README.md                 # Estándar Git
CHANGELOG.md              # Estándar Git
```

> Producir consiste en transformar una intención, una necesidad o una decisión en un resultado.

> Gobernar consiste en conservar y relacionar las razones que permiten comprender el porque.

---
# [DOMER] Estructura conceptual

### 1. Visión Activa (VA)

Documento que articula el propósito central del proyecto: la solución que se desea construir. Difiere de ser un documento de valores y se enfoca en una descripción simple e intutiva, sobre lo que se desea producir. Mediante la respuesta a los siguientes interrogantes:

1. Que "necesidad" se desea suplir.
2. Que producto
	1. ¿Que es?: El producto que se pretende desarrollar para suplir la necesidad u ocurrencia.
	2. ¿Como se funciona?: El software puede 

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


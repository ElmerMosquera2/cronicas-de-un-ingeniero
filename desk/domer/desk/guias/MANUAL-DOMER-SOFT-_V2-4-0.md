# Manual DOMER Software v2.4.0 ==preview==

## 1. Definición

DOMER es un marco de gobernanza de productos. Permite que el software evolucione sin perder las razones que determinaron su forma.

**Producir** consiste en transformar una intención en un resultado. **Gobernar** consiste en conservar y relacionar las razones que permiten comprender, evaluar y modificar ese resultado.

La **trazabilidad** conecta la visión y los dominios con las decisiones, el trabajo realizado y su verificación. La **fidelidad a la visión** orienta los cambios del producto. Cada equipo elige sus herramientas y métodos de ejecución.

El **principio de suficiencia** se aplica en todo el proyecto. Antes de registrar información, pregúntate si ayudará a comprender, mantener o modificar el producto. Conserva solo lo que cumpla ese propósito.

## 2. Flujo de creación de un proyecto

En la **adopción** preparas el entorno. En la **proyección** defines el producto, sus límites y su flujo funcional. En el **desarrollo** materializas y evalúas unidades de valor en ciclos sucesivos.

```plantuml
@startuml
start

partition "Adopción" {
  :Disponer del entorno de trabajo;
}

partition "Proyección" {
  :Redactar la Visión Activa;
  :Definir y documentar los Dominios;
  :Explorar y documentar la estructura
  funcional mediante Framers;
}

repeat

  partition "Desarrollo" {

    if (¿Se requieren decisiones?) then (Sí)
      :Tomar y documentar decisiones (ADR);
    endif

    :Definir unidades de valor (REQ);
    :Materializar el trabajo definido;
    :Evaluar los resultados obtenidos;
  }

  if (¿Se requieren ajustes?) then (Sí)
    :Revisar y ajustar los
    fundamentos afectados;
  endif

repeat while (¿Continuar el desarrollo?) is (Sí)
-> No;

stop
@enduml
```

## 3. Adopción

### 3.1. Estructura del repositorio

```text
_docs_[nombre-proyecto]/
├── 0-inbox/             # Entradas pendientes de revisión
├── 1-vision/
│   ├── va.md            # Visión Activa
│   └── dominios/        # Límites de evolución del producto
├── 2-framers/           # Exploración del flujo funcional
├── 3-req/               # Unidades de valor
├── 4-adr/               # Decisiones y sus razones
├── 5-test/              # Verificaciones del producto
└── 6-ciclos/            # Planes, andamios y resultados

desk/                    # Trabajo en curso
build/                   # Productos formales
cronicas/                # Notas y experiencias sin procesar
README.md                # Presentación del proyecto
CHANGELOG.md             # Historial de cambios
```

### 3.2. Implementación

1. Crea o abre el repositorio del proyecto y prepara las herramientas de trabajo.
2. Sustituye `[nombre-proyecto]` por el nombre del proyecto y organiza los directorios según el árbol.
3. Reúne en `0-inbox/` las entradas pendientes de análisis. Identifica la necesidad que dará origen a la Visión Activa.

## 4. Proyección

Las rutas de esta sección son relativas a `_docs_[nombre-proyecto]/`. Completa la cabecera YAML de cada plantilla y desarrolla su contenido en Markdown.

### 4.1. Visión Activa (VA)

#### Definición

La Visión Activa expresa el propósito del producto y hasta dónde puede evolucionar sin perder su identidad.

#### Implementación

1. Describe la necesidad y a quién afecta.
2. Explica qué software permitirá atenderla, cómo funcionará y qué resultado ofrecerá.
3. Delimita qué queda fuera del propósito del producto.
4. Formula los principios que orientarán su evolución.

Revisa la visión si el producto deja de cumplirla, si resulta inviable o si cambia su propósito.

#### Estructura documental

Guarda la visión en `1-vision/va.md`.

```markdown
---
tipo: vision
id: VA-1
version: 0.1
descripcion:
naturaleza:
estado: borrador
---

## Qué es

## Qué no es

## Principios rectores
```

### 4.2. Dominios

#### Definición

Un dominio delimita un aspecto de la identidad del producto. Sus restricciones permiten distinguir las decisiones admisibles de aquellas que comprometerían la visión.

#### Implementación

1. Revisa la visión e identifica qué aspectos del producto deben preservarse.
2. Agrupa las restricciones que protegen un mismo aspecto y explica qué preservan.
3. Explicita qué queda fuera del dominio y qué elecciones permanecen abiertas.
4. Comprueba que las reglas sean compatibles con la visión y con los demás dominios.

#### Estructura documental

Guarda un archivo por dominio en `1-vision/dominios/`. Asigna a cada dominio un identificador único en lugar de `dominio-n`.

```markdown
---
tipo: dominio
id: dominio-n
version: 0.1
descripcion:
estado: delimitacion
---

## Reglas y restricciones

## Qué es

## Qué no cubre
```

### 4.3. Framers

#### Definición

Los Framers describen los hitos que se identifican al recorrer el flujo de uso del software. Su estructura es jerárquica. `framer-0` presenta el panorama general y cada Framer derivado profundiza en un hito.

#### Implementación

1. Recorre el flujo desde la necesidad inicial hasta el resultado esperado. Identifica los hitos funcionales y sus relaciones.
2. Representa el recorrido completo en un diagrama de `framer-0`.
3. Para cada hito, contrasta el comportamiento esperado con los dominios. Identifica las decisiones pendientes (ADR) y agrupa bajo cada una las unidades de valor (REQ) que dependen de ella.
4. Registra por separado los REQ independientes de esas decisiones.
5. Si un hito requiere mayor detalle para comprender el flujo o identificar el trabajo, enlázalo con un Framer derivado. Diagrama su recorrido interno y repite la exploración.

Detén la exploración cuando puedas explicar el flujo y reconocer las decisiones y el trabajo pendientes. Basta con identificar cada ADR y REQ mediante su referencia y una descripción breve. Su desarrollo corresponde al ciclo de trabajo.

#### Estructura documental

Guarda los Framers en `2-framers/`. Usa `framer-0` para el panorama general y asigna un identificador único a cada derivado. Incluye el diagrama en «Hito funcional».

```markdown
---
tipo: frames
id: framer-0
version: 0.1
descripcion:
estado: exploracion
---

## Hito funcional

## Árbol de decisiones y unidades de trabajo asociadas

- ADR-n
  - REQ-n

## REQ independientes

- REQ-n
```

## 5. Desarrollo

En cada ciclo, toma y documenta las decisiones necesarias. Si las decisiones vigentes bastan, pasa directamente a definir las unidades de valor. Materializa el trabajo y evalúa los resultados.

- **Decisiones (ADR).** Registran la elección entre alternativas compatibles con los dominios y los criterios que la justifican. Pueden remitir a convenciones versionadas o especificar soluciones propias.
- **Requisitos (REQ).** Describen unidades de trabajo que entregan valor. Su formulación depende del método de desarrollo y puede revelar decisiones pendientes.
- **Andamios.** Reúnen temporalmente el contexto necesario para planificar y ejecutar el trabajo.

Si la evaluación revela que algún fundamento requiere ajustes, revisa los documentos afectados y sus relaciones. Decide entonces si corresponde iniciar otro ciclo o cerrar el desarrollo.

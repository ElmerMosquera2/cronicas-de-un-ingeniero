---
tipo: vision
id: VA-DOMER
version: 0.2
descripcion: Vision de un marco de gobernanza de productos basado en decisiones trazables y principio de suficiencia,
naturaleza: investigación
estado: exploracion
---
# DOMER

## Qué es

Es un marco de gobernanza de productos. Gobierna la evolución de un producto preservando el porqué de su forma, mediante el registro de las decisiones que la determinaron y los criterios que permiten comprenderlas o cuestionarlas con el paso del tiempo.

## Qué no es

- No es una metodología exclusiva para desarrollar software.
- No es un lenguaje de programación, un patrón arquitectónico ni una metodología de gestión de proyectos.
- No es un proceso obligatorio para ejecutar todas las actividades de un equipo.
- No documenta todo: solo persiste lo que aporta valor para comprender, mantener o modificar el producto.
- No prescribe ni favorece herramientas, métodos, mecanismos, productos o servicios.

## Propósito

Gobernar la evolución de un producto para que pueda ramificarse, escalar y actualizarse sin perder la razón por la que fue concebido, conservando la trazabilidad entre decisión, requisito, materialización y verificación.

## Objetivos específicos

- Conservar el porqué de la forma del producto, no solo su descripción.
- Delimitar hasta dónde puede evolucionar sin perder su identidad.
- Mantener trazabilidad entre visión, dominios, decisiones, trabajo y validación.
- Separar la gobernanza de la ejecución.
- Ser agnóstico al tipo de producto.

## Principios rectores

- **Suficiencia:** se persiste solo lo que aporta valor para comprender, mantener o modificar el producto; el resto se ejecuta sin persistencia permanente.
- **Trazabilidad:** cada decisión debe poder responder qué se preserva, dentro de qué límites, por qué fue aceptable, qué requisitos derivó y qué parte del producto los materializó.
- **Agnosticismo:** el marco no depende del tipo de producto ni de herramientas concretas.
- **Separación gobernanza / ejecución:** la gobernanza conserva razones; la ejecución produce resultados.
- **Fidelidad a la visión:** la visión cambia solo si el producto deja de cumplirla, si resulta inviable o si se decide un cambio de propósito.

### Principio transversal: suficiencia

- **Qué es:** criterio que decide qué se persiste y qué no.
- **Pregunta:** ¿esto aporta valor para comprender, mantener o modificar el producto?
- **Dónde vive:** en esta VA y en cada decisión de persistencia.

# Sistemas en producción — Portafolio

Sebastián Bañados · Santiago, Chile · [linkedin.com/in/sebasbanados](https://www.linkedin.com/in/sebasbanados)

Este repositorio documenta sistemas que he diseñado, construido y operado en los últimos tres años:
qué problema resuelve cada uno, cómo está armado, qué decisiones hay detrás y cómo se mantiene vivo
en producción. Los documentos están en inglés; esta página los resume en español.

**Por qué documentación y no código.** La mayor parte del código vive en repositorios privados:
trabajo para clientes, un producto comercial y un sistema que usan a diario niños y sus familias.
Lo que sí puedo compartir es lo que más pesa al decidir con quién trabajar: el razonamiento, la
arquitectura, las concesiones y la disciplina de operación. Si necesitas ver código, puedo dar
acceso de lectura a un repositorio específico o recorrerlo en vivo.

## Sistemas

| Sistema | Qué es | Qué demuestra |
|---|---|---|
| [Lumia](systems/lumia.md) | Asistente de estudio socrático, en producción | Privacidad como restricción de diseño con datos de menores; evaluaciones que frenan cada cambio |
| [Brain](systems/brain.md) | Memoria compartida para equipos y sus agentes de IA | Arquitectura multiempresa con acceso por colaborador |
| [Terce OE](systems/terce-oe.md) | Plataforma de operaciones de remuneraciones, en producción para Terce | Control de acceso impuesto por la base de datos, integración con Buk, más de 700 pruebas automáticas |
| [Maqgo](systems/maqgo.md) | Marketplace de arriendo de maquinaria pesada; aplicación heredada que audité antes de operar con dinero real | Precios y cobros calculados en el servidor, liquidación a proveedores |
| [Meeting Scribe](systems/meeting-scribe.md) | Captura de reuniones, local | Saber cuándo apagar un sistema que no justifica su costo |
| [Gobierno de consumo de modelos](systems/model-governance.md) | Inventario y criterio de uso de modelos de IA | Costo medido por flujo |

## Cómo trabajo

- **[Especificación antes del código](practices/spec-driven-development.md).** La especificación se
  escribe, se revisa y se aprueba antes de programar.
- **[Aislamiento de datos entre empresas](practices/multi-tenant-security.md).** La base de datos
  impone la separación, y una prueba que intenta romperla corre en cada cambio.
- **[Proyectos de alcance cerrado con clientes](practices/client-engagement.md).** Hitos
  demostrables, lo que pido a la contraparte y quién queda dueño del resultado.
- **[Evaluaciones](practices/evals.md)** y **[operación en producción](practices/production-runbook.md).**

## Decisiones

En [`decisions/`](decisions/) hay registros de decisiones de arquitectura: qué se decidió, por qué y
qué se sacrificó. Fueron escritos en retrospectiva a partir de bitácoras e historial de cambios, y
así está declarado en cada uno.

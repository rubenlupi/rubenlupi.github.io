---
title: "Holocracia agéntica — De la analogía al mecanismo"
description: "Si no sabemos explicar cómo un desacuerdo se convierte en un cambio organizativo seguro y medible, tenemos una analogía, no una arquitectura."
date: 2026-12-13
seriesPart:
  title: "Organizaciones agénticas evolutivas"
  slug: evolutionary-agentic-organizations
  number: 2
  total: 4
topics: ["Systems & Organizations", "Software Engineering"]
tags: ["Holacracy", "Agentic Systems", "Systems Thinking", "Conway's Law", "Mechanism Design"]
lang: es
translationOf: agentic-holacracy-from-analogy-to-mechanism
draft: false
---

En el [primer artículo](/es/posts/holocracia-agentica/) sugerí que el conflicto podía convertirse en un mecanismo de evolución organizativa. Pero la competencia por recursos todavía no es un protocolo de gobernanza. Si no sabemos explicar cómo un desacuerdo se convierte en un cambio organizativo seguro y medible, tenemos una analogía, no una arquitectura.

## El conflicto no requiere intereses enfrentados

Un sistema distribuido no necesita egos para sufrir contención. Dos agentes que usan el mismo modelo pueden encontrarse con restricciones incompatibles porque tienen distinto conocimiento local, permisos, responsabilidades y observaciones. Su desacuerdo es operativamente real si las acciones que proponen no pueden satisfacer a la vez las restricciones pertinentes.

Esto no demuestra que los agentes tengan preferencias intrínsecas ni intereses estratégicos privados. Un *prompt* de rol, por sí solo, tampoco es una buena razón para introducir varios agentes: un único orquestador con acceso a las mismas evidencias podría resolver el problema con menos coste. El caso interesante es aquel en que el conocimiento o la autoridad están realmente repartidos.

La [holocracia](https://www.holacracy.org/constitution/5-0/) ofrece un vocabulario útil: una tensión es una distancia percibida entre la realidad actual y una posible mejora. Su proceso de gobernanza distingue propuestas, aclaraciones, reacciones, objeciones e integración. Yo tomaría prestada esa estructura, sin reproducir en software cada reunión humana.

## Una tensión paso a paso: el pipeline de CI

Consideremos una organización de ingeniería de software con los roles de Desarrollo, QA y Seguridad. Desarrollo observa que las pruebas de regresión completas retrasan los cambios ordinarios. QA observa que algunas modificaciones aparentemente locales han provocado fallos entre componentes. Seguridad es responsable de las comprobaciones obligatorias. Ninguno necesita ser egoísta para que sus restricciones choquen.

El siguiente ejemplo es ilustrativo, no un resultado observado en producción.

| Etapa | Actor | Resultado |
|---|---|---|
| Detectar | Desarrollo | Tensión con trazas de CI y la distribución de los tiempos en cola |
| Proponer | Desarrollo | Pruebas selectivas para cambios elegibles de bajo riesgo |
| Objetar | QA | Evidencia de que el mapa de dependencias está incompleto |
| Objetar | Seguridad | Las comprobaciones obligatorias no pueden saltarse |
| Integrar | Proceso de gobernanza | Excluir dependencias desconocidas y rutas protegidas; mantener las comprobaciones obligatorias |
| Autorizar | Servicio de políticas | Experimento firmado y limitado en el tiempo, dentro de la autoridad existente |
| Evaluar | Evaluador independiente | Resultados de la reproducción emparejada, coste e incertidumbre |
| Adoptar o revertir | Servicio de políticas / responsable humano | Decisión versionada y registro de reversión |

La distinción importante es que las objeciones no son votos. Una objeción debe identificar una restricción aplicable, un contraejemplo o un riesgo comprobable. Las objeciones sin fundamento pueden provocar aun así una investigación acotada, pero no pueden bloquear el trabajo indefinidamente. Una violación de una política obligatoria nunca se negocia.

## El protocolo

Una tensión es un evento, no una invitación a empezar una conversación ilimitada. Lleva un identificador, el rol, el estado observado, el estado esperado, referencias a evidencias, los dominios afectados y la urgencia. Una propuesta añade un diff de la política, alternativas, el beneficio esperado, riesgos, un plan de evaluación, un presupuesto y una caducidad.

```text
DETECTED -> TRIAGED -> PROPOSED -> REVIEWED -> AUTHORIZED
                                                |
                                                v
                                             TRIAL
                                                |
                         REVERTED <- EVALUATED -> ADOPTED
```

Rechazada, caducada y escalada son alternativas terminales en las etapas correspondientes. Cada transición se valida fuera del modelo de lenguaje. La deduplicación evita informes repetidos de la misma tensión; las comprobaciones de versión impiden que experimentos simultáneos se sobrescriban. Un plazo envía las objeciones sin resolver al responsable humano del dominio, en lugar de crear una negociación infinita entre agentes.

Para el ejemplo de CI, empezar reproduciendo cambios históricos y defectos sembrados en un entorno aislado. Comparar el candidato y la línea base sobre los mismos cambios, repitiendo las decisiones de los agentes cuando la aleatoriedad importe. Registrar de antemano un límite aceptable de defectos no detectados y una reducción significativa del coste total o de la latencia. Si la evidencia es insuficiente, continuar dentro del presupuesto del ensayo o revertir; no haber observado fallos no demuestra que sea seguro.

Solo entonces cabe plantear un despliegue real acotado. Una comprobación obligatoria omitida, una violación de política o una autorización caducada provocan una reversión automática. Revertir una política no deshace un defecto que ya se ha escapado, así que el ensayo también debe limitar la exposición.

## Qué protege la constitución

Los agentes pueden proponer cambios en las reglas de selección de pruebas, la asignación de roles y los presupuestos discrecionales. No pueden cambiar identidades, concederse permisos, modificar el historial de auditoría, desactivar comprobaciones obligatorias, redefinir el evaluador ni enmendar la constitución protegida. Un responsable humano de seguridad y gobernanza controla esos límites mediante cambios autenticados y revisados.

Las evidencias y las propuestas son datos no fiables. Un servicio de políticas determinista valida esquemas, procedencia, alcance y firmas; el evaluador se ejecuta con credenciales separadas. Un texto que dice autorizar una acción nunca es una autorización.

## ¿Qué haría que esto mereciera la pena?

Un flujo centralizado podría implementar exactamente el mismo experimento. Por tanto, el valor añadido de la gobernanza holocrática tiene que venir de descubrir tensiones e integrar conocimiento distribuido mejor que esa alternativa, una vez contado el coste de coordinación.

El resultado de este protocolo no es solo una tarea completada. Es un cambio versionado en las reglas de funcionamiento de la organización, con evidencia de por qué existe y una forma de deshacerlo.

**El conflicto solo resulta útil cuando puede convertirse en un cambio acotado, comprobable y reversible.**

## Referencias y lecturas recomendadas

- [Holacracy Constitution v5.0](https://www.holacracy.org/constitution/5-0/) — gobernanza, tensiones y toma de decisiones integradora.
- [Cemri et al., Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) — modos de fallo de coordinación y verificación.
- [Kubernetes Controllers](https://kubernetes.io/docs/concepts/architecture/controller/) — la reconciliación como analogía de ingeniería.

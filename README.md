# Daniela Rodríguez Toríz

**QA & Validación UX/UI · Product Operations · Experiencia de Usuario en Producto Digital**

Ciudad de México · [daniela.rztz26@gmail.com](mailto:daniela.rztz26@gmail.com) · 55 4512 1599
[LinkedIn](https://www.linkedin.com/in/daniela-r-toriz-024aa869/?locale=es)

---

## Sobre mí

Llevo seis años en el punto donde el producto se encuentra con el usuario: validando, encontrando dónde se rompe y rediseñando para que deje de romperse. Mi camino no fue el típico —entré por soporte técnico, seguí por QA y terminé rediseñando flujos completos de producto— y eso me dio algo que no es común: entiendo cómo se construye un producto, cómo falla técnicamente y cómo lo vive quien lo usa del otro lado.

Mi formación en Psicología Clínica es la herramienta que más uso sin que aparezca en el título del puesto. Saber escuchar lo que alguien realmente necesita —y no lo que dice que necesita— es la mitad del trabajo de investigación con usuarios.

Actualmente curso Ingeniería en Desarrollo de Software y trabajo en operaciones de producto en telecomunicaciones.

**Dónde he trabajado:** Conekta (fintech de pagos) · Spin · Santander vía Sphera-TI · Visa · Gazeti Telecom

---

## Caso 1 — Rediseño del onboarding de comercios

**Conekta · 2022–2024 · De 7 días a 24 horas de validación**

### El contexto

Conekta es una plataforma de pagos en línea. Para que un comercio pueda empezar a cobrar necesita pasar por un proceso de alta que valida su identidad y su documentación. Ese proceso era la primera experiencia real de cualquier cliente con el producto.

Yo entré como QA validando la plataforma. Lo que encontré no era un bug: era un proceso que funcionaba técnicamente pero fallaba como experiencia.

### El problema

El alta tardaba **7 días** en completarse. El flujo era manual y rudimentario, con pasos que se habían acumulado con el tiempo sin que nadie los cuestionara. Varios no aportaban valor ni al comercio ni al negocio: existían porque siempre habían existido.

El costo era doble. Del lado del cliente, una semana de espera entre "quiero usar esto" y "ya puedo cobrar" es una semana entera para arrepentirse, y muchos abandonaban antes de terminar el registro. Del lado interno, el equipo de validación gastaba horas en revisión manual de documentos.

> **[COMPLETAR]** Aquí conviene detallar cuántos pasos tenía el flujo original, cuáles eliminaste y en qué punto específico abandonaban los comercios. Es el bloque que más se lee de un caso de estudio.

### Cómo lo investigué

Mi posición de QA me daba algo valioso: recorría el flujo completo una y otra vez, como lo haría un usuario, pero con la obligación de documentar cada fricción. Ahí es donde se acumula la evidencia.

> **[COMPLETAR]** ¿Qué más usaste? Tickets de soporte, conversaciones con comercios, datos de abandono por etapa, retroalimentación del equipo de validación. Aunque no lo llamaras "research" entonces, lo era — nómbralo ahora.

### Qué diseñé

**Auditoría y simplificación del flujo.** Recorrí el proceso de principio a fin y separé los pasos que cumplían una función real de los que solo agregaban carga. Eliminé los segundos y reordené la secuencia para reducir el esfuerzo cognitivo del comercio durante el registro.

**Propuesta de validación automática.** Especifiqué e impulsé ante el equipo de desarrollo la incorporación de **validación documental automática** y **prueba de vida en línea**. La idea era sustituir la revisión manual —que era la causa real de los 7 días— por verificación en tiempo real dentro del propio flujo.

Esto no era una mejora de interfaz. Era cambiar el modelo del proceso: de "el comercio envía y espera" a "el comercio se valida mientras avanza".

**Colaboración.** Trabajé con desarrollo sobre Figma para revisar los flujos propuestos y con el equipo de operaciones para asegurar que la automatización no comprometiera el cumplimiento regulatorio.

> **[COMPLETAR — VISUAL]** Un diagrama de flujo del antes y el después. Es lo único visual que necesita este caso y lo puedes hacer en FigJam en una tarde.

### El resultado

| | Antes | Después |
|---|---|---|
| Tiempo de validación | 7 días | 24 horas |
| Reducción | — | **86%** |
| Revisión documental | Manual | Automática + prueba de vida |

Menos fricción para el comercio, activación seis días más rápida y una carga operativa considerablemente menor para el equipo de validación interna.

### Qué haría distinto hoy

> **[COMPLETAR]** Esta sección la subestima todo el mundo y es de las que más pesan en entrevista: demuestra criterio, no solo ejecución. Algunas ideas: medir la tasa de finalización por etapa antes de intervenir, hacer pruebas de usabilidad con comercios reales antes de especificar, definir métricas base desde el inicio.

---

## Caso 2 — Simplificación del plugin de e-commerce

**Conekta · 2022–2024 · De ~100 tickets por lanzamiento a prácticamente 1**

### El contexto

Conekta distribuía un plugin propio para que las tiendas en línea pudieran integrar pagos sin desarrollo a la medida. El plugin operaba sobre **Shopify, Tiendanube, VTEX, PrestaShop y Magento**, cada una con su propia lógica, su propio panel y su propia forma de instalar extensiones.

El plugin era, para la mayoría de los comercios, el producto entero. Si la integración fallaba, Conekta fallaba.

### El problema

Durante mis validaciones de QA UX/UI detecté que la integración resultaba confusa para el comercio. No era que el plugin no funcionara: era que el usuario no lograba configurarlo bien por su cuenta.

El síntoma medible eran los tickets. **Cada lanzamiento en una plataforma nueva generaba alrededor de 100 tickets de soporte por problemas de integración.** Ese número decía dos cosas: que el flujo no era autoexplicativo y que el costo de soporte escalaba con cada plataforma que agregábamos.

> **[COMPLETAR]** Los errores de configuración más frecuentes, y si alguna plataforma era notablemente peor que las demás. Un ejemplo concreto de confusión vale más que la descripción general.

### Cómo lo investigué

Recorrí el proceso de instalación y configuración en cada una de las plataformas y documenté los puntos exactos de fricción, plataforma por plataforma. Los tickets de soporte funcionaron como fuente de investigación: los patrones repetidos señalaban dónde el diseño estaba fallando, no dónde el usuario se estaba equivocando.

### Qué diseñé

**Rediseño de la integración.** Trabajé sobre Figma con el equipo de desarrollo para simplificar el flujo de instalación y configuración, con el objetivo de que fuera autoexplicativo: que el comercio pudiera terminar sin llamar a nadie.

**Habilitación del usuario.** Esta fue la mitad de la solución. Diseñé y escribí la **documentación de integración, los manuales por plataforma y sesiones informativas en línea** para los comercios. El material forma parte de la documentación oficial de Conekta.

Aquí hay una lección que me llevé: rediseñar la interfaz no era suficiente. Un producto que se integra en cinco plataformas distintas necesita que el contenido y el diseño resuelvan el problema juntos. La documentación no fue un anexo, fue parte del diseño.

> **[COMPLETAR — ENLACE]** Enlaza directo a la documentación pública en el sitio de Conekta. Es evidencia verificable de tu trabajo, y casi ningún candidato en transición a UX puede mostrar algo así.

### El resultado

| | Antes | Después |
|---|---|---|
| Tickets por lanzamiento de plataforma | ~100 | ~1 |
| Reducción | — | **~99%** |
| Autonomía del comercio | Dependiente de soporte | Instalación autogestionada |

### Qué haría distinto hoy

> **[COMPLETAR]** Ideas: pruebas de usabilidad moderadas con comercios antes del rediseño, un sistema de contenido reutilizable entre plataformas en vez de manuales independientes, instrumentar la caída en el flujo de instalación para saber dónde se atoran sin depender de los tickets.

---

## Cómo trabajo

**Investigación** — Entrevistas y escucha directa de usuarios, análisis de tickets y patrones de soporte, recorrido sistemático de flujos, análisis de comportamiento

**Diseño** — Mapeo y rediseño de flujos, simplificación de procesos, especificación de requerimientos para desarrollo, Figma

**Contenido** — Documentación de producto, manuales de integración, UX writing, capacitación y sesiones con clientes

**Validación** — Pruebas de usabilidad, QA funcional y de interfaz, contraste de implementación contra diseño, pruebas de aceptación, Selenium y Cypress

**Datos** — SQL y PostgreSQL, Redash, definición y seguimiento de métricas de uso

**Colaboración** — Enlace entre producto, desarrollo, QA, soporte y negocio · Agile/Scrum · ITIL

---

## Formación

**Ingeniería en Desarrollo de Software** — UVEG (en curso)
**Psicología Clínica** — Universidad Latinoamericana (ULA)
**Formación en QA y UX/UI** — Udemy
**ITIL Foundation** · **Scrum Fundamentals**

---

## Trayectoria

**Ops & Routing Manager** — Gazeti Telecom · Feb 2026 – Actualidad
**Gestor de Cambios, Incidentes y Problemas** — Sphera-TI / Santander · Abr 2025 – Abr 2026
**QA Engineer** — Spin · Sep 2024 – Feb 2025
**QA Jr** — Conekta · Abr 2022 – Sep 2024
**Especialista de Soporte Técnico** — Conekta · Feb 2021 – Abr 2022
**Especialista de Soporte Técnico** — Visa · Oct 2018 – Feb 2020

---

## Conversemos

[daniela.rztz26@gmail.com](mailto:daniela.rztz26@gmail.com) · 55 4512 1599 · [LinkedIn](https://www.linkedin.com/in/daniela-r-toriz-024aa869/?locale=es)

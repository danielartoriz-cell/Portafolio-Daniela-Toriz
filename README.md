# Daniela Rodríguez Toríz

**Defect & Incident Manager · ITSM · QA · Banca y telecomunicaciones**

Ciudad de México · [daniela.rztz26@gmail.com](mailto:daniela.rztz26@gmail.com) · [+52 55 4344 0426](tel:+525543440426)
[LinkedIn](https://www.linkedin.com/in/daniela-r-toriz-024aa869/?locale=es) · [Sitio](https://danielartoriz-cell.github.io/Portafolio-Daniela-Toriz/)

---

## Sobre mí

Soy **Defect & Incident Manager en AppWhere para BanCoppel**. Tengo 15 años de experiencia en TI y más de ocho en gestión de servicios (ITSM). He trabajado en banca, fintech, telecomunicaciones y centros de contacto.

Empecé coordinando equipos de soporte. Después aprendí a diagnosticar fallas de telefonía, probar aplicaciones y rediseñar procesos de alta de comercios. Hoy uso esa experiencia para conectar el impacto que reporta el negocio con las pruebas que necesita el equipo técnico para dar una falla por resuelta.

## Caso 1 — Incidentes y defectos en aplicaciones bancarias

**AppWhere · Cliente BanCoppel · Octubre de 2026 a la fecha**

### Cómo decido qué atender primero

En producción, identifico qué operación bancaria está afectada y con qué urgencia debe recuperarse. En preproducción, reviso qué parte del flujo falla y qué criterios de aceptación quedan pendientes. Con esa información priorizo el caso y coordino a QA, Desarrollo, Infraestructura y Negocio.

### Durante la atención

Acuerdo con los equipos las medidas de contención y doy seguimiento al restablecimiento. En los reportes a negocio distingo el impacto confirmado, las acciones en curso y los riesgos que siguen abiertos.

### Qué necesito para cerrar

Doy seguimiento a las pruebas funcionales y de aceptación de usuario (UAT). Documento las evidencias de la corrección, participo en el análisis de causa raíz (RCA) y mantengo el seguimiento de las acciones preventivas.

## Caso 2 — Coordinación de incidentes mayores y cambios

**Sphera-TI · Proyecto Santander · Abril de 2025 a abril de 2026**

### Recuperación del servicio

Durante incidentes mayores, reunía a los equipos técnicos en un puente de atención, acordaba medidas de contención y comunicaba a negocio y dirección cómo evolucionaba el impacto.

### Escalamiento y control de cambios

Revisaba la antigüedad de los tickets pendientes junto con los acuerdos de servicio (SLA) y de operación (OLA). Esto me permitía identificar qué casos requerían escalamiento antes del vencimiento.

En los comités de cambios revisaba la ventana de implementación, los criterios para autorizar o detener el cambio y el plan de reversión. Tras el incidente, documentaba el cierre y el análisis de causa raíz.

## Caso 3 — Escalamiento de fallas de voz y mensajería

**Gazeti Telecomm · Febrero a septiembre de 2026**

### Del diagnóstico al operador

Para investigar degradaciones de voz analizaba los registros de llamadas (CDR) en PostgreSQL. Con los datos de volumen, efectividad y causas de falla, podía explicar a clientes y proveedores qué se estaba investigando.

### Una matriz para cuatro operadores

Consolidé en un solo documento las rutas de escalamiento de Telcel, AT&T, izzi y Altán. Para cada operador definí los responsables, los niveles de atención y los tiempos de respuesta. El equipo podía consultar con quién continuar el caso y cuándo escalarlo.

## Caso 4 — Rediseño del onboarding de comercios

**Conekta · 2022–2024 · De 7 días a 24 horas de validación**

### El contexto

Conekta es una plataforma de pagos en línea. Para que un comercio pueda empezar a cobrar necesita pasar por un proceso de alta que valida su identidad y su documentación. Ese proceso era la primera experiencia real de cualquier cliente con el producto.

Yo entré como QA validando la plataforma. Lo que encontré no era un bug: era un proceso que funcionaba técnicamente pero fallaba como experiencia.

### El problema

El alta tardaba **7 días** en completarse. El flujo era manual y rudimentario, con pasos que se habían acumulado con el tiempo sin que nadie los cuestionara. Varios no aportaban valor ni al comercio ni al negocio: existían porque siempre habían existido.

El costo era doble. Del lado del cliente, una semana de espera entre "quiero usar esto" y "ya puedo cobrar" es una semana entera para arrepentirse, y muchos abandonaban antes de terminar el registro. Del lado interno, el equipo de validación gastaba horas en revisión manual de documentos.

### Cómo lo investigué

Mi posición de QA me daba algo valioso: recorría el flujo completo una y otra vez, como lo haría un usuario, pero con la obligación de documentar cada fricción. Ahí es donde se acumula la evidencia.

Los años previos en soporte técnico también contaron. Cuando has atendido a los usuarios que se atoran, reconoces el patrón antes de que se convierta en un ticket.

### Qué diseñé

**Auditoría y simplificación del flujo.** Recorrí el proceso de principio a fin y separé los pasos que cumplían una función real de los que solo agregaban carga. Eliminé los segundos y reordené la secuencia para reducir el esfuerzo cognitivo del comercio durante el registro.

**Propuesta de validación automática.** Especifiqué e impulsé ante el equipo de desarrollo la incorporación de **validación documental automática** y **prueba de vida en línea**. La idea era sustituir la revisión manual —que era la causa real de los 7 días— por verificación en tiempo real dentro del propio flujo.

Esto no era una mejora de interfaz. Era cambiar el modelo del proceso: de "el comercio envía y espera" a "el comercio se valida mientras avanza".

**Colaboración.** Trabajé con desarrollo sobre Figma para revisar los flujos propuestos y con el equipo de operaciones para asegurar que la automatización no comprometiera el cumplimiento regulatorio.

### El resultado

|                      | Antes  | Después                     |
| -------------------- | ------ | --------------------------- |
| Tiempo de validación | 7 días | 24 horas                    |
| Reducción            | —      | **86%**                     |
| Revisión documental  | Manual | Automática + prueba de vida |

Menos fricción para el comercio, activación seis días más rápida y una carga operativa considerablemente menor para el equipo de validación interna.

### Qué haría distinto hoy

Instrumentaría la tasa de finalización por etapa **antes** de intervenir. Tenía claro que el proceso era lento, pero no tenía el dato de en qué paso exacto se caía la gente — lo deduje recorriendo el flujo, no midiéndolo. Con esa medición, la priorización habría sido más precisa y el impacto más fácil de defender ante producto.

---

## Caso 5 — Simplificación del plugin de e-commerce

**Conekta · 2022–2024 · De ~100 tickets por lanzamiento a prácticamente 1**

### El contexto

Conekta distribuía un plugin propio para que las tiendas en línea pudieran integrar pagos sin desarrollo a la medida. El plugin operaba sobre **Shopify, Tiendanube, VTEX, PrestaShop y Magento**, cada una con su propia lógica, su propio panel y su propia forma de instalar extensiones.

El plugin era, para la mayoría de los comercios, el producto entero. Si la integración fallaba, Conekta fallaba.

### El problema

Durante mis validaciones de QA UX/UI detecté que la integración resultaba confusa para el comercio. No era que el plugin no funcionara: era que el usuario no lograba configurarlo bien por su cuenta.

El síntoma medible eran los tickets. **Cada lanzamiento en una plataforma nueva generaba alrededor de 100 tickets de soporte por problemas de integración.** Ese número decía dos cosas: que el flujo no era autoexplicativo y que el costo de soporte escalaba con cada plataforma que agregábamos.

### Cómo lo investigué

Recorrí el proceso de instalación y configuración en cada una de las plataformas y documenté los puntos exactos de fricción, plataforma por plataforma. Los tickets de soporte funcionaron como fuente de investigación: los patrones repetidos señalaban dónde el diseño estaba fallando, no dónde el usuario se estaba equivocando.

### Qué diseñé

**Rediseño de la integración.** Trabajé sobre Figma con el equipo de desarrollo para simplificar el flujo de instalación y configuración, con el objetivo de que fuera autoexplicativo: que el comercio pudiera terminar sin llamar a nadie.

**Habilitación del usuario.** Esta fue la mitad de la solución. Diseñé y escribí la **documentación de integración, los manuales por plataforma y sesiones informativas en línea** para los comercios. El material forma parte de la documentación oficial de Conekta.

Aquí hay una lección que me llevé: rediseñar la interfaz no era suficiente. Un producto que se integra en cinco plataformas distintas necesita que el contenido y el diseño resuelvan el problema juntos. La documentación no fue un anexo, fue parte del diseño.

### El resultado

|                                       | Antes                  | Después                    |
| ------------------------------------- | ---------------------- | -------------------------- |
| Tickets por lanzamiento de plataforma | ~100                   | ~1                         |
| Reducción                             | —                      | **~99%**                   |
| Autonomía del comercio                | Dependiente de soporte | Instalación autogestionada |

### Qué haría distinto hoy

Construiría un sistema de contenido reutilizable en vez de manuales independientes por plataforma. Escribí cinco documentos que compartían el 70% de su contenido, y cada cambio en el producto obligaba a actualizar cinco lugares. Un núcleo común con variaciones por plataforma habría sido más sostenible y menos propenso a quedar desactualizado.

---

## Cómo trabajo

**Seguimiento del servicio.** Diseñé un tablero de 14 indicadores con alertas visuales para revisar el cumplimiento de SLA, los tiempos de resolución, la reincidencia y el volumen de tickets pendientes.

**Procesos y controles.** Diseñé un modelo de gestión basado en ITIL 4 y Scrum con procedimientos de escalamiento y reversión de cambios.

**Herramientas.** Trabajo con Jira Service Management, ServiceNow, Zendesk, GLPI y Zammad. Para analizar datos uso SQL, PostgreSQL, Redash y Excel. Para pruebas funcionales y de regresión he usado Selenium, Cypress y Postman.

## Trayectoria

**AppWhere · Cliente BanCoppel** — Defect & Incident Manager · Oct 2026 – Actualidad

**Gazeti Telecomm** — Routing & Operations Manager · Feb 2026 – Sep 2026

**Sphera-TI · Proyecto Santander** — Gestora de Cambios, Incidentes y Problemas · Abr 2025 – Abr 2026

**Spin** — QA Engineer · Sep 2024 – Feb 2025

**Conekta** — Especialista de Soporte Técnico y QA · Feb 2021 – Sep 2024

**Visa** — Especialista de Soporte Técnico · Oct 2018 – Feb 2020

**Mitrol** — Soporte Técnico de Segundo Nivel en Telefonía · Ene 2017 – Oct 2018

**TKM Customer Solutions** — Coordinadora de Field Services y Service Desk · Feb 2011 – Ene 2017

## Formación

**Ingeniería en Desarrollo de Software** — Universidad Virtual del Estado de Guanajuato (en curso).

**Licenciatura en Psicología Clínica** — Universidad Latinoamericana.

**Certificaciones y cursos** — ITIL Foundation, Scrum Fundamentals, Diseño UX (Google) y QA y UX/UI (Udemy).

**Idiomas** — Español nativo e inglés intermedio con énfasis en lectura y escritura técnica.

## Conversemos

Ciudad de México · Disponibilidad para trabajo remoto y guardias ante incidentes críticos.

[daniela.rztz26@gmail.com](mailto:daniela.rztz26@gmail.com) · [+52 55 4344 0426](tel:+525543440426) · [WhatsApp](https://wa.me/525543440426) · [LinkedIn](https://www.linkedin.com/in/daniela-r-toriz-024aa869/?locale=es)

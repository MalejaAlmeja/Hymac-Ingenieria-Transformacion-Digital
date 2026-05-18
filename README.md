# Hymac Ingeniería: Transformación Digital con Odoo

Repositorio de documentación, configuración y seguimiento del proyecto de transformación digital de **Hymac Ingeniería S.A.S.** usando Odoo.

## Acceso al entorno Odoo

🔗 **Odoo Hymac:** https://hymac-ingenieria-sas.odoo.com/odoo

> Este repositorio documenta la configuración propuesta e implementada para la prueba de concepto del sistema, enfocada en gerencia, coordinación técnica e ingenieros.
> Las credenciales de acceso se pueden encontrar en el PDF dentro de este repositorio.
---

## Objetivo del proyecto

Centralizar la gestión operativa y documental de Hymac en Odoo, especialmente para:

- Gestionar proyectos reales de la empresa, por ejemplo: `Pepsico`, con líder técnico, contrato, equipo, roles, procedimientos y documentos.
- Asignar tareas pendientes a cada usuario según su responsabilidad.
- Registrar horas de trabajo por proyecto.
- Mantener trazabilidad de actividades, citas, reuniones, documentos, encuestas y comunicaciones.
- Preparar una prueba de concepto con gerencia, coordinador técnico e ingenieros.
- Explorar la integración con carpetas/documentos externos y, eventualmente, con el servidor físico de la empresa.

---

## Módulos activos

La instancia de Odoo de Hymac incluye los siguientes módulos principales:

| Módulo | Uso recomendado en Hymac | Relación con el proceso actual |
|---|---|---|
| **Conversaciones** | Comunicación interna por canales, mensajes directos y seguimiento de actividades. | Útil para reducir comunicación dispersa por WhatsApp/correos y centralizar comentarios relacionados con proyectos. |
| **Actividades pendientes** | Vista personal de tareas, recordatorios y acciones asignadas a cada usuario. | Permite que cada ingeniero vea lo que debe hacer sin depender de recordatorios manuales. |
| **Calendario** | Programación de reuniones, visitas técnicas, entregas, revisiones y citas internas. | Ayuda a coordinar al equipo técnico y a gerencia con fechas claras. |
| **Citas** | Agendamiento de reuniones con clientes, proveedores o personal interno. | Puede usarse para organizar reuniones técnicas o comerciales de forma estructurada. |
| **Artículos** | Base de conocimiento interna: procedimientos, normativas, guías y buenas prácticas. | Sirve para documentar procedimientos de trabajo, instrucciones técnicas y normativa aplicable. |
| **Contactos** | Registro de clientes, proveedores, ingenieros, contactos técnicos y correos de proyecto. | Permite asociar cada proyecto con sus contactos clave. |
| **Tableros** | Visualización de indicadores y estado general de operación. | Puede mostrar proyectos activos, tareas vencidas, horas registradas y carga del equipo. |
| **IA** | Apoyo para redacción, análisis, automatización y consultas dentro del sistema. | Puede ayudar a resumir actividades, redactar procedimientos o apoyar documentación técnica. |
| **Bases de datos** | Organización de información estructurada no cubierta por otros módulos. | Puede usarse para contratos, normativas, matrices de proyectos o inventarios documentales. |
| **Proyecto** | Gestión central de proyectos, tareas, responsables, etapas y entregables. | Es el módulo principal para representar los proyectos reales de Hymac. |
| **Registro de horas** | Registro de tiempo invertido por persona, tarea y proyecto. | Permite saber cuánto tiempo dedica cada ingeniero a cada contrato o cliente. |
| **Encuestas** | Formularios internos o externos para levantar información. | Útil para entrevistas, evaluación de procesos, satisfacción interna o checklists de levantamiento. |
| **Firmar** | Firma digital de documentos. | Puede usarse para aprobaciones, consentimientos, actas o documentos administrativos. |
| **Empleados** | Gestión de perfiles del equipo: cargo, área, datos laborales y responsables. | Base para asignar tareas, roles y permisos en proyectos. |
| **Asistencias** | Control de entrada/salida o asistencia laboral. | Puede complementar el registro de horas cuando se requiera trazabilidad de disponibilidad. |
| **Vacaciones** | Solicitudes y aprobación de ausencias. | Ayuda a planear la disponibilidad de ingenieros para proyectos. |
| **Aplicaciones** | Administración de módulos instalados y nuevas funcionalidades. | Permite ampliar Odoo a medida que avance la transformación digital. |

---

## Configuración recomendada del módulo Proyecto

Cada proyecto de Hymac debe representar un contrato, cliente o frente de trabajo real.

### Ejemplo de proyecto

**Proyecto:** Pepsico

Campos:

- **Cliente:** Pepsico
- **Ingeniero líder:** responsable técnico principal.
- **Número de contrato:** identificador contractual.
- **Correo del proyecto:** correo o alias usado para comunicaciones del proyecto.
- **Descripción general:** alcance del trabajo.
- **Caracterización del proceso:** información técnica del proceso intervenido.
- **Instrucciones del cliente:** requisitos específicos.
- **Procedimiento de trabajo:** metodología o paso a paso operativo.
- **Normativas aplicables:** normas técnicas, legales o internas.
- **Equipo del proyecto:** ingenieros asignados.
- **Rol de cada ingeniero:** líder, apoyo técnico, documentación, revisión, campo, etc.
- **Plan de acción:** tareas, responsables, fechas y estado.
- **Documentos adjuntos:** contratos, actas, planos, informes, procedimientos y evidencias.
- **Hipervínculo a carpeta externa:** enlace a SharePoint, Google Drive, OneDrive, servidor o carpeta documental.

### Estructura sugerida de tareas

Dentro de cada proyecto se recomienda usar etapas tipo kanban:

1. **Por revisar**
2. **Planeado**
3. **En proceso**
4. **Pendiente de cliente**
5. **En revisión interna**
6. **Finalizado**
7. **Archivado / cerrado**

Cada tarea debe tener:

- Responsable asignado.
- Fecha límite.
- Descripción clara.
- Proyecto asociado.
- Documentos o enlaces relacionados.
- Actividades pendientes.
- Registro de horas.
- Comentarios de seguimiento.

---

## Actividades pendientes por usuario

Para que cada usuario vea sus tareas pendientes:

1. Crear usuarios para gerencia, coordinador técnico e ingenieros.
2. Asociar cada usuario con su empleado correspondiente.
3. En cada tarea, asignar el **responsable**.
4. Crear actividades con fecha límite, tipo de actividad y descripción.
5. Revisar la vista de **Actividades pendientes**, donde cada usuario verá sus acciones asignadas.
6. Usar notificaciones y recordatorios para tareas vencidas o próximas.

Esto permite que cada ingeniero tenga claridad sobre sus responsabilidades sin depender de seguimientos manuales.

---

## Encuestas y plantillas

El módulo **Encuestas** puede usarse para crear plantillas reutilizables, por ejemplo:

- Diagnóstico inicial de proyecto.
- Entrevista a ingenieros.
- Levantamiento técnico con cliente.
- Evaluación de satisfacción.
- Checklist de cierre de proyecto.
- Retroalimentación de la prueba de concepto.

Las encuestas ayudan a estandarizar la recolección de información para alimentar análisis, mapas de stakeholders, user journey maps, value heatmaps y oportunidades de mejora.

---

## Documentos, carpetas e hipervínculos

Para la gestión documental se maneja una estructura híbrida:

- Adjuntar documentos clave directamente en Odoo cuando sean necesarios para la trazabilidad.
- Usar hipervínculos a carpetas externas cuando los archivos sean pesados o estén en un servidor/document repository.
- Crear en cada proyecto un campo o sección llamada **Carpeta documental del proyecto**.
- Mantener una estructura de carpetas consistente por cliente/proyecto.

---

## Integración con servidor físico

Como parte de la evolución del proyecto, se puede evaluar la conexión entre Odoo y el servidor físico de Hymac.

Opciones posibles:

1. **Hipervínculos a carpetas del servidor:** opción simple para la prueba de concepto.
2. **Sincronización con almacenamiento en la nube:** SharePoint, OneDrive, Google Drive u otra herramienta.
3. **Integración técnica vía API o conectores:** opción más avanzada para fases posteriores.
4. **Migración parcial de documentos críticos a Odoo:** cuando se requiera trazabilidad directa.

---
## Roles principales

| Rol | Responsabilidades |
|---|---|
| **Gerencia** | Revisar estado general, aprobar decisiones, consultar tableros e indicadores. |
| **Coordinador técnico** | Asignar tareas, hacer seguimiento, revisar carga del equipo y validar entregables. |
| **Ingeniero líder** | Gestionar el proyecto, coordinar equipo, validar información técnica y asegurar cumplimiento. |
| **Ingenieros de apoyo** | Ejecutar tareas asignadas, registrar horas, cargar evidencias y actualizar avances. |
| **Administrador Odoo** | Configurar usuarios, permisos, módulos, plantillas y estructura del sistema. |

La implementación inicial se centra en los módulos de **Proyecto**, **Actividades pendientes**, **Registro de horas**, **Contactos**, **Calendario**, **Encuestas**, **Artículos** y **Documentos/enlaces externos**.

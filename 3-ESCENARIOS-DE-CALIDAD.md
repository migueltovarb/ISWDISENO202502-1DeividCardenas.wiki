## 3. Escenarios de Calidad

A continuación, se definen los escenarios de calidad (o pruebas de atributos de calidad) que permiten medir el cumplimiento de los Requerimientos No Funcionales (RNF) definidos.

---

### 3.1 Escenario de Rendimiento (Carga de Dashboard)

| Identificador | EC-001 |
| :--- | :--- |
| **Nombre** | Prueba de carga del Dashboard del Líder |
| **Requerimiento Asociado** | RNF-001: Carga rápida de dashboards |
| **Escenario (Estímulo)** | Un usuario con rol `LIDER` inicia sesión. El usuario está asignado como líder a **10 proyectos** y en el sistema existen un total de **500 tareas** asociadas a esos proyectos. |
| **Métrica de Calidad** | El Dashboard del Líder (RF-019), incluyendo todas las métricas y listas de tareas, debe cargarse y ser visible en la interfaz en **menos de 3 segundos**. |

### 3.2 Escenario de Seguridad (Control de Acceso)

| Identificador | EC-002 |
| :--- | :--- |
| **Nombre** | Prueba de acceso no autorizado (Horizontal) |
| **Requerimiento Asociado** | RNF-004: Control de Acceso Basado en Roles (RBAC) |
| **Escenario (Estímulo)** | Un usuario `COLABORADOR` (autenticado) obtiene la URL de un proyecto en el que **no** está asignado. El usuario intenta acceder a la vista detallada de ese proyecto (RF-010) pegando la URL directamente en el navegador. |
| **Métrica de Calidad** | El sistema **debe** rechazar la solicitud. **No debe** mostrar ningún dato del proyecto. Debe redirigir al usuario a una página de "Acceso Denegado" (o un error 403/404) en **menos de 1 segundo**. |

### 3.3 Escenario de Usabilidad (Diseño Responsivo)

| Identificador | EC-003 |
| :--- | :--- |
| **Nombre** | Prueba de usabilidad en móvil (Formulario de Tarea) |
| **Requerimiento Asociado** | RNF-007: Diseño Responsivo (Mobile-First) |
| **Escenario (Estímulo)** | Un `LIDER` accede a la aplicación desde un navegador móvil (ej. Chrome en Android) con un ancho de pantalla de 360px. El usuario navega hasta el formulario de "Crear Tarea" (RF-012). |
| **Métrica de Calidad** | El `LIDER` debe ser capaz de completar todos los campos del formulario (título, descripción, asignado, prioridad) y enviarlo **sin** necesidad de hacer zoom o scroll horizontal. |

### 3.4 Escenario de Fiabilidad (Integridad de Datos)

| Identificador | EC-004 |
| :--- | :--- |
| **Nombre** | Prueba de integridad de datos (Eliminar Proyecto) |
| **Requerimiento Asociado** | RNF-011: Integridad de datos |
| **Escenario (Estímulo)** | Un `ADMIN` o `LIDER` intenta eliminar un Proyecto (RF-008) que actualmente tiene una o más Tareas (RF-012) asociadas a él. |
| **Métrica de Calidad** | El sistema **debe** impedir la eliminación del proyecto. Debe mostrar un mensaje de error claro al usuario (ej. "No se puede eliminar un proyecto que contiene tareas"). Los datos en la base de datos (proyecto y tareas) deben permanecer intactos. |
En esta sección encontrarás el catálogo de reportes generados para **Graph-tools**. Estas herramientas transforman datos crudos de Microsoft Graph en información visual y accionable para auditar el estado del tenant.

## 📈 Reportes Disponibles

### 🖥️ Informe interactivo de dispositivos (Intune & Entra ID)

Consolida en un único panel visual la información dispersa entre los portales de administración de dispositivos y el directorio activo.

* **Objetivo:** Obtener una visión 360° del inventario, detectando discrepancias de registro y estados de cumplimiento en tiempo real.
* **Capacidades:** 
    * **Filtros Dinámicos:** Segmentación por SO (Windows, iOS, Android, macOS).
    * **Estado de Salud:** Visualización gráfica de dispositivos *Compliant* vs *Non-Compliant*.
    * **Higiene de Datos:** Identificación de dispositivos "Stale" (sin actividad reciente) en Entra ID.
* **Formato de salida:** Reporte HTML interactivo.
* **Estado:** 📅 Próximamente

### 🔐 Auditoría de Aplicaciones y Permisos

Analiza qué aplicaciones tienen permisos de lectura o escritura en todo el tenant y detecta privilegios excesivos.

* **Objetivo:** Identificar riesgos de seguridad por aplicaciones con permisos "High Impact".
* **Lógica:** Cruce de datos entre Service Principals y App Roles.
* **Estado:** 📅 Próximamente

### 👥 Inventario de Grupos sin Propietario

Listado de grupos (M365, Seguridad, Distribución) que no tienen administradores asignados o están inactivos.

* **Objetivo:** Reducir el "sprawl" de grupos y asegurar la gobernanza de recursos.
* **Estado:** 📅 Próximamente

---

## 📌 Cómo usar estas guías

Cada enlace superior te llevará a una página detallada que incluye:

* **Permisos de API** necesarios (ej. `DeviceManagementManagedDevices.Read.All`).
* **Parámetros** del script para filtrar por grupos o unidades administrativas.
* **Guía de Visualización** para navegar por los gráficos interactivos.

⬅️ [Volver al Inicio](./Home.md)
# 📊 Reporting & Auditoría

En esta sección encontrarás el catálogo de reportes avanzados de **Graph-tools**. Estas herramientas transforman datos crudos de Microsoft Graph en información visual y accionable para auditar el estado real del tenant.

## 📈 Reportes disponibles

### 🖥️ Informe interactivo de dispositivos (Intune & Entra ID)
Consolida en un único panel visual la información dispersa entre los portales de administración de dispositivos y el directorio activo.

* **Objetivo:** Obtener una visión 360° del inventario, detectando discrepancias de registro y estados de cumplimiento.
* **Capacidades:** 
    * **Filtros Dinámicos:** Segmentación por SO (Windows, iOS, Android, macOS).
    * **Estado de Salud:** Visualización gráfica de cumplimiento (*Compliant* vs *Non-Compliant*).
    * **Higiene de Datos:** Identificación de dispositivos "Stale" (inactivos) en Entra ID.
* **Formato de salida:** Reporte HTML interactivo.
* **Estado:** 📅 Próximamente

### 🔐 Auditoría de aplicaciones y permisos
Analiza qué aplicaciones tienen permisos de lectura o escritura en todo el tenant y detecta privilegios excesivos o peligrosos.

* **Objetivo:** Identificar riesgos de seguridad por aplicaciones con permisos de alto impacto (*High Impact*).
* **Lógica:** Cruce de datos entre *Service Principals* y *App Roles*.
* **Estado:** 📅 Próximamente

### 👥 Inventario de grupos sin propietario
Identificación de grupos (M365, Seguridad, Distribución) que carecen de administradores asignados o presentan inactividad prolongada.

* **Objetivo:** Reducir el *sprawl* de grupos y asegurar la gobernanza de recursos en la organización.
* **Estado:** 📅 Próximamente

## 📌 Cómo usar estas guías

Cada enlace superior te llevará a una página detallada que incluye:
1. **Permisos de API** necesarios (ej. `DeviceManagementManagedDevices.Read.All`).
2. **Parámetros** de filtrado por grupos o unidades administrativas.
3. **Guía de Visualización** para navegar por los gráficos interactivos generados.

[⬅️ Volver al Inicio](Home)
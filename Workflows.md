# ⚙️ Workflows & Automatizaciones

En esta sección encontrarás el catálogo de herramientas disponibles en **Graph-tools**. Cada flujo está diseñado para resolver un reto específico de administración en el ecosistema Microsoft 365.

## 🛠️ Herramientas Disponibles

### 🧹 [Limpieza de Entra ID - Intune](Sync-EntraIntuneDevices)
Optimiza tu inventario eliminando dispositivos obsoletos o duplicados.
* **Objetivo:** Mantener la higiene de registros en Entra ID e Intune de forma sincronizada.
* **Trigger:** Manual.
* **Estado:** ✅ Operativo

### 👯 [Limpieza de duplicados en Intune](Intune-Duplicate-Cleanup)
Especialista en detectar y eliminar registros redundantes basados en hardware único.
* **Objetivo:** Garantizar un inventario de Intune limpio preservando solo el registro con la sincronización más reciente.
* **Lógica:** Validación por número de serie y confirmación manual.
* **Trigger:** Manual.
* **Estado:** ✅ Operativo

### 📇 [Sincronización de GAL a contactos](Sync-GALtoContacts)
Automatiza la visibilidad de la Global Address List directamente en los contactos personales de los usuarios.
* **Objetivo:** Facilitar la identificación de llamadas y búsqueda de compañeros en dispositivos móviles (iOS/Android).
* **Scope:** Usuarios seleccionados o toda la organización.
* **Trigger:** Manual o Programado (Azure Automation Account).
* **Estado:** 📅 Próximamente

### 📇 [Buscador de contactos](ContactLookup)
Automatiza la visibilidad de la Lista Global de Direcciones (GAL) directamente en los contactos personales de los usuarios.

* **Objetivo:** Buscar y verificar los datos de un contacto seleccionado dentro del buzón de un usuario para confirmar su existencia y validar la exactitud de su información. Esta utilidad complementa directamente a la herramienta de sincronización masiva de contactos en los buzones.
* **Alcance (Scope):** Usuarios seleccionados.
* **Ejecución (Trigger):** Manual (Ejecutable).
* **Estado:** ✅ Operativo

### 🏷️ [Etiquetado de dispositivos por atributos](Tag-DevicesByAttributes)
Asignación dinámica de nombres o etiquetas basada en datos del perfil del usuario (Departamento, Ciudad, etc.).
* **Objetivo:** Clasificar dispositivos en Intune automáticamente para aplicar políticas de cumplimiento o configuración.
* **Lógica:** Cruce de datos entre `Get-MgUser` y `Get-MgDevice`.
* **Estado:** 📅 Próximamente

## 📌 Cómo usar estas guías

Cada enlace superior te llevará a una página detallada que incluye:
1. **Permisos de API** necesarios (ej. `Device.ReadWrite.All`).
2. **Parámetros** técnicos del script.
3. **Ejemplos de ejecución** reales.

[⬅️ Volver al Inicio](Home)
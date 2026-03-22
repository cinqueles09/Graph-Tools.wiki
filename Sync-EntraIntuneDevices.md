# 🧹 Limpieza de Entra ID & Intune (Sync-GraphCleanup)

Esta herramienta ha sido diseñada para resolver uno de los problemas más comunes en la administración de puestos de trabajo: la **desincronización de inventario**. 

Actualmente, ni Microsoft Entra ID ni Intune ofrecen una funcionalidad nativa que compare ambos registros en tiempo real para detectar objetos "huérfanos" o inactivos. Este script automatiza esa auditoría y permite mantener la homogeneidad del entorno.

## 🔐 Requisitos Previos (App Registration)

Para ejecutar esta herramienta, es necesario crear un **Registro de Aplicación** en el centro de administración de Microsoft Entra con permisos de **Aplicación** (Application Permissions):

| Permiso API | Tipo | Descripción |
| :--- | :--- | :--- |
| `Device.ReadWrite.All` | Aplicación | Permite leer y eliminar objetos de dispositivo en Entra ID. |
| `DeviceManagementManagedDevices.ReadWrite.All` | Aplicación | Permite gestionar y eliminar dispositivos en Intune. |

> [!CAUTION]
> **Importante:** Asegúrate de conceder el "Admin Consent" (Consentimiento del administrador) en el portal de Azure tras añadir los permisos.

## ⚙️ ¿Cómo funciona?

## ⚙️ Paso 1: Autenticación Segura
Al iniciar el script, se solicitarán las credenciales del *App Registration*. El diseño garantiza que los secretos no queden guardados en el historial de la consola.

> **Captura:** Introducción de Tenant, Client ID y Secret.
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/6277f85d-1cab-4761-a748-b3bb9ef2f273" />

---

## 📅 Paso 2: Definición de la Fecha de Corte
El script te pedirá una fecha en formato `YYYY-MM-DD`. Cualquier dispositivo cuya última sincronización sea anterior a esta fecha será marcado como **Inactivo**.

> **Captura:** Prompt de entrada de fecha y confirmación.
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/b0c48316-cbdd-40ea-92b4-e242962d53d5" />

---

## 📊 Paso 3: Análisis y Reportes CSV
Antes de borrar nada, el script genera automáticamente una carpeta de auditoría en `C:\Temp`. **Es vital revisar estos archivos antes de proceder.**

> **Captura:** Carpeta con los archivos CSV generados.
n<img width="975" height="527" alt="image" src="https://github.com/user-attachments/assets/74da5f17-bbf7-4b36-be75-f72f1f6b1e70" />

---

## 🛠️ Paso 4: Proceso de Limpieza (Bloques)
El script irá preguntando bloque por bloque si deseas proceder con la eliminación. Muestra una tabla comparativa en la consola para facilitar la decisión.

### A. Dispositivos Duplicados
Identifica el mismo número de serie y marca para borrar el registro más antiguo.
> **Captura:** Tabla de duplicados detectados (KEEP vs DEL).
<img width="1290" height="623" alt="image" src="https://github.com/user-attachments/assets/8a8acad8-d85f-4e97-8fb1-d2a20246ed62" />

### B. Dispositivos Huérfanos y Registered
Analiza equipos Windows/Apple que están en Entra ID pero no tienen gestión activa en Intune.
> **Captura:** Confirmación de borrado de equipos Registered.
<img width="1291" height="1029" alt="image" src="https://github.com/user-attachments/assets/54843e5a-de6b-4171-ac99-c3d5e695d752" />



[⬅️ Volver a Workflows](⚙️-Workflows-&-Automatizaciones)
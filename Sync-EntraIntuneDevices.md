# 🧹 Limpieza de Entra ID & Intune (Sync-EntraIntuneDevices)

Esta herramienta resuelve la **desincronización de inventario** entre plataformas. Automatiza la auditoría de objetos "huérfanos" o inactivos que Microsoft Entra ID e Intune no gestionan de forma nativa en tiempo real.

## 🔐 Requisitos (App Registration)

Es necesario un **Registro de Aplicación** con los siguientes permisos de tipo **Aplicación**:

| Permiso API | Motivo |
| :--- | :--- |
| `Device.ReadWrite.All` | Lectura y eliminación de objetos en Entra ID. |
| `DeviceManagementManagedDevices.ReadWrite.All` | Gestión y eliminación de dispositivos en Intune. |

> [!IMPORTANT]
> Tras añadir los permisos, es obligatorio conceder el **Admin Consent** en el portal de Azure para que el script pueda operar.

## ⚙️ Proceso de ejecución

### 🔑 1. Autenticación segura
Al iniciar, el script solicita las credenciales del *App Registration*. El diseño utiliza `Read-Host -AsSecureString` para garantizar que los secretos no queden registrados en el historial de la consola.

![Autenticación](https://github.com/user-attachments/assets/6277f85d-1cab-4761-a748-b3bb9ef2f273)

### 📅 2. Definición de la fecha de corte
Se debe introducir una fecha en formato `YYYY-MM-DD`. Cualquier dispositivo cuya última sincronización sea anterior a esta fecha será marcado automáticamente como **Inactivo**.

![Fecha de Corte](https://github.com/user-attachments/assets/b0c48316-cbdd-40ea-92b4-e242962d53d5)

### 📊 3. Análisis y reportes CSV
Antes de realizar cualquier cambio, el script genera una carpeta de auditoría en `C:\Temp`. 

> [!CAUTION]
> **Revisión Obligatoria:** Es vital validar los archivos CSV generados antes de proceder con el borrado. Estos archivos sirven como backup de información de los objetos que serán procesados.

![Archivos CSV](https://github.com/user-attachments/assets/74da5f17-bbf7-4b36-be75-f72f1f6b1e70)

### 🛠️ 4. Bloques de limpieza
El script procesa la eliminación por bloques temáticos, solicitando confirmación manual para cada uno:

#### A. Dispositivos duplicados
Identifica registros con el mismo número de serie y propone conservar el más reciente (KEEP) frente al antiguo (DEL).
![Duplicados](https://github.com/user-attachments/assets/8a8acad8-d85f-4e97-8fb1-d2a20246ed62)

#### B. Dispositivos huérfanos y registered
Analiza equipos (Windows/Apple) presentes en Entra ID que han perdido la gestión activa en Intune o mantienen registros obsoletos de tipo "Workplace Join".
![Huérfanos](https://github.com/user-attachments/assets/54843e5a-de6b-4171-ac99-c3d5e695d752)

[⬅️ Volver a Workflows](Workflows)
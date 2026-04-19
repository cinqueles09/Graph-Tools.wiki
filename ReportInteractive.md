# 📊 Intune + Entra ID Assessment Dashboard

> Script de evaluación baseline para tenants Microsoft 365. Conecta con Microsoft Graph, recoge el estado real del entorno y genera un dashboard HTML interactivo listo para compartir con el cliente.

---

## ¿Qué hace este script?

Cuando llegamos a un cliente nuevo (o hacemos una revisión periódica), necesitamos una foto rápida y fiable de cómo está su entorno de dispositivos y de identidad. Eso es exactamente lo que hace este script: se autentica contra Microsoft Graph, extrae los datos relevantes de Intune y Entra ID, y genera un fichero HTML autocontenido que funciona como dashboard interactivo sin necesidad de ninguna herramienta adicional.

No modifica nada en el tenant. Solo lectura.

> [!IMPORTANT]  
> Este informe no sustituye a las plataformas oficiales de gestion (Intune, Entra ID y Azure).  
> Su objetivo es ofrecer una vision resumida y consolidada de la informacion disponible.

## Requisitos previos

Antes de ejecutarlo necesitas tener preparado lo siguiente:

**PowerShell 5.1 o superior** — funciona tanto en Windows PowerShell como en PowerShell 7.

**Un App Registration en Azure** con los siguientes permisos de aplicación (Application Permissions) y con el admin consent concedido:

| Permiso | Para qué se usa |
|---|---|
| `Device.Read.All` | Leer dispositivos de Entra ID |
| `DeviceManagementConfiguration.Read.All` | Leer configuraciones de Intune |
| `DeviceManagementManagedDevices.Read.All` | Leer dispositivos gestionados por Intune y estados de directivas de cumplimiento |

**Las credenciales del App Registration:**
- Tenant ID
- Client ID
- Client Secret

> ⚠️ El Client Secret se solicita de forma segura mediante `-AsSecureString`. Nunca lo pongas hardcodeado en el script.


## Cómo ejecutarlo

```powershell
.\AuditBaseline.ps1
```

El script es interactivo: te pedirá los datos por consola uno a uno.

```
Tenant ID        : xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
Client ID        : xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
Client Secret    : ********************************
Nombre del Cliente: Empresa Ejemplo S.L.
URL Logo Cliente  : https://ejemplo.com/logo.png  (Enter para logo genérico)
```

Una vez introducidos los datos, se conecta a Graph, recoge toda la información y genera el HTML en la misma carpeta donde está el script. Lo abre automáticamente en el navegador al terminar.

El fichero generado sigue el formato:
```
Assessment_EmpresaEjemplo_20260419.html
```

## Qué datos recoge

### Intune — Dispositivos gestionados

Consulta el endpoint `/deviceManagement/managedDevices` con soporte de paginación para tenants grandes. Recoge:

- Nombre del dispositivo y usuario asignado
- Sistema operativo y versión
- Estado de cumplimiento (`compliant`, `noncompliant`, `unknown`...)
- Fabricante, modelo y número de serie
- Fecha de última sincronización y fecha de enrollment
- Tipo de agente de gestión y tipo de propiedad (corporativo / personal)

### Entra ID — Dispositivos registrados

Consulta el endpoint `/devices`. Recoge:

- Nombre del dispositivo y sistema operativo
- Tipo de unión al directorio (`trustType`): Híbrida (HAADJ), Entra puro (AADJ) o Registered
- Estado de cumplimiento e isManaged
- MDM App ID (para detectar si usa Intune, Office 365 Mobile, etc.)
- Fecha de registro y última actividad

### Directiva por Defecto

Consulta el estado de la **Default Device Compliance Policy** a través de un dispositivo de muestra. Esta directiva define el comportamiento para dispositivos sin ninguna directiva de cumplimiento asignada y tiene tres indicadores clave:

| Indicador | Qué significa |
|---|---|
| Has a compliance policy assigned | Dispositivos que no tienen ninguna directiva asignada |
| Is active (remain contact) | Dispositivos que han perdido contacto con Intune |
| Enrolled user exists | Dispositivos sin usuario de enrollment válido |

---

## El dashboard HTML

El fichero generado tiene cuatro pestañas:

### 🖥️ Intune

Vista principal del parque de dispositivos. Incluye:

- KPIs por plataforma (Windows, Android, iOS, macOS) con contador total y porcentaje de cumplimiento
- Donut charts de cumplimiento por plataforma
- Panel de propiedad de dispositivos (Corporativo vs Personal BYOD)
- Detección de dispositivos obsoletos (builds de Windows desactualizadas comparadas con las actuales de Microsoft)
- Tabla interactiva con búsqueda y paginación para cada plataforma
- Detección de duplicados en Intune

<img width="1000" height=auto alt="image" src="https://github.com/user-attachments/assets/264d1931-688f-415a-9feb-71c8b18dc02c" />

### 🔐 Entra ID

Vista del registro de dispositivos en el directorio. Incluye:

- Grid de estadísticas por tipo de unión (HAADJ, AADJ, Registered con MDM)
- Detección de anomalías:
  - **Huérfanos**: dispositivos sin MDM, sin propietario o con registro pendiente
  - **Office 365 Mobile**: dispositivos con MDM de Office 365 (usuario sin licencia Intune)
  - **Registered sin MDM**: dispositivos Workplace con actividad reciente pero sin gestión
  - **Corrección de identidad**: dispositivos que necesitan re-registro
- Donuts de distribución por plataforma y versión de SO
- Tabla interactiva de todos los dispositivos Entra con filtros

<img width="1000" height=auto alt="image" src="https://github.com/user-attachments/assets/6a729c32-df91-47cd-a11b-9ad6f1f5831c" />

### 📋 Reporte Ejecutivo

La sección pensada para compartir con dirección o con el cliente. Recoge en una sola vista:

- **Intune**: cumplimiento global, total de dispositivos, no conformes y desglose por plataforma
- **Entra ID**: totales por tipo de unión y dispositivos con MDM
- **Anomalías Entra ID**: huérfanos, Office 365 Mobile y corrección de identidad
- **Directiva por Defecto**: los tres indicadores de la Default Device Compliance Policy
- **Ownership**: distribución corporativo / personal / desconocido

Desde esta pestaña puedes:
- **Imprimir / PDF**: genera un PDF del reporte directamente desde el navegador
- **Exportar CSV**: exporta todos los dispositivos Intune a un fichero CSV
- **Copiar Resumen**: copia al portapapeles un resumen en texto plano con todos los KPIs, listo para pegar en un correo, Teams o en la wiki

<img width="1000" height=auto alt="image" src="https://github.com/user-attachments/assets/0e8aa14f-0751-4784-8177-dfe53a2324a8" />

### 📖 Leyendas

Explicación de los estados, badges y términos técnicos usados en el dashboard. Útil para compartir el informe con personas que no estén familiarizadas con la terminología de Intune y Entra ID.

<img width="1000" height=auto alt="image" src="https://github.com/user-attachments/assets/5a38881c-86bf-4346-82c2-b6d638217deb" />

---

## Seguridad y buenas prácticas

- El script **no almacena credenciales** en ningún fichero. El Client Secret se limpia de memoria (`$plainSecret = $null`) inmediatamente después de obtener el token.
- El HTML generado **no hace ninguna llamada externa** en tiempo de ejecución. Todos los datos están embebidos en el fichero como JSON.
- Se recomienda usar un App Registration **dedicado para auditorías** con los permisos mínimos necesarios y rotar el Client Secret periódicamente.
- El fichero HTML generado puede contener información sensible del tenant. Trátalo con la misma confidencialidad que cualquier otro informe de seguridad.

---

## Limitaciones conocidas

- El script requiere conectividad a `login.microsoftonline.com` y `graph.microsoft.com`.
- Los builds de Windows se obtienen en tiempo de ejecución desde las páginas de soporte de Microsoft. Si no hay conectividad, se usa un fallback hardcodeado con las últimas builds conocidas.
- El tiempo de ejecución varía según el tamaño del tenant. Tenants con miles de dispositivos pueden tardar varios minutos.

---

## Versión y autoría

| Campo | Valor |
|---|---|
| Versión | 1.0.0 |
| Última actualización | Abril 2026 |
| Autor | Ismael Morilla Orellana |
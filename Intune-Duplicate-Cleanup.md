# 👯 Limpieza de Duplicados en Intune

Esta herramienta especializada sanea el inventario de Microsoft Intune eliminando registros redundantes que comparten el mismo **número de serie**, garantizando que las directivas y aplicaciones se reporten sobre el objeto correcto.

## 📖 Descripción del proceso

A diferencia de una limpieza por inactividad, este script realiza un análisis profundo de hardware:

1. **Identificación**: Agrupa dispositivos con el mismo identificador de serie.
2. **Comparación**: Evalúa la propiedad `lastSyncDateTime` de cada registro.
3. **Selección**: Determina el "Registro Maestro" (más reciente) y los "Registros Obsoletos".
4. **Confirmación**: Presenta una comparativa visual y solicita aprobación antes de eliminar.

![Comparativa de Duplicados](https://github.com/user-attachments/assets/8dccd782-325d-4fde-aad2-565daa20f046)

## 🔐 Requisitos de seguridad

### Permisos de Microsoft Graph
El Service Principal (App Registration) debe tener asignado el siguiente permiso de tipo **Aplicación**:

| API | Permiso | Motivo |
| :--- | :--- | :--- |
| **Microsoft Graph** | `DeviceManagementManagedDevices.ReadWrite.All` | Necesario para listar y ejecutar el método `DELETE` sobre dispositivos gestionados. |

> [!NOTE]
> Se requiere **consentimiento del administrador** para activar este permiso en el tenant.

## 🛠️ Parámetros de ejecución

Al iniciar el script, se solicitarán de forma interactiva los siguientes datos mediante un prompt seguro:

* **Tenant ID**: El ID del directorio de Azure.
* **Application ID**: El ID del cliente de la App Registration.
* **Client Secret**: El secreto de la aplicación (entrada protegida como *SecureString*).

![Entrada de Credenciales](https://github.com/user-attachments/assets/9014530f-4c55-4fab-88c6-4495c7940d1b)

## 🚀 Ejemplo de uso

Para lanzar la herramienta, navega hasta la carpeta del script y ejecútalo en una sesión de PowerShell:

```powershell
./Intune_Duplicate_Cleanup.ps1
```

[⬅️ Volver a Workflows](⚙️-Workflows-&-Automatizaciones)
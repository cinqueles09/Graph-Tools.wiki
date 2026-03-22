# 👯 Limpieza de duplicados en Intune
Esta herramienta especializada se encarga de sanear el inventario de Microsoft Intune eliminando registros redundantes que comparten el mismo **número de serie**, garantizando que las directivas y aplicaciones se reporten sobre el objeto correcto.

## 📖 Descripción del Proceso

A diferencia de una limpieza por inactividad, este script realiza un análisis profundo de hardware:
1. **Identificación**: Agrupa dispositivos con el mismo identificador de serie.
2. **Comparación**: Evalúa la propiedad `lastSyncDateTime` de cada registro.
3. **Selección**: Determina cuál es el "registro maestro" (el más reciente) y cuáles son los "registros obsoletos".
4. **Confirmación**: Presenta una comparativa visual y solicita aprobación antes de eliminar.

<img width="549" height="662" alt="image" src="https://github.com/user-attachments/assets/8dccd782-325d-4fde-aad2-565daa20f046" />


## 🔐 Requisitos de Seguridad

### Permisos de Microsoft Graph
El Service Principal (App Registration) debe tener asignado el siguiente permiso de tipo **Aplicación**:

| API | Permiso | Motivo |
| :--- | :--- | :--- |
| **Microsoft Graph** | `DeviceManagementManagedDevices.ReadWrite.All` | Necesario para listar y ejecutar el método `DELETE` sobre dispositivos gestionados. |

> [!NOTE]
> Se requiere **consentimiento del administrador** para activar este permiso en el tenant.

---

## 🛠️ Parámetros de Ejecución

Al ejecutar el script, se solicitarán de forma interactiva los siguientes datos:

* **Tenant ID**: El ID del directorio de Azure.
* **Application ID**: El ID del cliente de la App Registration.
* **Client Secret**: El secreto de la aplicación (entrada protegida).

<img width="659" height="330" alt="image" src="https://github.com/user-attachments/assets/9014530f-4c55-4fab-88c6-4495c7940d1b" />


---

## 🚀 Ejemplo de Uso

### Paso 1: Ejecución del script
```powershell
./Intune_Duplicate_Cleanup.ps1
```

[⬅️ Volver a Workflows](⚙️-Workflows-&-Automatizaciones)
# 📇 Sincronización automática de contactos en dispositivos móviles

Este sistema permite crear y distribuir contactos corporativos directamente en los dispositivos móviles de los usuarios sin intervención manual, utilizando servicios de Microsoft y automatización en la nube.


## 🧩 Componentes principales

### 🔐 App Registration (Azure AD)

Registro de aplicación en Azure Active Directory que permite la autenticación sin usuario interactivo.

**Contiene:**
- Client ID
- Secreto o certificado

**Permisos configurados (Application permissions):**
- `Contacts.ReadWrite`
- `Users.Read.All`

Los permisos son de tipo **aplicación**, lo que permite operar sin contexto de usuario (flujo *client credentials*).

---

### ⚙️ Azure Automation / Runbook

Servicio encargado de ejecutar el proceso de sincronización.

**Funciones:**
- Se autentica contra Azure AD mediante **OAuth2** usando las credenciales de la App Registration.
- Ejecuta un script automatizado que:
  - Filtra los datos de contactos.
  - Prepara el listado a sincronizar.
- Se ejecuta de forma periódica mediante un **Scheduler**.

---

### 🌐 Microsoft Graph API

API utilizada para interactuar con los datos de Microsoft 365.

**Operación principal:**
```
POST /users/{id}/contacts
```

- El runbook crea cada contacto directamente en el buzón del usuario destino.
- La operación se realiza individualmente por cada usuario.

---

### 📬 Exchange Online

Servicio donde se almacenan los contactos.

- Los contactos creados mediante Graph se guardan en:
  - La libreta personal del buzón del usuario.
- No requiere interacción del usuario final.

---

### 📱 Microsoft Intune

Gestiona la configuración en los dispositivos móviles.

**Configuración:**
- Se aplica una política de configuración de cuenta de Exchange.
- Se asigna a un grupo de dispositivos inscritos.

**Comportamiento:**
- Obliga a Outlook a sincronizar los contactos del buzón automáticamente.

**Resultado:**
- Los contactos aparecen en el teléfono del usuario sin intervención manual.

---

## 🔄 Flujo completo


<img width="842" height="841" alt="arquitectura_contactos_intune drawio" src="https://github.com/user-attachments/assets/f559cbce-9d58-4739-b40c-b1b5b2cbabdf" />

## ✅ Ventajas

- Automatización completa (sin intervención del usuario).
- Gestión centralizada de contactos.
- Compatible con políticas de seguridad corporativas.
- Escalable para grandes organizaciones.
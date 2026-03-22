<img width="820" height="350" alt="Gemini_Generated_Image_dr26u8dr26u8dr26" src="https://github.com/user-attachments/assets/ed1dfdaf-9d85-45cd-a042-822f5d633969" />

# 🛠️ Welcome to Graph-tools Wiki

Bienvenido a la documentación oficial de **Graph-tools**. Este repositorio nace con la misión de centralizar scripts, utilidades y automatizaciones que interactúan con **Microsoft Graph API** para hacernos la vida más fácil.

---

## 🚀 Inicio Rápido

Antes de ejecutar cualquier herramienta, asegúrate de cumplir con los requisitos básicos:

1.  **Registro de Aplicación:** Tener un *App Registration* en Azure/Entra ID con los permisos necesarios.
2.  **Módulos:** Dependiendo del script, asegúrate de tener instalado el SDK correspondiente:
    * `Microsoft.Graph` (PowerShell)
3.  **Autenticación:** Configura tus variables de entorno para `TenantId`, `ClientId`,`ClientSecret`.

---

## 📂 Categorías de Herramientas

Explora las herramientas disponibles según su ámbito de aplicación:

| Categoría | Descripción | Enlace |
| :--- | :--- | :--- |
| **Identity & Users** | Gestión de usuarios, licencias y grupos dinámicos. | [[Users-Guide]] |
| **Security & Compliance** | Auditoría de logs, alertas de seguridad y políticas. | [[Security-Tools]] |
| **Reports & Analytics** | Extracción de datos de uso y reportes personalizados. | [[📊 Reporting & Auditoría]] |
| **Automation Flow** | Scripts para procesos programados y automatizados. | [[⚙️ Workflows & Automatizaciones]] |

---

## 🛠️ Cómo Contribuir

Si has creado una herramienta nueva y quieres integrarla:
1. Crea una carpeta dentro del repo con el nombre de la herramienta.
2. Incluye un archivo `README.md` específico para esa herramienta.
3. Actualiza esta Wiki añadiendo el enlace en la categoría correspondiente.

---

## 📖 Recursos Útiles
* [Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer) - Para probar consultas en vivo.
* [Documentación Oficial de MS Graph](https://learn.microsoft.com/en-us/graph/) - La biblia de la API.
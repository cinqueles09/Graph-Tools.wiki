# Contact Lookup

<img width="200" height="200" alt="locate-Contact" src="https://github.com/user-attachments/assets/21b5fd8d-9cde-4500-8627-ce003488412d" />

Aplicación de escritorio para Windows que localiza los contactos personales de un usuario de Microsoft 365 mediante **Microsoft Graph**.

La aplicación usa autenticación de aplicación (*client credentials*) con Microsoft Entra ID. Permite buscar un contacto por dirección de correo y presenta su información en una vista clara de dos columnas.

## Características

- Autenticación con Tenant ID, Client ID y Client Secret.
- Consulta de contactos personales de un usuario de Microsoft 365.
- Búsqueda exacta por correo electrónico.
- Visualización de nombre, empresa, departamento, puesto, teléfonos, fechas e identificador del contacto.
- Interfaz WinForms redimensionable que se abre maximizada.

## Requisitos

- Windows.
- [.NET SDK 10.0](https://dotnet.microsoft.com/download/dotnet/10.0) o una versión compatible con `net10.0-windows`.
- Un tenant de Microsoft Entra ID con Exchange Online / Microsoft 365.
- Una aplicación registrada en Microsoft Entra ID.

## Configuración en Microsoft Entra ID

1. En el [centro de administración de Microsoft Entra](https://entra.microsoft.com/), crea o selecciona un registro de aplicación.
2. En **API permissions**, añade el permiso de aplicación de Microsoft Graph **`Contacts.Read`**.
3. Concede el consentimiento de administrador para el tenant.
4. En **Certificates & secrets**, crea un secreto de cliente y guarda su valor de inmediato.
5. Copia los siguientes valores del registro de la aplicación:

   - **Tenant ID**: identificador del directorio.
   - **Client ID**: identificador de la aplicación.
   - **Client Secret**: valor del secreto creado.

`Contacts.Read` permite a una aplicación leer los contactos de todos los buzones sin un usuario conectado; por ello requiere consentimiento de administrador. Consulta la documentación de [permisos de Microsoft Graph](https://learn.microsoft.com/graph/permissions-reference#contactsread) y la [API para enumerar contactos](https://learn.microsoft.com/graph/api/user-list-contacts?view=graph-rest-1.0).

## Uso

1. Abre la aplicación e introduce el Tenant ID, Client ID y Client Secret.
2. Pulsa **Conectar**. Cuando la autenticación sea válida, aparecerá el estado **Sesión activa**.
3. Escribe el correo del usuario propietario del contacto en **Usuario**.
4. Escribe el correo del contacto que deseas localizar en **Contacto**.
5. Pulsa **Buscar contacto**.

La consulta realizada equivale a buscar en los contactos del usuario indicado mediante el filtro:

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/a62440da-cae9-4664-9691-11bbfdd9117c" />


## Seguridad

- No subas nunca un Client Secret al repositorio, a capturas de pantalla ni a un sistema de tickets.
- Revoca y reemplaza cualquier secreto que se haya expuesto.
- Usa únicamente el permiso mínimo necesario: esta aplicación solo necesita lectura, por lo que no requiere `Contacts.ReadWrite`.
- Valora restringir el acceso de la aplicación a buzones concretos mediante las políticas de acceso de aplicaciones de Exchange Online.

## Tecnologías

- C# / .NET 10
- Windows Forms
- [Azure.Identity](https://www.nuget.org/packages/Azure.Identity)
- [Microsoft.Graph](https://www.nuget.org/packages/Microsoft.Graph)

## Licencia

Añade aquí la licencia que corresponda a tu proyecto, por ejemplo MIT.

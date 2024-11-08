# Bienvenido a Vanner

### Especificaciones Mínimas para Ejecutar el Programa en un Dispositivo Móvil:

-Sistema Operativo: Android 8.0 (Oreo) o superior

-Memoria RAM: 2 GB o más

-Espacio de almacenamiento disponible: 100 MB

-Conexión a Internet: Necesaria para el registro, inicio de sesión y sincronización de datos (Firebase)

-Resolución de pantalla mínima: 720 x 1280 píxeles

-Procesador: 1.4 GHz Quad-Core o superior


## 1. Introducción
TinderEmpleosApp es una aplicación diseñada para conectar empleadores y empleados de forma rápida y eficiente. Los usuarios pueden registrarse, iniciar sesión, crear perfiles, y explorar oportunidades de empleo y perfiles de empresas.

## 2. Pantalla de Inicio de Sesión
Ruta: LoginActivity - activity_login.xml
Descripción: Al iniciar la aplicación, el usuario encontrará la pantalla de inicio de sesión. Aquí debe ingresar sus credenciales (correo y contraseña) para acceder a su cuenta. Si no tiene una cuenta, puede registrarse desde esta pantalla.
Opciones:
Iniciar sesión: Ingresa al sistema con credenciales válidas.
Registrar cuenta: Redirige al formulario de registro.
## 3. Registro de Usuarios
Ruta: RegistrarFormActivity - activity_registrer_form.xml
Descripción: Esta pantalla permite a nuevos usuarios crear una cuenta proporcionando la información requerida (nombre, correo electrónico, contraseña, etc.).
Opciones:
Registrar: Completa el proceso y redirige al perfil o a la pantalla principal.
## 4. Pantalla Principal
Ruta: MainActivity - activity_main.xml
Descripción: La pantalla principal de la aplicación ofrece opciones para navegar entre diferentes secciones, como búsqueda de empleo y perfiles de empresas o usuarios.
## 5. Perfil de Usuario
Ruta: UserProfileActivity - activity_user_profile.xml
Descripción: Muestra la información personal del usuario (nombre, ocupación, foto de perfil, etc.) que puede ver y editar. Este perfil es visible para empleadores y muestra las habilidades y experiencia del usuario.
Opciones:
Editar perfil: Permite modificar la información de usuario.
## 6. Perfil de Empresa
Ruta: CompanyProfileActivity y CompanyInfoActivity - activity_company_profile.xml, activity_company_info_profile.xml
Descripción: Estas pantallas muestran el perfil de una empresa con información relevante (nombre, ubicación, descripción, vacantes abiertas, etc.). Es una vista para empleados y permite a los empleadores gestionar su perfil.
Opciones:
Editar perfil de empresa: Solo para empleadores, les permite actualizar su información.
## 7. Administración de Perfiles
Ruta: AdminProfileActivity, AdminCreateAdminActivity - activity_admin_profile.xml, activity_admin_create_admin.xml
Descripción: La funcionalidad administrativa permite a los administradores gestionar cuentas, crear otros perfiles administrativos, y supervisar el contenido de la aplicación.
Opciones:
Crear nuevo administrador: Redirige a un formulario para registrar un nuevo administrador.
Editar perfil de administrador: Modifica los datos del administrador.
## 8. Visualización de Listados
Ruta: UserListActivity - activity_user_list.xml
Descripción: Una lista de usuarios o empresas disponibles, dependiendo de si se trata de una búsqueda de empleo o de reclutamiento.
Opciones:
Ver perfil: Permite ver detalles de los perfiles listados.
## 9. Otras Funcionalidades
Notificaciones: La aplicación puede mostrar notificaciones para informar sobre solicitudes de empleo, mensajes, y otras actividades relevantes.
Configuración: Los usuarios pueden acceder a la configuración para ajustar preferencias y cerrar sesión.
## 10. Cierre de Sesión
Opción: Desde cualquier pantalla principal o de perfil, los usuarios pueden cerrar sesión y regresar a la pantalla de inicio de sesión para finalizar la sesión de forma segura.

------------------------------------------------------

![image](https://github.com/user-attachments/assets/8dd419dc-72ee-4cae-8613-8cb9d8c31fe0)



![image](https://github.com/user-attachments/assets/bbfb554e-fc04-43de-9255-a6be31587b62)



![image](https://github.com/user-attachments/assets/c50c277d-3950-4706-89aa-bf33faca3e09)



![image](https://github.com/user-attachments/assets/0ebbf752-465a-4ebb-87c0-0cbcd5850cc5)




![image](https://github.com/user-attachments/assets/4e0bd33c-1520-4749-93ec-c0cc9710b96f)




![image](https://github.com/user-attachments/assets/debe91ee-e62b-449c-be55-1489cf0b405b)



![image](https://github.com/user-attachments/assets/03876fb9-249e-4138-95f3-62a935d5aa34)


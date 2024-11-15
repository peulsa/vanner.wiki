# **Manual de Usuario - Sistema de Gestión de Usuarios, Empresas y Administradores**  
### **Versión: 1.7 | Fecha: 07/11/2024**  

---

## **1. Objetivo del Programa**  
El sistema busca facilitar la interacción entre empresas y usuarios mediante un proceso eficiente de registro, postulación a trabajos y gestión administrativa. Permite a los usuarios encontrar oportunidades laborales, a las empresas gestionar postulaciones y a los administradores supervisar y organizar la información.

---

## **2. Especificaciones Mínimas**  
- **Dispositivo**: Smartphone con sistema operativo Android.  
- **Versión de Android**: 7.0 (Nougat) o superior.  
- **Resolución de Pantalla**: 720 x 1280 píxeles o superior.  
- **Conexión a Internet**: Requerida para la sincronización de datos con Firebase.  
- **Espacio de Almacenamiento**: Al menos 100 MB libres.  

---

## **3. Opciones del Sistema**  

### **Pantalla de Inicio**  
1. **Registro**:  
   - Selecciona si deseas registrarte como **usuario** o **empresa** mediante un *radio button*.  
   - Ingresa tu correo y clave. Según tu selección:  
     - **Usuario**: Se redirige a una pantalla para completar el perfil con datos personales importantes como nombre, edad y "Sobre mí".  
     - **Empresa**: Se redirige a una pantalla para completar la información de la empresa como nombre, dirección y descripción de la actividad empresarial.  
2. **Login**:  
   - Ingresa las credenciales registradas previamente para acceder a tu perfil correspondiente (usuario, empresa o administrador).  
   - El sistema valida las credenciales utilizando Firebase.  

### **Funciones Principales**  

#### **Para Usuarios**  
- Completar el perfil con información personal.  
- Explorar oportunidades laborales publicadas por empresas.  
- Postular a trabajos directamente desde la aplicación.  
- Visualizar el estado de las postulaciones (aceptado/rechazado).  

#### **Para Empresas**  
- Completar el perfil con información comercial.  
- Crear oportunidades laborales especificando título, salario e interesados.  
- Visualizar postulantes a sus ofertas de trabajo.  
- Aceptar o rechazar postulaciones directamente desde la aplicación.  

#### **Para Administradores**  
- Gestionar usuarios y empresas mediante funciones CRUD (crear, leer, actualizar y eliminar).  
- Visualizar listas de usuarios y empresas registrados.  
- Crear nuevos administradores desde la interfaz correspondiente.  

---

## **4. Secuencia de Pantallas**  

1. **Inicio de Sesión o Registro**: Elige entre registrarte o iniciar sesión.  
2. **Vista de Registro**:  
   - Selecciona el tipo de cuenta: usuario o empresa.  
   - Completa los datos iniciales (correo y contraseña).  
   - Según el tipo seleccionado, redirige a la pantalla correspondiente para completar el perfil.  
3. **Vista de Perfil**:  
   - **Usuario**: Muestra información personal y permite gestionar postulaciones.  
   - **Empresa**: Muestra información comercial y permite gestionar trabajos publicados.  
   - **Administrador**: Permite visualizar listas de usuarios y empresas y realizar funciones CRUD.  
4. **Vista de Postulaciones**:  
   - **Para usuarios**: Visualiza los trabajos postulados y su estado.  
   - **Para empresas**: Gestiona postulaciones aceptando o rechazando trabajadores.  

---

## **5. Pasos para Utilizar el Sistema**  

### **Registro**  
1. Abre la aplicación y selecciona "Registrarse".  
2. Elige si eres **Usuario** o **Empresa**.  
3. Completa tu correo y contraseña.  
4. Llena los datos adicionales en la pantalla correspondiente y guarda los cambios.  

### **Inicio de Sesión**  
1. Abre la aplicación y selecciona "Iniciar Sesión".  
2. Ingresa tu correo y contraseña registrados.  
3. Accede a tu perfil.  

### **Gestión de Postulaciones y Trabajos**  
- **Usuario**: Navega por las ofertas laborales, selecciona un trabajo y postúlate.  
- **Empresa**: Publica una vacante desde tu perfil y revisa las postulaciones recibidas.  

---

## **6. Capturas de Pantalla**  
*(Insertar pantallazos de cada vista: inicio, registro, perfiles, y gestión de postulaciones/trabajos)*  

---

## **7. Consideraciones Finales**  
- **Privacidad**: La información se almacena de forma segura en Firebase.  
- **Soporte Técnico**: En caso de problemas, contacta al equipo de desarrollo.  

--- 

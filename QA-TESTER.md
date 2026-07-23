# INFORMES DE QA Tester

## Evaluación #1

Fecha: 21 de octubre del 2024
Versión probada: 0.4
Plataforma: Android

### Resumen:
La aplicación presenta una interfaz amigable, pero existen problemas críticos relacionados con la
funcionalidad de los botones y errores en validación de campos. Las siguientes recomendaciones
buscan mejorar la usabilidad y experiencia de usuario (UX).

### 1. Problemas Detectados
![image](https://github.com/user-attachments/assets/d71939d0-ee01-4d29-992d-fadac7c0cfe2)

### 2. Mejora de Diseño
- Paleta de colores: Los colores oscuros funcionan bien, pero podrían añadirse más opciones de
personalización de temas.
- Botones: El diseño de los botones es claro, pero necesitan más efectos visuales al ser
presionados para dar feedback.
- **Detalles más extensos sobre la estética:**
1. **Contraste de colores**: El contraste entre el fondo oscuro y los botones verdes es bueno desde
el punto de vista de accesibilidad, pero puede sentirse monótono después de un tiempo de uso
prolongado. Incorporar una variedad de colores secundarios, como azules, morados o tonos más
claros, ayudaría a romper la monotonía y hacer más atractiva la interfaz. Los botones que
representan acciones críticas deberían destacarse aún más, por ejemplo, usando colores
complementarios o sutiles degradados.
2. **Tipografía y legibilidad**: La tipografía es legible, pero el uso de un solo peso tipográfico puede
ser limitante. Se podría mejorar utilizando diferentes pesos de la misma fuente o fuentes
adicionales para dar más jerarquía visual. Los títulos podrían tener un tamaño mayor o incluso un
color diferente para guiar mejor al usuario.
3. **Iconografía y retroalimentación**: Aunque la app sigue un diseño minimalista, una mejora
significativa sería el uso de iconografía. Añadir íconos en los botones principales (por ejemplo, el
botón de enviar podría tener un ícono de avión de papel) puede hacer la interfaz más intuitiva y
visualmente atractiva. Además, los botones podrían ofrecer una retroalimentación visual y/o táctil
más clara cuando son presionados, como cambios de color, animaciones rápidas o efectos de
sombra.
4. **Retroalimentación interactiva**: En su estado actual, no parece haber cambios visibles cuando
se interactúa con los botones. Aumentar la retroalimentación de la interfaz mediante efectos
visuales como hover, cambio de color o animaciones breves al presionar un botón mejora la
experiencia de usuario. Por ejemplo, cambiar el tono de los botones o agregar una pequeña
animación podría dar la sensación de que la app es más dinámica y receptiva.
5. **Pantallas de carga y transiciones**: Otro aspecto que podría mejorar la experiencia es la
adición de transiciones fluidas entre pantallas y animaciones de carga. Una transición suave entre
pantallas o el uso de microinteracciones al completar tareas brindaría una experiencia más fluida.
Estos detalles sutiles hacen que una aplicación se sienta más refinada y profesional.

### 3. Recomendaciones Generales
- Implementar validación en tiempo real para campos de entrada de datos.
- Solucionar problemas de funcionalidad de los botones críticos.
- Agregar barra de progreso para mejorar la experiencia de registro.
- Mejorar la retroalimentación visual de los botones para mayor interactividad.

### Conclusión:
La aplicación está en una etapa avanzada de desarrollo, pero requiere atención inmediata en la
funcionalidad de los botones 'Enviar' y 'Volver'. Además, se sugiere mejorar la validación de
campos para evitar errores tipográficos que afecten la experiencia del usuario. Una revisión más
profunda de la estética, enfocada en colores, tipografía y retroalimentación visual, ayudaría a
mejorar considerablemente la experiencia general, haciéndola más atractiva e interactiva.


------------------------------------------------------------------------------------------------

## Evaluación #2

Fecha: 25 de octubre del 2024 
Versión probada: 0.8
Plataforma: Android 

## Introducción: 
Este informe detalla las pruebas funcionales realizadas en la aplicación 'Tinder de Empleos'. El 
objetivo es evaluar la validez de las entradas en los formularios, verificar el correcto funcionamiento 
de los botones, y asegurar que los datos ingresados por los usuarios cumplan con los estándares 
requeridos para evitar errores de ingreso o posibles problemas de usabilidad. 

## 1. Plan de Pruebas: 
El objetivo principal de las pruebas realizadas en la aplicación 'Tinder de Empleos' fue verificar la 
funcionalidad básica de los componentes clave, asegurar la calidad de los datos ingresados por los 
usuarios y comprobar la robustez de las validaciones implementadas. Estas pruebas incluyeron tanto 
pruebas positivas (casos en los que se ingresaron datos válidos y correctos) como pruebas negativas 
(casos en los que se ingresaron datos incorrectos o no válidos) para evaluar la reacción de la 
aplicación ante diferentes escenarios. 
### 1.1. Componentes probados: 
Se realizaron pruebas exhaustivas en los siguientes módulos críticos de la aplicación: 
• Formularios de registro para empleadores, trabajadores y administradores: Estos 
formularios son el primer punto de contacto del usuario con la aplicación, y su correcta 
implementación es esencial para garantizar una experiencia fluida desde el inicio. Se verificaron 
los campos obligatorios, la validación de formatos y las restricciones de datos en cada uno de los 
roles (empleadores, trabajadores y administradores).
 • Campos obligatorios y validación de datos: Se evaluaron las validaciones en campos 
obligatorios como nombres, correos electrónicos, contraseñas y números de identificación (RUT). 
La ausencia de validación o la validación inadecuada en estos campos puede generar entradas 
incorrectas que comprometan la integridad de los datos en la base de datos. 
• Navegación: Se probó la funcionalidad de los botones 'Enviar' y 'Volver' en los formularios, para 
asegurar que la navegación entre pantallas fuera coherente y sin errores. 

### 1.2. Pruebas funcionales realizadas: 
Las pruebas funcionales incluyeron diferentes escenarios en los que se utilizaron datos válidos e 
inválidos para evaluar el comportamiento de la aplicación. A continuación, se describen las 
principales pruebas realizadas: 
• Validación de correos electrónicos: 
 Durante las pruebas, se ingresó un correo electrónico con formato válido (ejemplo: 
"usuario@dominio.com") para verificar si el sistema aceptaba correctamente el dato. El 
formulario procesó el ingreso sin inconvenientes, confirmando que la aplicación permite 
el registro de correos electrónicos con el símbolo "@" incluido en la estructura. 

 Sin embargo, al realizar pruebas adicionales, se encontró que la validación actual solo 
verifica la presencia del carácter "@", sin restringir otros aspectos clave del formato del 
correo electrónico. Esto significa que la aplicación permite registros con dominios o 
servicios incompletos o inusuales, como "usuario@p.co" o "usuario@gmai.co", los cuales 
no suelen ser correos válidos en contextos profesionales. Este tipo de entradas se 
aceptan tanto en el registro de empresas como en el de empleados, lo cual compromete 
la calidad de los datos ingresados. 

 Recomendación: Es importante implementar una validación más robusta para el campo 
de correo electrónico, que además de verificar el símbolo "@", compruebe la estructura 
completa del dominio, incluyendo una longitud mínima en el dominio y el uso de dominios 
de nivel superior (TLD) comunes y reconocidos, como ".com", ".org" o ".net". Esta mejora 
fortalecería la precisión de los datos y reduciría la probabilidad de errores en la 
comunicación y en el uso de las funciones que dependen de un correo electrónico válido. 

• Inicio de sesión restringido: Se realizaron pruebas para confirmar que solo los usuarios 
previamente registrados (ya sea como empresa o trabajador) pudieran acceder al sistema. Para 
ello: 
 Primero, se intentó iniciar sesión con un usuario registrado exitosamente en la base de 
datos. El sistema permitió el acceso sin inconvenientes, lo que confirma que los usuarios 
previamente registrados pueden iniciar sesión correctamente. 
 Luego, se intentó ingresar con un correo electrónico que no estaba registrado en el sistema que contenía un error similar al que se usó en las pruebas de validación de correos. El sistema impidió el acceso, indicando que el correo o la contraseña no coincidían con los registros existentes. Esto demuestra que el sistema no permite el acceso a usuarios no registrados, incluso si el correo electrónico es similar a uno existente. 
Esta validación es crucial para prevenir intentos de suplantación de identidad o errores en el inicio de sesión. 

### 1.3. Pruebas adicionales de validaciones de formularios: 
Además de las pruebas relacionadas con los correos electrónicos, se llevaron a cabo pruebas para 
verificar las validaciones de otros campos obligatorios: 
• Validación del RUT en formularios de administrador y empresas: Se ingresaron RUTs válidos 
y no válidos para verificar si el sistema aceptaba entradas incorrectas. En las pruebas se detectó 
que el formulario de administrador no validaba correctamente el formato del RUT, lo que permitía 
el ingreso de números como '15', que no son un RUT válido en Chile. Esta deficiencia es crítica, 
ya que un RUT inválido afecta la autenticidad de los datos y la capacidad de rastreo de usuarios. 
• Restricciones en campos de texto (nombre y puesto): Se probaron restricciones de longitud 
mínima en los campos de texto en los formularios de registro, con énfasis en los campos 'nombre' 
y 'puesto'. Los formularios permitieron el ingreso de datos demasiado cortos, como nombres de 
un solo carácter o puestos no descriptivos, lo que afecta negativamente la calidad de los datos. 
Se recomendó establecer una longitud mínima de caracteres para garantizar que los usuarios 
ingresen datos completos y válidos. 

### 1.4. Justificación técnica de las pruebas: 
El enfoque de las pruebas funcionales y de validación se basó en asegurar que la aplicación 'Tinder 
de Empleos' cumpliera con los estándares básicos de seguridad, integridad de datos y experiencia 
de usuario. Las pruebas de correos electrónicos y RUT están diseñadas para evitar que se 
introduzcan datos incorrectos que podrían llevar a inconsistencias en la base de datos o 
vulnerabilidades en el sistema. 

• Validación de formato de correos electrónicos: La validación del correo electrónico mediante 
expresiones regulares es una práctica estándar en el desarrollo de aplicaciones web y móviles. 
Esta validación asegura que los correos ingresados cumplan con el formato requerido, lo que 
previene errores en la comunicación y la recuperación de contraseñas. Al rechazar correos 
similares pero inválidos, la aplicación se protege contra intentos de registro maliciosos o entradas 
incorrectas. 

• Inicio de sesión basado en registros previos: La implementación de un sistema que solo 
permite el acceso a usuarios previamente registrados es fundamental para garantizar la 
seguridad y privacidad de los datos. Este enfoque asegura que solo los usuarios con credenciales 
válidas puedan acceder a la plataforma, reduciendo el riesgo de accesos no autorizados o 
intentos de fraude. 

• Validación del RUT: La validación del RUT, mediante el uso de un algoritmo de dígito verificador, 
es esencial en cualquier aplicación que opere en Chile y maneje datos de identificación personal. 
Esta verificación previene el ingreso de RUTs falsos o incorrectos, mejorando la calidad y 
fiabilidad de los datos almacenados en la base de datos. 

## 2. Ejecución de Pruebas: 
Durante la ejecución de pruebas de la aplicación 'Tinder de Empleos', se llevaron a cabo validaciones 
exhaustivas en todos los formularios y campos de datos, incluyendo aquellos correspondientes a 
administradores, empresas y empleados. Estas pruebas no solo verificaron la funcionalidad básica y las 
validaciones de formato en cada campo, sino también la capacidad de la aplicación para navegar de 
manera fluida entre actividades, avanzando a la siguiente pantalla solo cuando los datos son correctos. 
Sin embargo, se observó que algunas validaciones, particularmente las de longitud mínima en ciertos 
campos, resultaron insuficientes para mantener la calidad de los datos capturados. 

### 2.1. Validación de campos en formularios de administrador, empresa y empleado: 
Se realizaron pruebas individuales para validar la funcionalidad y la integridad de cada campo en los 
formularios de registro. Estas pruebas se centraron en asegurar que los datos capturados fueran 
precisos, estuvieran en el formato adecuado, y que se evitaran entradas incorrectas o incompletas que 
pudieran comprometer la integridad de la base de datos. 

• Formulario de Administrador: 
 Campo de RUT: Este campo es esencial para la identificación de los administradores y su 
validación es crucial. Durante las pruebas, se verificó si el sistema aceptaba RUTs válidos 
y se rechazaban aquellos que no seguían el formato establecido. Sin embargo, se encontró 
que el campo permite ingresar valores numéricos que no cumplen con el formato estándar 
de Chile, aceptando entradas con pocos dígitos o sin dígito verificador, lo cual representa 
una vulnerabilidad en la gestión de datos. 

 Campos de nombre y puesto: Se probó la funcionalidad de longitud mínima en estos 
campos, descubriéndose que permiten el ingreso de un solo carácter, lo cual no es 
representativo de datos reales. Esto implica que los nombres y puestos pueden quedar 
incompletos, afectando la integridad de los registros. Se sugiere implementar una longitud 
mínima de 3 caracteres para el campo de nombre y de 5 caracteres para el campo de 
puesto, asegurando entradas completas y válidas. 

• Formulario de Empresa: 
 Campo de correo electrónico: Se ingresaron correos en diferentes formatos, validando si 
el sistema podía rechazar dominios inusuales o servicios incompletos. Actualmente, la 
validación permite cualquier estructura que contenga el símbolo "@", aceptando dominios 
de un solo carácter (ejemplo: "empresa@p.co") o servicios inexistentes, lo que afecta la 
autenticidad de los datos de contacto. 

 Campo de nombre de la empresa: La aplicación permite el ingreso de nombres 
extremadamente cortos, lo cual no es adecuado para un campo que debería representar 
un nombre de empresa. Se recomienda establecer un mínimo de caracteres para asegurar 
que se ingrese un nombre completo y representativo. 

• Formulario de Empleado: 
 Campo de nombre completo: Al igual que en los otros formularios, se probó si el sistema 
validaba la longitud de los nombres. Se encontró que es posible registrar un nombre de un 
solo carácter, lo cual es insuficiente y no cumple con el estándar esperado. Esto afecta el 
uso de datos personales para identificación y comunicación.
 
 Campo de correo electrónico: Al igual que en el formulario de empresa, el campo de correo 
electrónico solo verifica el símbolo "@", lo que permite registros con dominios incorrectos 
 incompletos, afectando la fiabilidad del contacto. 

### 2.2. Validación de los botones de navegación (‘Siguiente’): 
Además de verificar la validez de los datos en los formularios, se realizaron pruebas sobre los botones 
de navegación, en particular el botón ‘Siguiente’, que permite al usuario avanzar a la siguiente actividad o pantalla en el proceso de registro o ingreso de datos. Este botón fue testeado en cada formulario para 
confirmar que su funcionalidad estaba condicionada a la verificación de los datos. 

• Comportamiento Condicional del Botón ‘Siguiente’: 
 En cada formulario (administrador, empresa, empleado), se probó el botón ‘Siguiente’ 
ingresando datos válidos e inválidos para observar si el sistema permitía avanzar de 
acuerdo con la validación de los datos. 

 Actualmente, el botón ‘Siguiente’ permite avanzar únicamente cuando todos los campos 
obligatorios cumplen con las validaciones mínimas. No obstante, debido a las validaciones 
insuficientes en términos de longitud y formato en algunos campos, es posible que datos 
incompletos o no representativos, como nombres o puestos de un solo carácter, sean 
aceptados, permitiendo al usuario pasar a la siguiente pantalla con información deficiente. 

 Este comportamiento indica que, aunque el botón ‘Siguiente’ cumple con su función de 
permitir el avance solo en casos de validación exitosa, las validaciones actuales requieren 
refuerzo para asegurar que los datos ingresados sean completos y de calidad. Sin este 
ajuste, existe el riesgo de que datos irrelevantes o incompletos ingresen en el flujo de la 
aplicación, afectando la consistencia de la información. 

### 2.3. Justificación técnica de la validación de botones y campos: 
El diseño condicional del botón ‘Siguiente’ y la validación individual de los campos son elementos críticos 
para garantizar la integridad de los datos en una aplicación que depende de información precisa de sus 
usuarios. A continuación, se describen los beneficios y la lógica técnica detrás de estas validaciones: 

• Validación de campos obligatorios y formato: Cada campo fue probado para asegurar que el 
sistema aplicara las validaciones adecuadas en función de su tipo y formato. Estas validaciones 
evitan el ingreso de datos incorrectos o incompletos, lo cual es crucial para la autenticidad y el 
uso confiable de los datos en la aplicación. Sin embargo, el sistema actual requiere ajustes para 
asegurar que se cumplan estándares mínimos de longitud en campos críticos como nombre, 
puesto y nombre de empresa. 

• Botón ‘Siguiente’ condicionado a la validación exitosa de datos: Esta característica previene 
errores y entradas incompletas en el flujo de navegación de la aplicación. Al condicionar el botón 
‘Siguiente’ a la validación de todos los campos obligatorios, se asegura que los usuarios solo 
puedan avanzar cuando los datos son correctos. No obstante, la falta de verificación de longitud 
adecuada en algunos campos implica que los datos pueden ser insuficientes, afectando la calidad 
general de la información capturada. 

• Mensajes de error e indicación de correcciones: Cuando un campo no cumple con el formato o la 
longitud adecuada, el sistema despliega mensajes de error visibles que señalan los errores 
específicos, facilitando la corrección y mejorando la experiencia de usuario. Esto es 
especialmente importante en el caso de aplicaciones que manejan datos personales y de 
contacto, ya que errores en estos campos pueden afectar la funcionalidad y seguridad de la 
plataforma. 

Esta validación detallada de campos y navegación asegura un flujo de uso coherente en la aplicación, 
aunque se recomienda fortalecer la verificación de longitud para mejorar la calidad de los datos y evitar 
el ingreso de información incompleta. 

## 3. Validación de Correcciones: 
La validación de correcciones se centra en mejorar la integridad de los datos y la seguridad de la 
aplicación, atendiendo a los errores detectados durante las pruebas iniciales. A continuación, se detallan 
las correcciones y sus justificaciones, así como los efectos esperados en la calidad de los datos y la 
experiencia del usuario: 
### 3.1. Validación del RUT en el formulario de administrador: 
El RUT (Rol Único Tributario) es un identificador único en Chile que sigue un formato específico y 
requiere un dígito verificador. En las pruebas iniciales, se detectó que el formulario permite ingresar 
RUTs no válidos, como números de solo dos cifras o sin el dígito verificador. Este problema es crítico, 
ya que la falta de validación del RUT permite registros inválidos, lo cual no solo compromete la calidad 
de los datos, sino que también afecta el procesamiento y autenticación en el sistema. 

Corrección propuesta: Implementar una validación basada en el algoritmo estándar para verificar el 
dígito verificador del RUT, asegurando que cada número ingresado corresponda a un RUT válido. 
Adicionalmente, la interfaz debe mostrar un mensaje de error claro cuando se ingrese un RUT incorrecto, 
guiando al usuario sobre el formato requerido. 

Impacto esperado: Al asegurar que el RUT cumpla con el formato correcto, se fortalece la base de 
datos de usuarios, eliminando entradas incorrectas que podrían generar confusión o problemas en el 
uso de la aplicación. Además, esta validación aumenta la confiabilidad de la aplicación desde la 
perspectiva del usuario, ya que se sentirá seguro de que sus datos son tratados con seriedad y precisión. 

### 3.2. Longitud mínima en los campos de nombre y puesto: 
La longitud de los campos de texto, como el nombre y el puesto, es fundamental para garantizar que los 
datos sean significativos y reflejen información real. Durante las pruebas, se observó que estos campos 
permiten ingresar un solo carácter, lo cual es insuficiente para cumplir con el propósito de identificación 
y descripción de los usuarios y puestos. 

Corrección propuesta: Imponer una longitud mínima de caracteres (por ejemplo, 3 caracteres para 
nombres y 5 para el campo de puesto) y añadir una verificación que evite el uso de caracteres especiales 
que no son relevantes en estos campos. Esto permitirá una mayor coherencia en los datos, ya que un 
nombre de un solo carácter o un puesto indeterminado no tienen sentido en un contexto profesional.
 
Impacto esperado: Al implementar estas restricciones, se asegura que los datos sean más completos 
y realistas, lo que facilita tanto la identificación de usuarios en la aplicación como la generación de 
estadísticas internas o informes. Además, contribuye a una mejor experiencia para el usuario, evitando 
errores al momento de registro o ingreso de datos personales. 

### 3.3. Formato de correos electrónicos: 
El correo electrónico es un campo esencial para la comunicación y recuperación de contraseñas en la 
aplicación, por lo que su correcta validación es crucial. Durante la prueba, se encontró que el formulario 
permite dominios de un solo carácter (por ejemplo, 'p.com' o 'a.co'), lo cual no es común ni válido en un 
entorno profesional. 

Corrección propuesta: Reforzar la validación del campo de correo electrónico para que, además del 
símbolo '@', se exija un dominio de al menos dos caracteres y un dominio de nivel superior (TLD) de 
longitud mínima (por ejemplo, .com, .org). También se podría considerar una lista de TLDs válidos o una 
longitud mínima y máxima para el campo completo de correo, lo cual asegurará que el email sea realista 
y utilizable. 

Impacto esperado: La validación reforzada del correo electrónico aumenta la calidad y utilidad de la 
base de datos, asegurando que cada usuario registre un correo válido. Esto es especialmente importante 
para la comunicación con el usuario, ya que evita problemas de entrega de notificaciones, correos de 
verificación o recuperación de cuenta. Los usuarios percibirán también una mayor profesionalidad y 
seriedad en la aplicación al cumplir con estos estándares de validación. 

### 3.4. Otras validaciones recomendadas: 
Además de las validaciones específicas, se recomienda implementar un sistema de mensajes de error 
claro y visible para el usuario. Esto incluye resaltar los campos que requieren corrección y ofrecer 
sugerencias o formatos de ejemplo para guiar al usuario en el ingreso de datos correctos.
 
• Retroalimentación visual: Al mostrar un mensaje de error cuando el formato del RUT, la longitud 
de los nombres o el correo no cumplen con el estándar, se facilita la corrección inmediata de 
errores. Esta retroalimentación visual ayuda a minimizar la frustración del usuario y le permite 
completar el registro sin necesidad de intentos adicionales. 

• Revalidación automática: En la medida de lo posible, implementar una validación en tiempo real 
que informe al usuario de los errores a medida que ingresa sus datos. Esto no solo ahorra tiempo, 
sino que optimiza la experiencia del usuario y reduce las tasas de error. 

Impacto esperado: Una aplicación que ofrece retroalimentación clara y en tiempo real genera confianza 
y satisfacción en el usuario, ya que le permite corregir errores fácilmente y completar su registro de 
manera efectiva. Al implementar estas validaciones adicionales, se mejora significativamente la 
precisión de los datos y la percepción de calidad en el servicio.

![65ee2b82-d235-4d22-b037-b80d66401f94](https://github.com/user-attachments/assets/ab1ba788-bef9-4df2-af78-11ad6e59fe06)

## 5. Evaluación Estética:
 La aplicación presenta una estructura visual ordenada, pero tiene áreas de oportunidad para 
mejorar la experiencia visual y la interacción del usuario: 
- Uso del color: El esquema de color predominante es oscuro, lo cual, si bien es atractivo para 
algunos usuarios, podría no serlo para todos. Se sugiere incorporar una opción de modo claro o una 
selección de colores más amplia, que permita a los usuarios personalizar su experiencia. Esta 
personalización es importante para mejorar la comodidad y accesibilidad, adaptándose a preferencias 
personales y condiciones de uso variadas. 
- Tipografía y jerarquía visual: Aunque la tipografía actual es legible, la jerarquía visual entre 
títulos y campos de texto podría reforzarse. Aumentar el tamaño o peso de los títulos permite guiar 
mejor al usuario y mejorar la navegación. Esto es especialmente relevante en dispositivos móviles, 
donde el espacio es limitado y la claridad en los textos ayuda a una experiencia fluida. - 
Retroalimentación visual de los botones: Los botones en la aplicación presentan una 
retroalimentación limitada. La inclusión de efectos visuales, como cambios de color o pequeñas 
animaciones al presionarlos, puede brindar una sensación de respuesta instantánea, mejorando la 
confianza del usuario en la aplicación y reduciendo posibles confusiones. 
- Validaciones visuales de errores: La visibilidad de los errores en los campos de entrada es 
fundamental para una buena experiencia de usuario. Al destacarse en color o con mensajes claros, 
los errores se hacen más evidentes, ayudando al usuario a identificar rápidamente los campos que 
necesitan corrección. 
- Esta evaluación estética resalta elementos claves para hacer la aplicación no solo funcional, 
sino también intuitiva y atractiva. Las mejoras visuales recomendadas no solo incrementarán la 
usabilidad, sino que también podrán influir positivamente en la percepción y satisfacción del usuario. 
 
## Conclusión: 
En conclusión, la aplicación se encuentra en una fase avanzada de desarrollo, pero es necesario 
abordar problemas críticos en las validaciones de formularios. La ausencia de validaciones en el 
formato del RUT, la longitud mínima en los campos de texto y la validación de correos electrónicos 
representan puntos débiles que deben ser corregidos antes de avanzar a una fase de producción. 
Adicionalmente, se recomienda mejorar la retroalimentación visual de los botones y los errores de 
validación para que sean más visibles e intuitivos para los usuarios.


### Imágenes
A continuación, se adjuntan los pantallazos del programa obtenidos y revisados por el QA Tester durante las pruebas de funcionalidad y estética.

![a7b80507-4fb2-45b8-834f-21e65f920aae](https://github.com/user-attachments/assets/33a9cf4d-27cf-4c48-957f-72b8e391490a)
![fa9db700-2ba8-4fb3-98a8-07bf8432586e](https://github.com/user-attachments/assets/afe63fbb-9427-4f12-bc66-33595e0265ab)

![e1640239-6a06-406a-99fc-3ea70403ef62](https://github.com/user-attachments/assets/bee0917b-19e6-4209-bdc6-424d1ef9f2d0)
![ffdd8d38-7d15-42cd-bb78-01d968e8e8c7](https://github.com/user-attachments/assets/d5b757c0-6444-489a-bfec-837a097a9500)

![c2d8d2e6-356d-4c93-99ef-23a6ddb6db81](https://github.com/user-attachments/assets/ae121388-f940-4d73-a007-856433f9f2cf)
![203eed7f-54f2-4a34-9d14-b6e7fe660ffd](https://github.com/user-attachments/assets/01861c58-7d7a-4517-8e74-a8cc16e2d84a)

![9859bd85-744e-4b21-ac59-f22f46c25a8c](https://github.com/user-attachments/assets/a504ccc9-4c23-4307-9cb6-1b8ebce46769)
![20824197-a93f-4acc-af5d-0d1e0e5072eb](https://github.com/user-attachments/assets/70ba73a7-f776-438e-b959-91e2f580e34a)

![99004a66-6988-4215-8d6c-c2ea169a24ea](https://github.com/user-attachments/assets/cf5c096f-7e10-4809-85fe-3bb09fdc6040)
![2a2bc0f1-52ef-425c-9429-571951fd7185](https://github.com/user-attachments/assets/add1365a-4a82-4f7a-8d6e-fc3177e81028)


--------------------------------------------------------------------------------------------------------------------------

## Evaluación #3

Fecha: 08 de noviembre del 2024 
Versión probada: 0.10
Plataforma: Android 

## 1. Introducción
Este informe detalla las pruebas funcionales y de validación realizadas en la aplicación 'Tinder de Empleos' para asegurar que las actividades clave y las funcionalidades básicas operen correctamente. Se evaluaron las actividades de registro, formularios de empleador y trabajador, perfiles de usuario y empresa, y otras funcionalidades relevantes.

## 2. Resumen del Plan de Pruebas
El plan de pruebas incluyó la verificación de la funcionalidad de los botones, la validación de campos en el registro de usuarios y empresas, y la revisión de la integridad de la base de datos. También se evaluaron las validaciones en los formularios de registro y la funcionalidad de la vista de administrador.

## 3.-Tabla de Pruebas Realizadas, Errores y Soluciones Propuestas
![image](https://github.com/user-attachments/assets/78968890-e345-4bce-bd35-e5eb7a566676)

![item 3 2](https://github.com/user-attachments/assets/3fdf8838-b2f9-49cf-aad5-81bf18af5e2b)

## 4. Explicación Detallada de las Pruebas
Prueba 1: Validación de botones de registro

* Descripción: Se verificó que los botones de enviar, volver y los radio buttons en la pantalla de registro funcionaran correctamente. Al presionar el botón de envío, se mostró un mensaje de confirmación de registro exitoso.
Resultados: Los botones y la navegación funcionaron según lo esperado, proporcionando una experiencia de usuario adecuada.
Prueba 2: Registro de empleado y vista de perfil

* Descripción: Se registró un empleado usando credenciales de prueba y se comprobó que los datos ingresados se mostraran correctamente en la vista de perfil.
Resultados: Aunque la funcionalidad básica fue correcta, se detectó la falta de validaciones de longitud mínima en los campos de nombre, país y ciudad.
Recomendación: Implementar validaciones para mejorar la integridad de los datos.
Prueba 3: Validación de formato de correo electrónico

* Descripción: Se ingresó un correo con formato incorrecto y se verificó que la aplicación mostrara un mensaje de error.
Resultados: La validación funcionó, pero el mensaje estaba en inglés.
Recomendación: Traducir los mensajes de error al español.
Prueba 4: Comprobación de campos numéricos

* Descripción: Se probó que el teclado cambiara a numérico en campos como la edad.
Resultados: El teclado se cambiaba correctamente, pero se detectaron problemas de validación de longitud en otros campos.
Recomendación: Añadir validaciones más estrictas para evitar entradas incorrectas.

## Prueba 5: Registro de empresa con validación de campos
Descripción: Se probó el registro con un correo incorrecto y una clave corta.
Resultados: La validación de correo y clave funcionó, pero el sistema permitía enviar formularios con campos vacíos.
Recomendación: Implementar validaciones obligatorias en los campos.
Prueba 6: Creación de nuevos administradores

* Descripción: Se verificó la creación de administradores y se observaron validaciones de campos vacíos.
Resultados: Se permitieron entradas con datos mínimos no válidos.
Recomendación: Implementar validaciones de tipo de datos y longitud.
Prueba 7: Registro y acceso con credenciales de empleado

* Descripción: Se registraron credenciales y se comprobó el acceso.
Resultados: Funcionó correctamente, pero es necesaria una mayor seguridad en las credenciales.
Recomendación: Reforzar la seguridad del backend.
Prueba 8: Acceso al sistema como administrador

* Descripción: Se verificó el acceso y la creación de administradores.
Resultados: Se detectaron problemas en la validación de longitud mínima.
Recomendación: Agregar validaciones de longitud en el backend.

* Prueba 9: Validación de campos de registro con datos mínimos
Descripción: Se ingresaron datos mínimos y se verificó el envío.
Resultados: El sistema permitió el envío.
Recomendación: Añadir validaciones más estrictas.

* Prueba 10: Verificación de la base de datos tras registro
Descripción: Se comprobó que los datos se guardaran.
Resultados: Se permitió el almacenamiento de datos incompletos.
Recomendación: Mejorar las validaciones en el backend.

* Prueba 11: Validación de tipos de datos en la creación de administradores
Descripción: Se probaron entradas numéricas en campos de texto.
Resultados: Se permitió la entrada incorrecta.
Recomendación: Implementar restricciones de tipo de datos.

* Prueba 12: Búsqueda de usuarios en la vista de administrador
Descripción: Se probó la funcionalidad de búsqueda.
Resultados: Funcionó, pero con criterios de búsqueda mínimos.
Recomendación: Requerir un mínimo de caracteres.

## 5. Tabla de Responsabilidades para los Cambios
![item5](https://github.com/user-attachments/assets/cb37449e-0628-40b6-b373-01700fbabbdd)


## 6. Criterio Crítico de la Estética del Programa (Extenso)
El diseño de la aplicación es funcional y permite una navegación intuitiva entre las distintas vistas. Sin embargo, hay aspectos estéticos que pueden mejorarse para proporcionar una experiencia de usuario más atractiva y moderna:

###  Uniformidad Visual: La aplicación presenta inconsistencias en la elección de colores y tipografía que afectan la coherencia visual. Se recomienda usar una paleta de colores unificada y fuentes consistentes en todas las vistas para dar una identidad visual clara. Esto no solo mejorará la apariencia general, sino que también contribuirá a una experiencia de usuario más fluida.

### Feedback Visual: La falta de retroalimentación visual en los botones y campos de texto reduce la percepción de interactividad y dinamismo en la aplicación. Implementar efectos de hover, cambios de color y transiciones suaves al presionar botones mejoraría significativamente la experiencia del usuario, dando una sensación de mayor modernidad y profesionalidad.

### Distribución de los Elementos: Se observó que algunos formularios tienen una distribución que genera espacios vacíos excesivos o que hacen que la interfaz se sienta demasiado cargada. Reorganizar los elementos del layout para optimizar el uso del espacio y mejorar la distribución visual de los campos y botones es clave para la legibilidad y accesibilidad.

Accesibilidad: Actualmente, la aplicación no presenta características de accesibilidad evidentes, como contraste de colores adecuado o opciones de ajuste de texto. Para atraer a una audiencia más amplia y cumplir con estándares de accesibilidad, se recomienda implementar características como ajuste de tamaño de fuente, soporte para lectores de pantalla y opciones de alto contraste.

* Elementos Visuales Adicionales: La inclusión de íconos representativos y gráficos sutiles puede hacer que la interfaz sea más amigable y atractiva. Se recomienda el uso de iconografía y elementos gráficos que ayuden a guiar al usuario sin saturar la interfaz.

* Estilo de Diseño Moderno: Adaptar la aplicación a un enfoque más contemporáneo de diseño, como Material Design 3, ayudará a actualizar la apariencia y a mantener la relevancia de la aplicación en términos de expectativas de los usuarios actuales.

Conclusión: La aplicación presenta una estructura funcional adecuada, pero mejorar la estética visual y la accesibilidad permitirá que la experiencia de usuario sea más profesional y satisfactoria. Se recomienda un rediseño enfocado en la uniformidad, retroalimentación visual, y la inclusión de características de accesibilidad para aumentar el valor y la usabilidad de la aplicación.

--------------------------------------------------------------------------------------------------------------------------

## Evaluación #4

Fecha: 15 de noviembre del 2024 
Versión probada: 0.12
Plataforma: Android 

Informe de QA para la Aplicación 'Tinder de Empleos'
1. Introducción
Este informe tiene como objetivo documentar las pruebas realizadas en la aplicación 'Tinder de Empleos', evaluando la funcionalidad, validación de formularios, y aspectos de diseño. Se enfoca en asegurar que la aplicación cumpla con los criterios de calidad establecidos y proporcionar recomendaciones para mejorar la experiencia del usuario y la seguridad del sistema.

2. Resumen del Plan de Pruebas
Se llevaron a cabo pruebas detalladas para validar la funcionalidad de botones, la gestión de formularios, la autenticación de usuarios y la integridad de los datos almacenados. Las pruebas también incluyeron la verificación de mensajes de error, validaciones de campos, y nuevas funcionalidades de creación y visualización de trabajos.

3. Tabla de Pruebas Realizadas, Errores y Soluciones Propuestas (aqui va la tabla de pruebas desde el numero 1 hasta el 14)
![tabla](https://github.com/user-attachments/assets/54826737-9fd9-4d75-b8f2-70be854eb674)


4. Explicación de las Pruebas Realizadas
El proceso de pruebas se llevó a cabo con el objetivo de identificar deficiencias en la funcionalidad y robustez de la aplicación. A continuación, se detallan las pruebas más relevantes, destacando los errores encontrados y los aspectos técnicos a mejorar:

Prueba 1: Validación de botones de navegación

Descripción técnica: La prueba consistió en verificar la respuesta de los botones de navegación, como "Volver", "Seguir", "Iniciar Sesión" y "Cerrar Sesión", asegurándose de que las transiciones entre vistas fueran fluidas y no presentaran errores de navegación o respuestas inesperadas.
Resultados: Los botones funcionaron sin errores, mostrando una navegación correcta y un flujo de usuario bien estructurado.
Conclusión técnica: No se requieren cambios en la funcionalidad de los botones, ya que cumplen con los estándares de navegación.

Prueba 2: Validación de caracteres mínimos en el inicio de sesión

Descripción técnica: Se probó la entrada de caracteres insuficientes en los campos de inicio de sesión para verificar la implementación de validaciones mínimas de longitud.
Resultados: Aunque la validación de la longitud mínima funcionó, los mensajes de error se mostraron en inglés, lo que podría afectar la experiencia de los usuarios hispanohablantes.
Recomendación técnica: Incluir traducciones en el sistema de localización del frontend y backend para garantizar que los mensajes se presenten en el idioma correcto.

Prueba 3: Validación de formato de correo

Descripción técnica: Esta prueba evaluó si los correos ingresados cumplían con los formatos válidos. Se utilizaron correos con dominios incompletos o poco comunes, como "ac@gmai.co".
Resultados: La aplicación permitió registros con correos de formato dudoso, lo que indica una validación incompleta del dominio y estructura del correo.
Recomendación técnica: Mejorar las expresiones regulares utilizadas para validar los correos en el backend y frontend, asegurando que los dominios sean completos y reconocidos.

Prueba 4: Registro de formularios vacíos en empleados y empleadores

Descripción técnica: Se intentó enviar formularios sin completar los campos requeridos, verificando si la aplicación permitía la acción.
Resultados: Se permitió el envío de formularios vacíos, y el sistema mostró un mensaje de éxito, lo cual es un comportamiento incorrecto.
Recomendación técnica: Implementar validaciones obligatorias en el frontend para evitar el envío de formularios incompletos y validar en el backend que los datos recibidos sean completos y cumplan con los criterios mínimos.

Prueba 5: Validación de entradas mínimas en campos de texto

Descripción técnica: Se ingresaron datos mínimos, como un solo carácter, en campos de texto clave (ej., "Nombre", "Ciudad") para evaluar si las validaciones de longitud estaban implementadas.
Resultados: Los campos permitieron entradas no válidas con un solo carácter, lo que puede llevar a la inserción de datos incoherentes.
Recomendación técnica: Implementar validaciones de longitud mínima en los campos de texto en el frontend y hacer que el backend rechace datos que no cumplan con este criterio.

Prueba 6: Visualización de datos en plantillas de perfil

Descripción técnica: Tras registrar usuarios y empresas, se revisó si los datos se mostraban correctamente en sus respectivas plantillas de perfil.
Resultados: Cuando los formularios se enviaban vacíos, los perfiles mostraban información incompleta o ausente.
Recomendación técnica: Forzar la obligatoriedad de los campos de datos antes de permitir el almacenamiento y presentación en la interfaz de usuario.

Prueba 7: Creación de trabajos con entradas mínimas y sin sentido

Descripción técnica: Se probó la creación de trabajos ingresando datos incoherentes (ej., "Título: a, Descripción: 1, Salario: 7") para comprobar la robustez de las validaciones en el formulario de creación de trabajos.
Resultados: El formulario permitió la creación de trabajos con datos poco claros.
Recomendación técnica: Implementar validaciones más estrictas en los campos de título, descripción y salario para asegurar que la información tenga sentido y coherencia.

Prueba 8: Funcionalidad de ver trabajos disponibles y postular

Descripción técnica: Se evaluó la función de visualización de trabajos y la capacidad de postularse a ellos.
Resultados: La funcionalidad fue correcta y mostró mensajes de advertencia cuando era necesario.
Conclusión técnica: No se requiere ajuste en esta funcionalidad, ya que cumple con las expectativas.

Prueba 9: Visualización de empleados interesados

Descripción técnica: Se probó la visualización de empleados interesados en trabajos, verificando la respuesta del sistema al no encontrar postulantes.
Resultados: El sistema mostró un mensaje básico de "no hay postulantes".
Recomendación técnica: Mejorar el mensaje para que sea más informativo y proporcione recomendaciones de acción al usuario.

Prueba 10: Gestión de credenciales y autenticación

Descripción técnica: Se revisó la seguridad y el manejo de credenciales en la autenticación de usuarios.
Resultados: Si bien la funcionalidad era operativa, se recomendó reforzar la seguridad.
Recomendación técnica: Implementar medidas de cifrado de contraseñas y aplicar políticas de autenticación segura para proteger los datos de los usuarios.

Prueba 11 a 14: Otras validaciones adicionales

Descripción técnica: Se incluyeron pruebas para verificar la validación de formularios con datos mínimos, correos de formato dudoso, y la traducción de mensajes de error.
Resultados y recomendaciones: Se encontró que las validaciones eran permisivas o mostraban mensajes en inglés.
Recomendación técnica: Implementar validaciones más estrictas y asegurar que todos los mensajes sean presentados en el idioma correcto.



5.-Tabla de Recomendaciones para Backend y Frontend (desde validaciones de campos obligatorios hasta pruebas de accesibilidad y soporte)

![recomendaciones equipo parte 1](https://github.com/user-attachments/assets/0727d395-95ee-4155-bb0d-ae35e2dd6dc5)
![recomendaciones equipo parte 2](https://github.com/user-attachments/assets/1ba397e1-921e-4e0d-b359-8e7183aa2ca5)

6. Criterio Crítico de la Estética del Programa

El diseño de la aplicación es funcional pero necesita mejoras para ser más moderno y atractivo:

* Uniformidad Visual: Se debe mantener una paleta de colores y tipografía consistente.

* Feedback Visual: Añadir elementos como íconos y efectos de hover para mejorar la interacción.

* Accesibilidad: Implementar soporte para lectores de pantalla y opciones de contraste ajustable.

* Modernización: Considerar la adopción de Material Design 3 para una apariencia actualizada.

Conclusión: Mejorar la validación y la estética de la aplicación optimizará la calidad general del producto y la experiencia del usuario.

------------------------------------------------------------------------------------------------------------

![pruebas finales parte 1](https://github.com/user-attachments/assets/c475f962-f635-4abb-88ff-9e2b2592b50d)
![pruebas finales parte 2](https://github.com/user-attachments/assets/e446352e-fe3b-4f90-bf2c-3129200bb0af)

------------------------------------------------------------------------------------------------------------

![WhatsApp Image 2024-11-15 at 14 10 59 (3)](https://github.com/user-attachments/assets/e539b288-1d09-4da8-911f-7c02515a13e0)![WhatsApp Image 2024-11-15 at 14 10 59 (2)](https://github.com/user-attachments/assets/94ef1287-f60c-46a2-8bf6-4cf278cffe83)
![WhatsApp Image 2024-11-15 at 14 10 59 (1)](https://github.com/user-attachments/assets/e4d39bdb-5523-4125-8a89-d16390d00b45)![WhatsApp Image 2024-11-15 at 14 10 59](https://github.com/user-attachments/assets/295e3682-373f-4192-b292-3e20c29e9fe9)
![WhatsApp Image 2024-11-15 at 14 10 58 (4)](https://github.com/user-attachments/assets/9dd949bb-2bdb-4ca5-b121-0e1686705cdc)![WhatsApp Image 2024-11-15 at 14 10 58 (3)](https://github.com/user-attachments/assets/aa1989b9-e4f1-4c93-a034-6cea8e2bd9c8)
![WhatsApp Image 2024-11-15 at 14 10 58 (2)](https://github.com/user-attachments/assets/bc690d73-b201-4d45-ac18-f6ab85221bf9)![WhatsApp Image 2024-11-15 at 14 10 58 (1)](https://github.com/user-attachments/assets/1307baa5-2af2-423a-a578-4e20e6b8c12a)
![WhatsApp Image 2024-11-15 at 14 10 58](https://github.com/user-attachments/assets/f809b852-494d-41ea-b221-7eee0ed34907)![WhatsApp Image 2024-11-15 at 14 16 40](https://github.com/user-attachments/assets/89381b16-fe00-46fd-bd69-6390951dd617)

-------------------------------------------------------------------------------------------------------------

# Informe QA #5

## Introducción  
El presente informe evalúa la funcionalidad, diseño y resultados de las pruebas realizadas a la aplicación **"VÁNER"**. Esta aplicación facilita la conexión entre empleadores y postulantes mediante una interfaz accesible e intuitiva. Las pruebas incluyen validación de datos, funcionalidad y usabilidad, documentando errores y soluciones propuestas.

---

## Tabla 1: Pruebas Realizadas  

| **ID** | **Funcionalidad probada**               | **Resultado esperado**                   | **Resultado obtenido**                     | **Estado**  |  
|--------|-----------------------------------------|------------------------------------------|--------------------------------------------|-------------|  
| 01     | Registro de usuario                     | Usuario registrado exitosamente          | Correcto                                   | Aprobado    |  
| 02     | Registro de empresa                     | Empresa registrada con datos completos   | Correcto                                   | Aprobado    |  
| 03     | Inicio de sesión                        | Acceso con credenciales correctas        | Correcto                                   | Aprobado    |  
| 04     | Validación de campos vacíos             | Mensaje de error al intentar continuar   | Correcto                                   | Aprobado    |  
| 05     | Función del botón "Modo Oscuro"         | Cambio entre modo oscuro y claro         | Contrast issues en algunos botones         | En Proceso  |  
| 06     | Registro de administrador               | Datos guardados correctamente            | Correcto                                   | Aprobado    |  
| 07     | Publicación de vacantes por empresas    | Vacantes visibles para usuarios          | Correcto                                   | Aprobado    |  
| 08     | Postulación de usuarios a vacantes      | Datos de postulaciones actualizados      | Correcto                                   | Aprobado    |  
| 09     | Validación de correo en el registro     | Error al ingresar un correo no válido    | Correcto                                   | Aprobado    |  
| 10     | Manejo de errores en campos obligatorios| Mensajes de error mostrados correctamente| Mensajes no consistentes en algunas vistas | En Proceso  |  


![tabla pruebas](https://github.com/user-attachments/assets/a89c1a38-bf91-4c92-9687-5ecd9f2807b5)
![pruebas pt2](https://github.com/user-attachments/assets/53f240f6-1d9e-4f15-801a-567aa4e84c0c)



---

## Evaluación de las Pruebas  

### 1. Variedad de Pruebas  
Se llevaron a cabo más de 10 pruebas funcionales y de usabilidad, incluyendo casos extremos. Esto garantiza una cobertura amplia de escenarios comunes y excepcionales.

### 2. Documentación de Resultados  
Cada prueba fue documentada con los siguientes detalles:  
- **Pasos realizados**  
- **Resultado esperado**  
- **Resultado obtenido**  
- **Estado final**  

### 3. Registro de Errores y Soluciones  
Los errores identificados fueron descritos minuciosamente, junto con sus soluciones técnicas recomendadas. Este enfoque facilita una corrección eficiente.

---

## Análisis Estético  

### Puntos destacados:  
- **Modo Oscuro:** Implementado, pero presenta problemas de contraste en algunos botones, afectando la experiencia del usuario.  
- **Botones y Mensajes:** Ausencia de indicadores visuales en ciertas interacciones, como confirmaciones de éxito o errores.  
- **Espaciado y Alineación:** Algunas pantallas tienen espaciado inconsistente, disminuyendo la estética visual.  

---

## Tabla 2: Recomendaciones por Áreas  
![tabla de cosas por cambiar](https://github.com/user-attachments/assets/0207a6aa-ad2d-46ba-8b78-caa72df4989e)

| **Área**          | **Recomendación**                                                                 |  
|--------------------|-----------------------------------------------------------------------------------|  
| Modo Oscuro        | Ajustar el contraste de botones y textos para mejorar la accesibilidad visual.    |  
| Validación de datos| Incluir validadores consistentes en todos los formularios.                        |  
| Diseño Visual      | Revisar el espaciado entre elementos y alinear correctamente los textos y botones.|  
| Mensajes Visuales  | Añadir confirmaciones de éxito y alertas de error más visibles.                   |  

---

## Conclusión  
La aplicación **"VÁNER"** ha mostrado avances significativos en funcionalidad y diseño. Sin embargo, existen áreas que requieren mejoras:  

1. Validación y mensajes de error más consistentes.  
2. Ajustes visuales en el modo oscuro y alineación de elementos.  
3. Mejor manejo de datos para experiencias más fluidas.  

Se recomienda priorizar estas mejoras en las próximas versiones para garantizar una experiencia robusta y atractiva para los usuarios.  


![1](https://github.com/user-attachments/assets/46ba6b42-6d5b-47f0-86aa-38e0150e1dd2)
![2](https://github.com/user-attachments/assets/93aeb6ef-915c-4433-b70b-bc46a2c5b09b)
![3](https://github.com/user-attachments/assets/a92c3adb-5797-4fd7-a045-63c660022a78)
![4](https://github.com/user-attachments/assets/1e1adf10-753a-43d7-84a1-8e8cff5f049c)
![5](https://github.com/user-attachments/assets/ee6237ad-116c-420b-b869-28967259f8d9)
![6](https://github.com/user-attachments/assets/bdb843c6-d91b-4b17-9f71-a0b62f0fa6d6)
![7](https://github.com/user-attachments/assets/12bb9ee7-e1e9-4ee9-b0f2-7e71fa1f0086)
![8](https://github.com/user-attachments/assets/1d796d3d-ba40-4997-890e-9406c4754f4f)
![9](https://github.com/user-attachments/assets/cc242289-788f-44e7-a5da-934926387758)
![10](https://github.com/user-attachments/assets/b89d60ea-0e09-4cdd-91e2-115ecc98bffd)
![11](https://github.com/user-attachments/assets/d5d7289b-36d0-4b89-a9ce-5c558d1ddae0)
![12](https://github.com/user-attachments/assets/451d6f5a-fa5f-4955-af3f-293519a9e470)
![13](https://github.com/user-attachments/assets/ee125c5b-b08d-4e8d-b040-0087f16192ca)
![14](https://github.com/user-attachments/assets/f18ab515-15d1-41ee-8f19-4f629351ca67)
![15](https://github.com/user-attachments/assets/f7d55450-6756-4e6f-81dd-62f2ed725dfd)
![16](https://github.com/user-attachments/assets/0864ec12-5eac-4941-88e8-8d6fd23010f9)
![17](https://github.com/user-attachments/assets/feb844c4-c73c-467b-862d-56d431c8b775)
![18](https://github.com/user-attachments/assets/611f8596-3b04-4f35-840e-2eac8fbf682d)
![19](https://github.com/user-attachments/assets/d151ac59-7288-4836-9200-8d36ec9a8c86)
![20](https://github.com/user-attachments/assets/b2da0f04-77c0-43b1-8589-32cf8be6a7e9)
![21](https://github.com/user-attachments/assets/28c1ded3-9e13-4c06-9400-14563be4ec3d)
![22](https://github.com/user-attachments/assets/da7604e7-a6ad-44ba-a724-dd3377d51469)
![23](https://github.com/user-attachments/assets/f7a18aec-6bd9-4584-8d5d-32b108084275)
![24](https://github.com/user-attachments/assets/5a55ff64-10f2-4560-b58c-c8047abd633d)
![25](https://github.com/user-attachments/assets/c57dc377-da6d-4b41-9cf7-dd1a96e11437)
![26](https://github.com/user-attachments/assets/a8025ee1-3a7a-4808-b3d7-e8d576f31379)

---------------------------------------------------------------------
# Informe de Pruebas - 28 de noviembre

## 1. Introducción

El presente informe documenta el proceso de pruebas de calidad (QA) realizado a la aplicación "VÁNER". Esta plataforma permite a los usuarios registrarse como empleados o empresas, publicar ofertas de trabajo y gestionar postulaciones. La principal actualización desde el último informe es la incorporación de una funcionalidad de mensajería, la cual permite a los empleados recibir notificaciones sobre el estado de sus postulaciones (aceptadas o rechazadas). Este informe incluye una descripción de las pruebas realizadas, los resultados obtenidos y recomendaciones tanto para el frontend como para el backend.

### 2. Objetivo

El objetivo principal de este informe es evaluar el desempeño y la funcionalidad de la aplicación, asegurando que cumple con los requisitos establecidos y proporcionando una base para futuras mejoras.

### 3. Descripción General de las Pruebas

Se realizaron pruebas funcionales centradas en las funcionalidades principales de la aplicación, priorizando aquellas relacionadas con el registro, creación de trabajos, postulaciones, y la nueva función de mensajería. La tabla de pruebas resume los casos ejec
![perfil](https://github.com/user-attachments/assets/b0120981-7c4d-4e97-ab57-561749440b09)
utados, los errores encontrados y las soluciones propuestas.

![mensajeria](https://github.com/user-attachments/assets/e8a7d11c-bc81-4845-8fb6-5f1e884fad7f)

### 4. Tabla de Pruebas Realizadas
![tabla](https://github.com/user-attachments/assets/9c93c37b-aca9-400f-828b-ef0438bb076d)


### 5. Resultados

Pruebas exitosas: 5 de las 6 pruebas documentadas se completaron con resultados óptimos tras las modificaciones aplicadas en versiones anteriores.
Errores detectados: Se identificaron y documentaron problemas en validaciones y carga de archivos.

### 6. Recomendaciones

-Frontend:
Implementar validaciones dinámicas en los formularios de registro y creación de trabajos.
Mejorar el diseño de las pantallas en modo oscuro para evitar problemas de visibilidad.
Añadir mensajes claros cuando las búsquedas no arrojan resultados.

Backend
Revisar la lógica de aceptación/rechazo en las postulaciones para reflejar correctamente los estados.
Configurar notificaciones en tiempo real para alertar a empleadores y postulantes sobre actualizaciones importantes.
Validar de forma más estricta los datos enviados desde el frontend.


7. Conclusiones
La aplicación "VÁNER" ha avanzado significativamente en términos de funcionalidad y usabilidad. La nueva funcionalidad de mensajería se implementó de manera exitosa y proporciona un valor agregado al usuario, mejorando la comunicación entre empleados y empleadores. No obstante, se recomienda abordar las áreas señaladas en este informe para garantizar una experiencia óptima y libre de errores.
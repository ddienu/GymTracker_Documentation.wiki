# Documentacion III  Trimestre

Esta aplicación está diseñada para ayudar a los usuarios a registrar, monitorear y gestionar sus rutinas de entrenamiento y progreso físico.

Stack Tecnológico Principal:

Base de Datos: MongoDB (gestionado con Mongoose)
Backend: API RESTful con Node.js y Express.js
Frontend: Angular con Bootstrap 5
Seguridad: SON Web Tokens (JWT) y bcrypt


















ÍNDICE DE CONTENIDOS

1. Base de Datos: MongoDB y Mongoose
2. Seguridad: Hashing y Autenticación]
3. API REST y Frontend (Angular)
4. Control de Versiones y Entregas























# 1.Base de Datos: MongoDB y Mongoose

El proyecto utiliza MongoDB para el almacenamiento de datos flexible, aprovechando Mongoose (ODM para Node.js) para imponer estructura y validación.


## 1.1. Schema Validation
Se utiliza la validación a nivel de Mongoose Schema para garantizar la integridad y consistencia de las colecciones, como en el caso de los entrenamientos.
Ejemplo de Validación (Colección Workouts):
Se valida que la duración del ejercicio sea un número positivo y que el tipo de ejercicio provenga de una lista controlada de valores (`enum`).

<img width="637" height="413" alt="image" src="https://github.com/user-attachments/assets/15fa39d1-324c-489b-b004-f78d11f57ad7" />


## 1.2. Operaciones CRUD y Aggregations
Se evidencia el uso de la base de datos a través de las operaciones **CRUD** completas (`find`, `save`, `update`, `delete`) manejadas por los modelos de Mongoose.

Aggregations: Se emplean *pipelines* avanzadas para calcular estadísticas de usuario (ej. minutos totales de ejercicio, récords personales) mediante `$group` y `$sum`, esencial para el módulo de progreso.
<img width="425" height="415" alt="image" src="https://github.com/user-attachments/assets/64674ec1-9f09-490a-8774-09e20f4fa8b0" />


# 2. Seguridad: Hashing y Autenticación

El esquema de seguridad se implementa en la capa de Backend (Node.js/Express) y en la configuración del servidor.


## 2.1. Cifrado de Contraseñas

*Algoritmo: bcrypt
*Detalle: Las contraseñas se pasan por la función de *Hashing* de bcrypt con un factor de costo de 10 antes de ser almacenadas. Esto previene ataques de fuerza bruta al no guardar nunca la contraseña en texto plano.
<img width="724" height="334" alt="image" src="https://github.com/user-attachments/assets/31a2a876-a039-4754-a1b6-259daaa7ce67" />

## 2.2. Autenticación con JSON Web Tokens (JWT)

Se utiliza JWT para la gestión de sesiones sin estado:
1.  Generación: El token se genera en el Backend (Node.js) al iniciar sesión.
2.  Expiración: Se configura una caducidad de 1 hora (`1h`) para limitar la exposición del token.
3.  Almacenamiento (Frontend): El token se almacena en el `localStorage` de la aplicación Angular y se adjunta a todas las solicitudes seguras.
<img width="339" height="176" alt="image" src="https://github.com/user-attachments/assets/894929b9-15b5-47d9-8f2a-65b86947ddc0" />


## 2.3. Prácticas de Seguridad en el Servidor (Middleware)
El archivo de configuración principal (`app.js`) incluye middlewares esenciales:
CORS (Cross-Origin Resource Sharing): Confirmado con app.use cors, Permite solo el acceso seguro desde el dominio del Frontend (Angular).
JSON Body Parser: Confirmado con app.use(express.json. Asegura el procesamiento seguro de datos JSON en las solicitudes.
<img width="457" height="275" alt="image" src="https://github.com/user-attachments/assets/74b52477-c424-4ee5-a79d-4f66e5983b31" />



# 3. API REST y Frontend (Angular)

## 3.1. Implementación de la API REST

Tecnología: Node.js utilizando Express.js.
Seguridad: Todos los endpoints que modifican o leen datos sensibles están protegidos con un middleware de validación de JWT.
Rutas: La API está estructurada para manejar módulos claros (ej. rutas de autenticación, rutas de usuarios, rutas de ejercicios).

## 3.2. Realización del Frontend

Framework Principal: Angular
Framework de Estilos: Bootstrap 5, garantizando una interfaz responsive y modular.
Conexión: La conexión a la base de datos es indirecta, toda la gestión de datos se realiza a través de las rutas expuestas por la API REST de Node.js.

## 3.3. Estado del Desarrollo

Módulo Completo: El módulo de Cliente está finalizado. Incluye Registro, Inicio de Sesión, Vista de Perfil y la Consulta del historial de entrenamientos.
Módulos en Desarrollo: Las funcionalidades que requieren lógica más compleja (creación/edición de rutinas personalizadas, generación de gráficas de progreso) están actualmente en desarrollo.

# 4. Control de Versiones y Entregas

El proyecto gestiona su desarrollo a través de Git en GitHub, proporcionando trazabilidad completa del trabajo.
https://github.com/ddienu/GymTracker_Documentation 

## 4.1. Flujo de Trabajo

Se utiliza un flujo de trabajo basado en GitHub Flow.
Ramas: Uso de `main` (código estable) y ramas de características (`feature/nombre-funcionalidad`) para el desarrollo de nuevas funcionalidades.


## 4.2. Evidencia de Entregas

Todas las entregas trimestrales se evidencian mediante:
Pull Requests (PRs): Para integrar funcionalidades a la rama principal.
Releases/Tags: Marcando puntos estables del código para cada hito del proyecto.


# [Definicion de Endpoints](https://docs.google.com/spreadsheets/d/1Z1AUa3NKD6DTmodlCcZS_EPyTs_Ck3ka/edit?usp=drive_link&ouid=100173026412420958253&rtpof=true&sd=true)Welcome to the GymTracker_Documentation wiki!

# [Diccionario de datos](https://docs.google.com/spreadsheets/d/1dobIzlbTDlZMYUbswBxL52VGhsc_Lp5H/edit?usp=drive_link&ouid=100173026412420958253&rtpof=true&sd=true)


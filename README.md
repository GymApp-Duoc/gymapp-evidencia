GYMApp - Sistema de Gestión para Gimnasios en Microservicios
Este es el proyecto final para la carrera de Ingeniería en Informática de Duoc UC.

Es una aplicación diseñada para administrar gimnasios de forma moderna. En lugar de hacer un solo programa gigante, dividimos el sistema en 10 aplicaciones pequeñas (microservicios) que funcionan de forma independiente pero se comunican entre sí automáticamente.

Integrantes del Equipo
Juan Carlos Alvarado Ortega 
Constanza Cerda Bravo

¿Cómo funciona el proyecto? 
Al estar dividido en partes pequeñas, el sistema es mucho más seguro y estable. Por ejemplo, si el módulo donde los alumnos ven sus dietas se llega a caer o congelar, el gimnasio sigue funcionando igual: la gente puede seguir pasando su tarjeta en la entrada, comprando en la tienda y acumulando puntos de nivel sin enterarse de la falla.

El trabajo en equipo de la aplicación:
Cuando un alumno compra algo en la Tienda, las partes del sistema hablan entre ellas en un segundo:
La Tienda le pregunta a Miembros si el cliente existe de verdad.
Si existe, la tienda descuenta el producto del stock y calcula el total.
La tienda le avisa a Gamificación para que le dé puntos al alumno por su compra.
Gamificación revisa si el alumno es VIP para regalarle más puntos de lo normal.
Finalmente, se le avisa a Notificaciones para que le mande un mensaje al alumno confirmando todo.

¿Qué hace cada parte del sistema? (Funcionalidades)
1. MS-Miembros (Puerto 8083)
Guarda los datos de los alumnos (nombre, rut, correo, teléfono).
Le avisa a los otros servicios si un alumno está activo, suspendido, o si su plan es Regular o VIP.

2. MS-Tienda (Puerto 8088)
Muestra el catálogo de productos (proteínas, shakers, poleras, etc.).
Controla el stock (inventario) para no vender cosas que no quedan en la bodega.
Procesa las compras y guarda el historial de lo que ha gastado cada persona.

3. MS-Gamificación (Puerto 8089)
Es el sistema de puntos y niveles para motivar a los alumnos.
Cada 500 puntos, el alumno sube de nivel automáticamente.

Si el alumno es VIP, el sistema le multiplica los puntos por 1.5x.
Entrega Medallas de logro (Insignias) en el perfil (por ejemplo: Comprador Compulsivo si compra en la tienda o Guerrero Madrugador si va a clases temprano).

4. MS-Notificaciones (Puerto 8091)
Es el centro que maneja los mensajes que le llegan al usuario.
Guarda alertas como: ¡Compra Exitosa!, o ¡Felicidades, subiste al Nivel 2!.
Tiene un contador para mostrar en la app cuántos mensajes tienes sin leer (el típico globito rojo).

5. Otros servicios incluidos (En fase de conexión):
MS-Clases: Horarios y reserva de cupos para las salas.

MS-Suscripciones: Pagos mensuales y contratos.

MS-Rutinas y MS-Nutrición: Planes de ejercicio y dietas para los alumnos.

MS-Evaluación: Control de peso y porcentaje de grasa.

MS-Entrenadores: Agendas de los profesores del gimnasio.




Pasos para ejecutar el proyecto.


Paso 1: Crear las Bases de Datos en MySQL (Laragon)
Abre tu Laragon (o el gestor que uses) y crea 4 bases de datos en blanco con estos nombres:
db_gym_miembros
db_gym_tienda
db_gym_gamificacion
db_gym_notificaciones


SQL
-- Crear los datos de Carlos en la base de datos de miembros
USE db_gym_miembros;
INSERT INTO miembros (id, nombre, apellido, email, telefono, fecha_registro, activo)
VALUES (1, 'Carlos', 'Ramírez', 'carlos.ramirez@email.com', '+56912345678', '2026-04-10', TRUE);

-- Crear stock de Proteína en la base de datos de la tienda
USE db_gym_tienda;
INSERT INTO productos (id, nombre, descripcion, precio, stock, categoria, activo)
VALUES (1, 'Whey Protein Pura', 'Proteína de suero 1kg', 42000.00, 25, 'SUPLEMENTOS', TRUE);
Paso 2: Prender el Servidor Eureka
Abre el proyecto Eureka Server en IntelliJ.

Dale al botón Play.
Abre tu navegador e ingresa a http://localhost:8761.

Paso 3: Prender los Microservicios
Prende ms-miembros (Puerto 8083)
Prende ms-tienda (Puerto 8088)
Prende ms-gamificacion (Puerto 8089)
Prende ms-notificaciones (Puerto 8091)

Paso 4: Probar en Postman
Abre Postman e importa el archivo .json de pruebas que está guardado en este repositorio (GYMApp_Ecosistema_Microservicios.json).

Ejecuta las peticiones de la carpeta de la Tienda y Gamificación para ver en tiempo real cómo se descuenta el stock, cómo el alumno gana puntos y cómo le llegan las notificaciones de forma automática.

Paso 3: Baja hasta el final de la página web de GitHub y haz clic en el botón verde grande que dice Commit changes o Commit new file.

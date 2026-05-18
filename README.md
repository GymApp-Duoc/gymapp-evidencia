GYMApp - Sistema de Gestión para Gimnasios en Microservicios
Este es el proyecto final para la carrera de Ingeniería en Informática de Duoc UC.
Es una aplicación diseñada para administrar gimnasios de forma moderna. En lugar de hacer un solo programa gigante, dividimos el sistema en 10 aplicaciones pequeñas microservicios que funcionan de forma independiente pero se comunican entre sí automáticamente.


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



Funcionalidades

1. MS-Miembros (Puerto 8083)
Este servicio es la raíz de todo el sistema. Su función no es solo guardar datos en una tabla, sino certificar la identidad de las personas para los demás servicios.

Ficha Digital del Alumno: Administra el perfil completo del cliente. Guarda su nombre, apellido, correo electrónico único para evitar duplicados, teléfono de contacto y la fecha exacta en que se unió al gimnasio.

Control de Estado Operativo: Maneja si el alumno está activo o suspendido. Si un alumno intenta comprar en la tienda o reservar una clase, este servicio valida su estado de forma inmediata. Si está suspendido, frena la operación.

Clasificación de Beneficios (Categorías): Identifica el tipo de cuenta del usuario entre Cliente Regular y Cliente VIP. Esta etiqueta es consumida por el módulo de puntos para calcular premios especiales.

2. MS-Tienda (Puerto 8088)
Maneja el comercio electrónico interno del gimnasio, controlando la venta de suplementos, ropa deportiva y accesorios sin descuidar el inventario.

Catálogo Automatizado: Muestra los productos disponibles filtrados por categorías como Suplementos, Accesorios o Ropa.

Sistema de Resguardo de Stock: Actúa como un escudo para el inventario. Cuando un alumno pide una cantidad de productos, el sistema verifica si hay suficientes unidades en bodega antes de cobrar. Si el stock es menor a lo solicitado, bloquea la transacción con un mensaje controlado de error.

Procesamiento de Caja e Historial: Calcula el total de la venta multiplicando el precio unitario por la cantidad usando alta precisión matemática. Guarda un registro histórico de compras asociando el ID del producto con el ID del miembro y la fecha y hora exacta del checkout.

Borrado Lógico de Seguridad: Si un producto se deja de vender pero tiene compras antiguas registradas, el sistema no lo borra físicamente de la base de datos para no romper el historial. En su lugar, lo desactiva del catálogo público.

3. MS-Gamificación (Puerto 8089)
Es el motor de entretenimiento y fidelización del gimnasio. Su objetivo es convertir las idas al gimnasio y las compras en un juego de rol para motivar al usuario.

Calculadora Dinámica de Niveles: El sistema otorga puntos por cada acción. Mediante una fórmula matemática interna, el servicio calcula que cada 500 puntos acumulados el usuario sube un nivel. Determina el nivel actual, cuántos puntos le quedan a favor y cuánto le falta exactamente para el siguiente nivel.

Asignación de Rangos de Progreso: Dependiendo del nivel del usuario, el sistema lo posiciona visualmente en un rango jerárquico para aumentar la competitividad: Novato (niveles menores a 5), Guerrero (niveles de 5 a 14), Élite (niveles de 15 a 29) y Leyenda (nivel 30 en adelante).

Multiplicador de Puntos VIP: Se conecta en tiempo real con el servicio de miembros. Si detecta que el cliente que generó la acción tiene un plan VIP, le aplica automáticamente un bono de 1.5x puntos sobre el puntaje base de la actividad.

Fábrica de Insignias y Logros: Revisa las acciones del usuario de forma constante. Si detecta un evento de compra por primera vez, le añade al perfil la medalla permanente de Comprador Compulsivo. Si registra una asistencia a clases, le entrega la medalla de Guerrero Madrugador.

4. MS-Notificaciones (Puerto 8091)
Es la central de mensajería del ecosistema. Se encarga de procesar y ordenar todas las alertas generadas por las actividades del gimnasio.

Registro de Comprobantes Digitales: Almacena los textos de confirmación generados por los otros servicios, guardando el título del mensaje, el cuerpo de la alerta y la hora exacta de emisión.

Sistema de Bandeja de Entrada Personalizada: Permite al usuario revisar su historial completo de mensajes o filtrar únicamente los mensajes que no ha abierto todavía.

Contador Eficiente de Pendientes: Cuenta de forma rápida cuántas alertas tiene guardadas el usuario con el estado de no leídas. Esto sirve para pintar el globo rojo con el número de alertas sobre el ícono de la campana en la aplicación.

Lectura Masiva de Alertas: Cuenta con una función para marcar todos los mensajes del usuario como leídos al mismo tiempo con un solo clic, limpiando la bandeja de entrada de forma eficiente en la base de datos.

Explicación Detallada de los Servicios en Conexión
5. MS-Clases
Maneja la agenda de actividades dirigidas dentro del complejo deportivo.

Grilla de Horarios: Controla el calendario semanal de disciplinas como CrossFit, Spinning, Yoga o Zumba, definiendo la hora de inicio, el profesor a cargo y la sala correspondiente.

Reserva de Cupos y Aforos: Permite a los alumnos asegurar un lugar en la clase de su preferencia. El sistema descuenta el cupo en tiempo real y, si la sala llega al límite de su capacidad máxima, cierra la convocatoria y abre una lista de espera.

6. MS-Suscripciones
Se encarga del área contractual y comercial de los clientes.

Control de Contratos y Vigencias: Guarda la fecha de inicio y de vencimiento de los pases de los alumnos (mensuales, semestrales o anuales).

Pasarela Interna de Pagos: Registra las transacciones monetarias por concepto de renovación de planes y maneja los estados de las facturas (Pagado, Pendiente, Vencido).

7. MS-Rutinas
Maneja los planes de entrenamiento físico de los usuarios de forma personalizada.

Biblioteca de Ejercicios: Contiene el listado de movimientos divididos por grupos musculares (Pecho, Espalda, Piernas) con sus respectivas instrucciones de ejecución.

Constructor de Tablas de Entrenamiento: Permite estructurar rutinas semanales asignando series, repeticiones y tiempos de descanso personalizados según el objetivo del alumno (bajar de peso, ganar masa muscular o mejorar resistencia).

8. MS-Nutrición
Controla la planificación alimenticia y dietas de los miembros.

Asignador de Minutas Diarias: Distribuye los menús recomendados para el desayuno, almuerzo, colaciones y cena.

Contador de Macronutrientes: Registra y calcula los objetivos diarios de calorías, proteínas, carbohidratos y grasas que el alumno necesita consumir para cumplir sus metas.

9. MS-Evaluación
Mide el progreso físico real de los deportistas a lo largo del tiempo.

Registro Antropométrico: Guarda el historial de mediciones físicas del alumno, como el peso corporal total, la estatura y perímetros de cintura o brazos.

Análisis de Composición Corporal: Almacena los cálculos de porcentaje de grasa, masa muscular magra y niveles de agua, permitiendo comparar los datos antiguos con los nuevos para ver la evolución del entrenamiento.

10. MS-Entrenadores
Administra al equipo de profesionales del gimnasio.

Ficha del Staff Técnico: Registra a los profesores, sus especialidades certificadas (ej. preparador físico, instructor de pilates) y sus datos de contacto.

Agenda de Turnos Personalizados: Maneja los bloques horarios disponibles de cada entrenador para que los alumnos puedan agendar sesiones de evaluación o entrenamientos guiados uno a uno.

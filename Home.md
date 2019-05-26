Welcome to the CrossfitGames_UMG wiki!

# 1. 	Historias de usuario

ACTORES: 
o	Participante: Competidor en el torneo
o	Juez: Jurado calificador y certificador de cada competidor
o	BOX: gimnasio donde se efectúa la competencia
o	Sistema: Software donde se efectuará el control de competición.

## DESCRIPCIÓN
El sistema para el control de la competencia y entorno de los perfiles de acuerdo a la solicitud realizada por propietario del proyecto, se solicitan criterios los cuales están orientados a la comunicación por servidores y almacenamiento a base de datos para sus posteriores consultas, el software se producirá para ser empleado desde el ambiente web por lo que será posible ingresar con cualquier dispositivo que soporte el formato HTML5 y PHP.
Cada dato almacenado dentro de la base de datos en utilizada en la consulta de pagos y transacciones en las licencias separadas de la membresía en la competencia de Crossfit Games.

## I.	TEMA: Creación perfil de usuario
### 1.	Épica: Perfil participante y juez
Historias:
ID	Como	Quiero	Para
I1H01	Usuario	Crear perfil	Acceso a la aplicación 
I1H02	Participante	Llenar formulario	Acceder a la competencia
I1H03	Juez	Llenar formulario	Ser evaluador
I1H04	Usuario	Iniciar sesión	Acceder a las funciones de la aplicación
I1H05	Sistema	Reactivación de cuenta	Ingresar nuevamente a la competencia con sanciones por falla en las clausulas

### 2.	Épica: Menú de opciones
Historias:
ID	Como	Quiero	Para
I2H01	Participante	Iniciar WOD	Establecer record personal
I2H02	Participante	Actualizar WOD	Agregar nuevo record personal
I2H03	Participante	Mapa de ubicación	Conocer BOX mas cercano
I2H04	Participante	Establecer alertas	Aviso de cada actividad
I2H05	Participante	Pagos 	Pagos de membresía 

## II.	TEMA:  Competencia vía web
### 1.	Épica: Eliminatoria
Historias:
ID	Como	Quiero	Para
II1H01	Sistema 	Asignación de Juez	Indicar juez asignado 
II1H02	BOX	Certificar WOD completado	Asignar WOD cumplido
II1H03	Sistema	Actualización de Datos	Actualizar las entradas del formulario
II1H04	Sistema	Selección de finalistas	Escoger al Top 3
II1H05	Sistema	Verificación de acreditación	Verificar que el participante este matriculado
II1H06	Sistema	Tabla de posiciones	Indica la posición a nivel mundial y regional

### 2.	Épica: Formas de pago
Historias:
ID	Como	Quiero	Para
II2H01	Participante	Pagar membresía	Iniciar perfil
II2H02	Participante	Pagar participación	Asignación al evento
II2H03	Participante	Método de pago	Diferentes tarjetas y cuentas de ahorro
II2H04	Sistema	Confirmación de pago	Consultar fondos y bonos
II2H05	Participante	Confirmación de participación	Generar contraseña de acceso al evento

### 3.	Épica: Rutina de competencia
Historias:
ID	Como	Quiero	Para
II3H01	Participante 	Aviso fin de tiempo	Cambiar a la siguiente rutina
II3H02	Participante 	Aviso emergencia	Detener la competencia
II3H03	Sistema	Validación	Compara valores de competidor con los del juez
II3H04	Sistema	Cambio de rutina	Verifica la notación de tiempo del competidor para paras a la siguiente rutina
II3H05	Sistema	Anotación en lista de competencia	Se inscribe en el listado mundial en el puesto correspondiente


## Tareas de cada Historia de usuario:
Especificación de cada tarea de acuerdo a las características que se buscan para la correcta administración de los perfiles y eventos solicitados.

**I1H01: crear perfil**
1.	El usuario inicia la pantalla de bienvenida y  solicita creación de perfil el cual debe indicar el tipo de usuario (participante/competidor, juez o Box/gimnasio), luego llenar un formulario.
2.	 Envía un correo de confirmación y por ultimo se asigna clave de usuario.  

**I1H02: Llenar formulario**
1.	El formulario dependerá del rol de cada usuario, competidor será el apodo (nickname), nombre completo, país de origen, nombre del Box (gimnasio)  y fecha de nacimiento.
2.	En caso de no ser de un país concursante, deberá indicar el país actual y verificar si se encuentra cerca algún gimnasio BOX para participar.
3.	En caso de los competidores, el formulario incluirá medidas corporales 

**I1H03: Llenar formulario**
1.	El aspirante a juez ingresa sus datos personales relevantes dentro de un formulario justo después de indicar el tipo de usuario al cual hará su función.
2.	El juez debe tener credenciales que verifiquen su autenticidad en la cadena BOX.

**I1H04: Iniciar sesión**
1.	El usuario ingresa a la página inicial de CrossfitGames-IS, selecciona la opción de iniciar sesión el cual ingresa a una nueva pantalla donde se solicita el numero de usuario o correo y clave de acceso. 
2.	La página debe presentar la opción de recuperación de cuenta enviando una clave temporal para luego ingresar nueva contraseña.

**I1H05: Reactivación de cuenta**
1.	Cuando el usuario incumple con las normas de la competencia, el participante solicita la reactivación en la competencia, en caso de fallar por segunda vez, será expulsado del torneo.
2.	Los gimnasios obtendrán una multa impuesta por la organización.

**I2H01: Iniciar WOD**
1.	Si es primer ingreso, se activa la pantalla con instrucciones básicas.
2.	Cuando accede en la pantalla se muestra el dashboard del progreso de la competencia en grafica lineal y la tabla con los 3 mejores del momento, en otra parte de la pantalla se muestra Tiempo restante para completar WOOD y los botones de Inicio y actualización.
3.	Se generará la rutina de turno.

**I2H02: Actualizar WOD**
1.	Al actualizar, el sistema esperará COMMIT de los jueces para hacer la actualización de base de datos.
2.	La actualización será completada hasta que el juez de certificado completo.

**I2H03: Mapa de ubicación**
1.	Dentro del menú de opciones está la opción Ubicación donde se encuentra la pantalla y solicitará la ubicación del usuario y dispondrá de Google maps para mostrar el BOX mas cercano.

**I2H04: Establecer alertas**
1.	El usuario tiene la opción de notificación automática cuando el plazo para cumplir con el WOD esta por terminar.
2.	Las alertas se establecen con horas de anticipación para confirmar rutina con el juez.
3.	Todos los usuarios y gimnasios son notificados con una alerta si aun no han ingresado los datos semanales, en caso de no atenderse al llamado, el gimnasio, jueces o participantes quedaran suspendidos de la competencia hasta que reactiven su cuenta.

**I2H05: Pagos**
1.	Los usuarios verán una pantalla de formulario para ingresar su cuenta de banco, tarjeta o paypal; el sistema confirmara los datos y dará ingreso a la base de datos la transacción, cuando el proceso termine, se entregara al usuario el código de confirmación al evento.
2.	El sistema rechaza las solicitudes que no completen con el proceso interno tomando el debito monetario en última fase justo antes de la confirmación.

**II1H01: Asignación de juez**
1.	El sistema compara el país y ubicación con los Gimnasios mas cercanos, luego analizará el número de competidores para luego otorgar el juez a cada competidor.
2.	Al iniciar la pantalla de consulta, se conecta con la base de datos para indicar el nombre del juez y el gimnasio asignado. 

**II1H02: Certificar WOD**
1.	El BOX/Gimnasio ingresara los datos de los WOD realizados en cada etapa a la pantalla de actualización de datos.
2.	La pantalla de certificación solicitara que los datos concuerden con los entregados por el juez y por el participante.

**II1H03: Actualización de datos**
1.	Una pantalla de actualización de datos es presentada para que los usuarios rectifiquen datos cuando se actualicen en las posteriores competencias
2.	Conformación de datos para actualizar.

**II1H04: Selección de finalistas**
1.	Lee la actualización de punteo.
2.	Presenta la selección de los tres mejores.

**II1H05: Verificación de acreditación**
1.	Compara el formulario de acceso con los datos de registro

**II2H01: Pagar Membresía**
1.	Enviar aviso de pago
2.	Manejar conexión con bancos
3.	Formulario de solicitud

**II2H02: Pagar participación**
1.	Consultar que cumpla el participante con los requisitos.
2.	Presentar opciones de pago

**II2H03: Método de pago**
1.	Consulta disponibilidad de cuenta
2.	Muestra menú de opciones disponibles en el país

**II2H04: Confirmación de pago**
1.	Solicitar transferencia de pago 
2.	Activar el modo disponible en la cuenta del usuario
3.	Presentar informe de errores en caso de no efectuar la operación.

**II2H05: confirmación de participación**
1.	Presentar contrato de condiciones de servicio

**II2H06: Tabla de posiciones**
1.	Indicar la posición a nivel regional
2.	Indicar la posición a nivel mundial 
3.	Separar los niveles por posición y categoría

**II3H01: Aviso fin de tiempo**
1.	Presentar notificación de las horas restantes
2.	Contabilizar el tiempo restante para enviar notificación
3.	Enviar notificación por correo.

**II3H02: Aviso emergencia**
1.	Informar si se pierde conexión con el servidor
2.	Informar las horas criticas para completar la tarea
3.	Informar si no ha cargado adecuadamente la pagina

**II3H03: Validación**
1.	Compara el resultado con en indicado por el juez
2.	Indica mensaje de error si no es correcta la comparación

**II3H04: Cambio de rutina**
1.	Muestra primera rutina
2.	Espera la confirmación para pasar a siguiente rutina
3.	Anota el progreso en el sistema sin confirmar

**II3H05: Anotación en lista de competencia**
1.	Al finalizar cada etapa se ingresa al sistema luego de la confirmación del juez
2.	Al ingresar una nueva etapa, se actualiza el puesto en la tabla de posiciones

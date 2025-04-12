# Daily 1

## Fecha: 29-03-2025 Hora: 10:00 AM

Asistentes: 

✅ Manuel Pinzón-desarrollador  
           
✅ Alexander Forero-desarrollador 



| HU | Desarrollador | ¿Qué hice? | ¿Qué hago? | ¿Qué voy a hacer? |
| - | - | - | - | - |
|[HU01](HU01)| Alexander Forero | Implementé el endpoint /Finanzapp/registro en el controlador, utilizando el método @PostMapping para recibir los datos del usuario mediante un objeto UsuarioDTO.En el servicio, desarrollé la lógica para construir un nuevo usuario con el patrón builder, se encriptó la contraseña, se asignaron los roles desde el repositorio de roles, y finalmente se guardó el usuario en la base de datos.El DTO de respuesta se construyó manualmente para retornar solo los datos necesarios. | 1. Realizo pruebas de integración para asegurar que el proceso de registro funcione correctamente, tanto con datos válidos como con posibles errores (ej. rol inexistente, datos faltantes). 1. También estoy documentando el endpoint para su futura integración en Swagger. | Validaré que el registro maneje adecuadamente errores como duplicidad de usuarios o emails. Además, iniciaré la implementación de validaciones a nivel DTO y aplicaré mensajes de error más claros para el cliente. También se contempla una posible mejora usando ModelMapper para facilitar el mapeo entre entidad y DTO. |


# Daily 2

## Fecha: 02-04-2025 Hora: 04:00 PM

Asistentes: 

✅ Manuel Pinzón-desarrollador  
           
✅ Alexander Forero-desarrollador

| HU | Desarrollador | ¿Qué hice? | ¿Qué hago? | ¿Qué voy a hacer? |
| - | - | - | - | - |
|[HU04](HU04)| Manuel Pinzón| Implementé la funcionalidad para registrar ingresos a través de un endpoint POST /Finanzapp/Ingresos/registrarIngreso, que recibe un IngresoDTO.

En el servicio, se realiza la construcción del ingreso con patrón builder, relacionándolo con el usuario correspondiente mediante el idUsuario, y se guarda en la base de datos.

También desarrollé dos endpoints GET para listar ingresos mensuales y casuales por mes, filtrando los resultados en el repositorio con consultas JPQL usando funciones de fecha. | Actualmente estoy realizando pruebas funcionales sobre los endpoints de ingresos, asegurándome de que tanto el registro como la recuperación de ingresos mensuales y casuales estén funcionando correctamente para diferentes usuarios.

Además, estoy revisando la consistencia del manejo de fechas y que los filtros de mes y año trabajen según lo esperado con la configuración actual del servidor. | Planeo implementar validaciones adicionales para evitar ingresos duplicados y controlar datos inválidos como fechas futuras. También mejoraré la estructura del DTO si se requiere mostrar más información relacionada al usuario o al tipo de ingreso. Finalmente, dejaré lista la documentación para los endpoints en Swagger. |


# Daily 3

## Fecha: 11-04-2025 Hora: 12:00 PM

Asistentes: 

✅ Manuel Pinzón-desarrollador  
           
✅ Alexander Forero-desarrollador

| HU | Desarrollador | ¿Qué hice? | ¿Qué hago? | ¿Qué voy a hacer? |
| - | - | - | - | - |
|[HU04](HU04)| Manuel Pinzón | Implementé los métodos necesarios para listar ingresos del usuario por categoría (mensuales y casuales). En el controlador, creé los endpoints /IngresosMensualesPormes/{id_usuario} y /IngresosCasualesPormes/{id_usuario}, los cuales consumen métodos del servicio buscarIngresosMensualesPorMes y buscarIngresosCasualesPorMes respectivamente. En el servicio, convertí las entidades Ingreso en DTOs para facilitar su transporte y cumplir con el formato esperado en la respuesta. | Estoy realizando pruebas de funcionamiento con datos de prueba para verificar que los ingresos se agrupen correctamente por tipo y se filtren adecuadamente por mes. También estoy validando las respuestas HTTP en caso de que no se encuentren ingresos registrados para el usuario. | Documentar el funcionamiento de estos endpoints en Swagger para que el equipo de frontend pueda integrarlo fácilmente. También voy a coordinar con el equipo de QA para que validen los datos agrupados por tipo de ingreso y verificar que los filtros temporales estén correctamente aplicados. |


# Daily 4

## Fecha: 11-04-2025 Hora: 12:00 PM

Asistentes: 

✅ Manuel Pinzón-desarrollador  
           
✅ Alexander Forero-desarrollador 



| HU | Desarrollador | ¿Qué hice? | ¿Qué hago? | ¿Qué voy a hacer? |
| - | - | - | - | - |
|[HU04](HU04)| Alexander Forero | Ayer implementé el endpoint PUT /modificarIngresos/{id_ingreso} en el controlador, el cual permite modificar los ingresos existentes mediante un IngresoDTO actualizado.

En el servicio ServicioIngreso, agregué el método modificarIngreso, que primero valida si el ingreso existe, luego actualiza sus valores (valor, fecha, nombre y tipo) y finalmente guarda los cambios en la base de datos. | Hoy realizaré pruebas unitarias y de integración para validar que las modificaciones se estén aplicando correctamente en la base de datos. También verificaré que los ingresos actualizados retengan el ID del usuario correspondiente. | Una vez validadas las pruebas, agregaré esta funcionalidad a la documentación técnica del backend y notificaré al equipo frontend para que puedan consumir este nuevo endpoint. |


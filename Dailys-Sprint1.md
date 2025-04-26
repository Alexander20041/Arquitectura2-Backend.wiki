# Daily 1

## Fecha: 29-03-2025 Hora: 10:00 AM

Asistentes: 

✅ Manuel Pinzón-desarrollador  
           
✅ Alexander Forero-desarrollador 



| HU | Desarrollador | ¿Qué hice? | ¿Qué hago? | ¿Qué voy a hacer? |
| - | - | - | - | - |
|[HU03](HU03)| Manuel Pinzón | Creé los endpoints para listar ingresos mensuales y casuales, llamando a los métodos correspondientes en el servicio. | Estoy validando las respuestas de los endpoints con Talend API Tester. | Realizaré ajustes en caso de errores y documentaré la funcionalidad para el frontend. |
| [HU04](HU04) | Alexander Forero | Empecé a implementar el endpoint para modificar ingresos en el backend. Definí la estructura básica en el controlador. | Estoy desarrollando la lógica en el servicio para actualizar los datos del ingreso en la base de datos. | Finalizaré la implementación del método `modificarIngreso` en el servicio e iniciaré las pruebas unitarias. |


# Daily 2

## Fecha: 02-04-2025 Hora: 04:00 PM

Asistentes: 

✅ Manuel Pinzón-desarrollador  
           
✅ Alexander Forero-desarrollador

| HU | Desarrollador | ¿Qué hice? | ¿Qué hago? | ¿Qué voy a hacer? |
| - | - | - | - | - |
|[HU03](HU03)| Manuel Pinzón| Realicé pruebas de los endpoints de listar ingresos, validando el correcto filtrado por tipo y por mes. | Estoy corrigiendo detalles en la respuesta del DTO para optimizar los datos que recibe el frontend. | Documentaré los endpoints en Swagger para que el equipo pueda integrarlos fácilmente. |
| [HU04](HU04) | Alexander Forero | Terminé la lógica para modificar ingresos, asegurando que los cambios de valor, fecha y tipo se guarden correctamente. | Estoy probando el endpoint `modificarIngresos` para confirmar su funcionamiento y control de errores. | Subiré los cambios a la rama correspondiente y prepararé la documentación técnica del nuevo endpoint. |


# Daily 3

## Fecha: 11-04-2025 Hora: 12:00 PM

Asistentes: 

✅ Manuel Pinzón-desarrollador  
           
✅ Alexander Forero-desarrollador

| HU | Desarrollador | ¿Qué hice? | ¿Qué hago? | ¿Qué voy a hacer? |
| - | - | - | - | - |
|[HU03](HU03)| Manuel Pinzón | Documenté los métodos de listar ingresos en Swagger. Subí las pruebas de funcionalidad para su validación por QA. | Estoy ajustando los mensajes de respuesta HTTP para casos de ingresos vacíos o inexistentes. | Coordinaré con frontend para integrar las consultas de ingresos en la app. |
| [HU04](HU04) | Alexander Forero | Realicé pruebas unitarias sobre la modificación de ingresos y documenté los posibles errores que podría encontrar el usuario. | Estoy corrigiendo pequeños errores de validaciones y mejorando la respuesta de actualización. | Solicitaré revisión de código y pruebas de QA para asegurar que el flujo de actualización esté correcto. |


# Daily 4

## Fecha: 11-04-2025 Hora: 12:00 PM

Asistentes: 

✅ Manuel Pinzón-desarrollador  
           
✅ Alexander Forero-desarrollador 



| HU | Desarrollador | ¿Qué hice? | ¿Qué hago? | ¿Qué voy a hacer? |
| - | - | - | - | - |
|[HU04](HU04)|                                                                                                                                                                                                                                                                           Alexander Forero | Ayer implementé el endpoint `PUT /modificarIngresos/{id_ingreso}` en el controlador, el cual permite modificar los ingresos existentes mediante un `IngresoDTO actualizado`. En el servicio ServicioIngreso, agregué el método modificarIngreso, que primero valida si el ingreso existe, luego actualiza sus valores (valor, fecha, nombre y tipo) y finalmente guarda los cambios en la base de datos. | Hoy realizaré pruebas unitarias y de integración para validar que las modificaciones se estén aplicando correctamente en la base de datos. También verificaré que los ingresos actualizados retengan el ID del usuario correspondiente. | Una vez validadas las pruebas, agregaré esta funcionalidad a la documentación técnica del backend y notificaré al equipo frontend para que puedan consumir este nuevo endpoint. |
| - | - | - | - | - |


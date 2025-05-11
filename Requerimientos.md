## Requerimientos Funcionales

### • Requerimiento 1

**ID:** RFN-01  
**Nombre:** Registro de usuarios y selección de rol  
**Prioridad:** Alta → Es el punto de entrada obligatorio al sistema. Sin esto, no hay interacción.  

**Descripción:**  
El sistema deberá permitir el registro de nuevos usuarios mediante un formulario accesible desde la página principal.
Si el usuario selecciona la opción "Buscar servicios", el formulario solicitará nombre completo, correo electrónico y contraseña.
En cambio, si elige la opción "Ofrecer servicios", además de los datos anteriores, deberá ingresar su disponibilidad, profesión, zona de atención y una descripción general de los servicios que ofrece.
Una vez enviado el formulario, se habilitarán las funcionalidades correspondientes según el rol seleccionado.

**Criterios de aceptación:**
1. El sistema debe registrar correctamente la cuenta si todos los datos son válidos.  
2. El sistema no permite continuar si falta información obligatoria.  
3. El usuario puede seleccionar solo un rol inicial al finalizar el registro.  
4. El sistema no permite la creación de 2 cuentas con el mismo correo.

**Restricciones y validaciones:**
1. El correo debe ser único y válido (formato estándar).  
2. El campo nombre debe contener solo letras, diacríticas y espacios.**




### • Requerimiento 2

**ID:** RFN-02  
**Nombre:** Creación y publicación de servicios ofrecidos  
**Prioridad:** Alta → Es el núcleo de la oferta en la plataforma

**Descripción:**  
El sistema deberá permitir que los prestadores creen y publiquen servicios
personalizados que deseen ofrecer. Cada servicio incluirá:
1. Un título
2. Una Categoría
3. Una descripción del servicio
4. Un precio
5. Una imagen (opcional)
6. La zona de atención
El servicio será visible para los usuarios buscadores una vez que todos los campos obligatorios
estén completos y validados.

**Criterios de aceptación:**
1. El sistema permite al prestador crear múltiples servicios desde su panel. 
2. El sistema impide publicar un servicio si falta alguno de los campos obligatorios. 
3. Al guardar un servicio exitosamente, este queda visible en los resultados de búsqueda. 
4. El sistema muestra un mensaje de éxito al publicar correctamente. 


**Restricciones y validaciones:**
1. El precio debe ser un número mayor a 0. 
2. La imagen debe estar en formato .jpg o .png y no superar los 5 MB. 
3. La zona de atención y la categoría deben seleccionarse desde una lista disponible en el sistema. 
4. El título debe tener entre 5 y 100 caracteres. 
5. La descripción debe tener entre 10 y 500 caracteres.



### • Requerimiento 3

**ID:** RFN-03  
**Nombre:** Búsqueda de servicios con filtros  
**Prioridad:** Alta → Es la función esencial para que los buscadores encuentren lo que necesitan.

**Descripción:**  
El sistema deberá permitir que los usuarios consulten servicios disponibles mediante una búsqueda que combine múltiples filtros: nombre del servicio, categoría, zona de atención y rango de precios.  
Los resultados se mostrarán en tiempo real o al hacer clic en el botón “Buscar”. Si no se encuentran coincidencias, se mostrará un mensaje informativo.

**Criterios de aceptación:**
1. El sistema muestra resultados que cumplen con todos los filtros aplicados.  
2. El usuario puede combinar múltiples filtros en una misma búsqueda.  
3. Si no hay coincidencias, se muestra el mensaje: “No se encontraron servicios que coincidan con tu búsqueda”.  
4. Los resultados se actualizan tras cada búsqueda ejecutada.

**Restricciones y validaciones:**
1. Los campos de búsqueda no deben quedar vacíos al presionar "Buscar".   
2. La zona de atención y la categoría deben seleccionarse desde una lista disponible en el sistema.


### • Requerimiento 4

**ID:** RFN-04  
**Nombre:** Visualización detallada de un servicio seleccionado  
**Prioridad:** Alta → Proporciona la información necesaria para que los usuarios decidan si contratar un servicio. Refuerza la confianza y claridad previa a la acción.

**Descripción:**  
Tras realizar una búsqueda, el sistema deberá permitir que el usuario acceda a una vista detallada del servicio seleccionado.  
Esta vista mostrará todos los datos del servicio y del prestador que lo ofrece, así como todas las reseñas asociadas. La vista deberá incluir:  
- Nombre del servicio  
- Descripción completa  
- Precio  
- Zona de atención
- Disponibilidad del prestador  
- Imágen del servicio 
- Nombre y valoración del prestador  
- Listado completo de reseñas con fecha, comentario y puntuación

**Criterios de aceptación:**
1. El sistema muestra todos los datos públicos del servicio en una vista clara y ordenada.  
2. Se presentan todas las reseñas asociadas al servicio.  
3. Si el servicio no tiene reseñas, se muestra el mensaje: “Este servicio aún no ha sido calificado”.  
4. El usuario puede acceder al perfil del prestador desde esta vista.

**Restricciones y validaciones:**
1. Si hay muchas reseñas, la interfaz debe soportar scroll o paginación fluida.


### • Requerimiento 5

**ID:** RFN-05  
**Nombre:** Agendamiento de servicios (citas) 
**Prioridad:** Alta → Es el puente entre búsqueda y contratación real.

**Descripción:**  
Desde el servicio, el sistema deberá mostrar una sección que le permita al usuario con rol "BUSCADOR" seleccionar una fecha y hora disponible para agendar un servicio.  
El sistema verificará que el horario esté libre antes de registrar la cita y notificará a ambas partes una vez confirmada.

**Criterios de aceptación:**
1. El usuario puede ver los horarios disponibles y seleccionar uno.  
2. El sistema bloquea horarios ya reservados y no disponibles.  
3. Tras confirmar la cita, se guarda en el historial del buscador y del prestador.  
4. Se envían notificaciones automáticas a ambas partes.

**Restricciones y validaciones:**
1. No se pueden agendar fechas pasadas.  
2. Solo se pueden reservar horarios definidos por el prestador.  
3. Un usuario no podrá tener dos citas en la misma franja horaria.  
4. Solo servicios activos y prestadores habilitados pueden ser agendados.


### • Requerimiento 6

**ID:** RFN-06  
**Nombre:** Panel personal del usuario Buscador  
**Prioridad:** Alta-Media → Centraliza las funciones principales del buscador como gestión de citas, chats y calificaciones, lo que mejora la experiencia y el control del usuario.

**Descripción:**  
El sistema deberá proporcionar a los usuarios con rol **"Buscador"** un panel personal desde donde podrán:  
- Consultar su historial de citas (completadas, canceladas)  
- Visualizar sus próximas citas (citas agendadas pendientes)  
- Cancelar citas agendadas antes de su fecha y hora programadas  
- Acceder a los servicios agendados y calificarlos si desea  
- Visualizar y administrar sus conversaciones de chat  
- Recibir y gestionar notificaciones relevantes  
- Editar su información personal  

**Criterios de aceptación:**
1. El usuario puede acceder a su panel tras ingresar a su cuenta.  
2. El usuario puede cancelar citas pendientes desde el panel, si aún no han sido realizadas.  
3. El usuario puede calificar servicios completados directamente desde el panel.  
4. El usuario puede ver su bandeja de chat activa y el historial de mensajes.  

**Restricciones y validaciones:**
1. Solo usuarios autenticados con rol **“Buscador”** podrán acceder a este panel.  
2. No se permite cancelar citas una vez que la fecha y hora programadas hayan pasado.  
 


### • Requerimiento 7

**ID:** RFN-07  
**Nombre:** Panel personal del usuario Prestador  
**Prioridad:** Alta-Media → Permite al prestador mantener sus servicios, agenda y comunicaciones organizadas, mejorando así la eficiencia de la contratación.

**Descripción:**  
El sistema deberá proporcionar a los usuarios con rol **"PRESTADOR"** un panel personal desde donde podrán:  
- Visualizar sus servicios
- Visualizar y gestionar su agenda de citas  
- Publicar nuevos servicios y editar o eliminar los existentes  
- Consultar las reseñas y calificaciones recibidas  
- Acceder a su bandeja de mensajes para gestionar la comunicación con buscadores  
- Editar su información profesional 

**Criterios de aceptación:**
1. El prestador puede acceder a su panel tras ingresar a su cuenta.  
2. Puede visualizar su agenda (citas programadas) ordenada cronológicamente.  
3. Puede modificar o eliminar servicios publicados directamente desde el panel.  
4. Puede responder mensajes de buscadores en tiempo real.

**Restricciones y validaciones:** 
1. Las citas pasadas no pueden ser editadas ni eliminadas, solo visualizadas como historial.


### • Requerimiento 8

**ID:** RFN-08  
**Nombre:** Acceso al perfil del prestador  
**Prioridad:** Media → Permite conocer la trayectoria completa y los servicios de un prestador, así como contactar. Es importante para la toma de decisión informada.

**Descripción:**  
El sistema deberá permitir que los usuarios con rol **“BUSCADOR”** accedan al perfil completo de un prestador, ya sea desde los resultados de búsqueda o desde la vista de un servicio.  
El perfil incluirá:  
- Descripción del prestador  
- Servicios publicados y sus detalles
- Agenda de disponibilidad  
- Valoración general  

El perfil también deberá permitir agendar un servicio o iniciar un chat.

**Criterios de aceptación:**
1. El usuario puede acceder al perfil desde resultados o desde la vista de servicio.  
2. Toda la información pública del prestador se muestra correctamente.  
3. El usuario puede ver y seleccionar botones como "Chatear".

**Restricciones y validaciones:**
1. El chat solo se puede iniciar si el buscador ha iniciado sesión y no ha sido bloqueado por el prestador previamente.
2. Los servicios inactivos o eliminados por el prestador no se mostrarán en el perfil.  
3. El perfil no puede ser accedido si el prestador ha sido suspendido o bloqueado por el sistema.  






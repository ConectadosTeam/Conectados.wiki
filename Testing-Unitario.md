Los tests unitarios para el backend se separaron por entidad en el backend. Actualmente se cuenta con un usuario (de tipo BUSCADOR o PRESTADOR) que puede contratar u ofrecer sus servicios (actividad que ofrece) mediante un acuerdo de horarios en una cita (que relaciona al BUSCADOR con el PRESTADOR y una instancia de tiempo) y luego del servicio puede emplear una reseña (es una reseña por cita agendada, si el BUSCADOR posteriormente tiene otra cita con un mismo PRESTADOR, este puede dejar otra reseña asociada a esa cita)
Con esto, se testean los métodos de:
* CitaServicesImpl
* ResenaServicesImpl
* ServicioServicesImpl
* UsuarioServicesImpl

Asignando una prueba de éxito en cada caso y de fallo (donde el sistema controladamente debiese enviar una excepción).

Para CitaServicesImpl:
| Nombre de test | Qué valida |
|----------|----------|
| crearCita_atributosOK_deberiaCrearCita()  | Se crea la cita con idPrestador y idBuscador y fecha válidas.  | 
| crearCita_atributosConflicto_deberiaLanzarExcepcion() | Crear una cita con categoría errónea debiese pasar a excepción y mensaje.| 
| obtenerCitaPorId_llamado_deberiaRetornarCitaExistente()   | Buscar una cita por id exitosa. |
| obtenerCitaPorId_noExiste_deberiaRetornarNull() | Buscar una cita por id inexistente. |
| actualizarCita_atributosValidos_deberiaActualizarCampos()   | Actualizar una cita con id existente la actualiza correctamente. |
| obtenerCitas_porBuscador_deberiaListarCitas() | Buscar las citas por id de usuario buscador. |
|obtenerCitas_porPrestador_deberiaListarCitas() | Buscar las citas por id de usuario prestador.|
| actualizarEstadosDeCitas_pasoFecha_deberiaActualizarPendientesACompletadas()| Citas pasadas deben ser marcadas como completadas.|



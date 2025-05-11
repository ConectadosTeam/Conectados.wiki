# Avance de Desarrollo Entrega 1


## Flujo de Acciones y Requerimientos Implementados

Durante el desarrollo de la aplicación **Conectados**, se abordaron flujos de interacción completos tanto para usuarios con rol **Buscador** como para usuarios con rol **Prestador**, permitiendo validar y avanzar en funcionalidades clave de la plataforma. A continuación, se detallan los flujos implementados y los requerimientos funcionales involucrados:


## Flujo del Usuario con Rol *BUSCADOR*

El recorrido del usuario con rol **BUSCADOR** en la plataforma comienza con el **registro o inicio de sesión**. Si aún no posee una cuenta, puede registrarse mediante un formulario donde ingresa su nombre, correo y contraseña, eligiendo explícitamente el rol de "Buscar servicios" ([RFN-01](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-1)). Esta acción habilita las funcionalidades correspondientes a su rol.

Una vez autenticado, el usuario accede a la vista principal desde donde puede **buscar servicios disponibles**. Utiliza filtros como nombre del servicio, categoría, zona de atención y rango de precios para refinar su búsqueda. El sistema entrega resultados que cumplen con los criterios seleccionados y muestra un mensaje informativo si no hay coincidencias ([RFN-03](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-3)).

Tras seleccionar un servicio, el usuario accede a su **vista detallada**, donde puede revisar toda la información del servicio, incluyendo su precio, zona de atención, disponibilidad del prestador, y reseñas anteriores de otros usuarios. Esta vista refuerza la confianza del usuario antes de decidir agendar ([RFN-04](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-4)).

Si el servicio le interesa, el usuario puede **agendar una cita** eligiendo una fecha y hora disponibles. El sistema valida que el horario esté libre y registra la cita tanto en su historial como en el del prestador. Ambas partes reciben una confirmación automática del agendamiento ([RFN-05](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-5)).

Una vez que la cita ha sido registrada, el usuario puede **gestionar su experiencia desde su panel personal**, donde visualiza sus citas pendientes y su historial de citas completadas o canceladas ([RFN-06](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-6)). Si cambia de opinión antes de la fecha programada, puede **cancelar la cita** directamente desde el panel, siempre que esta aún no haya ocurrido.

Luego de completar el servicio, el usuario tiene la opción de **calificar al prestador**, dejando una reseña sobre su experiencia. Esto contribuye al historial público del servicio y apoya a futuros usuarios en su proceso de decisión ([RFN-04](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-4), [RFN-06](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-6)).



## Flujo del Usuario con Rol *PRESTADOR*

El recorrido del usuario con rol **PRESTADOR** inicia con el **registro o inicio de sesión**. Si aún no posee una cuenta, puede registrarse mediante un formulario que, además de solicitar nombre, correo electrónico y contraseña, le exige completar su **profesión, disponibilidad horaria, zona de atención y una descripción general de los servicios que ofrece**. Esta información inicial permite habilitar las funcionalidades correspondientes a su perfil profesional ([RFN-01](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-1)).

Una vez autenticado, el prestador accede a su **panel personal**, que funciona como centro de operaciones. Desde allí puede gestionar sus servicios, revisar sus citas agendadas y modificar su información profesional cuando lo estime necesario ([RFN-07](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-7)).

Una de las funcionalidades principales del panel es la **creación y publicación de servicios**. Para ello, el prestador completa un formulario con campos como título, categoría, descripción, precio, zona de atención y, opcionalmente, una imagen representativa. Una vez publicado, el servicio queda visible para usuarios con rol Buscador en los resultados de búsqueda ([RFN-02](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-2)).

El prestador también puede **visualizar, editar o eliminar** los servicios que ha publicado previamente, manteniendo así actualizada su oferta en función de la demanda y disponibilidad ([RFN-07](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-7)).

Cuando un buscador agenda una cita, esta queda registrada automáticamente en el sistema y es visible en la **agenda del prestador**, accesible desde su panel. Las citas se ordenan cronológicamente y permiten llevar un control detallado de los servicios contratados ([RFN-05](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-5), [RFN-07](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-7)).

Posteriormente, una vez completado el servicio, el prestador puede **visualizar las calificaciones y reseñas** que los buscadores hayan dejado, lo que aporta retroalimentación sobre su desempeño. Esta funcionalidad está disponible parcialmente, pero permite ya una primera aproximación al historial de evaluación pública ([RFN-07](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-7)).

De este modo, el flujo del prestador abarca un ciclo completo: desde la creación de su cuenta, la publicación de servicios y la atención de citas, hasta la evaluación de su desempeño. Todo esto gestionado desde una única interfaz pensada para facilitar la autonomía y organización del profesional.


## Requerimientos Funcionales no Implementados

A continuación se presentan los requerimientos funcionales que respaldan los flujos anteriores. Aunque algunos aún requieren integración con otros módulos para estar completamente validados, se ha cumplido con el flujo principal descrito.

> Puedes revisar cada requerimiento en detalle más abajo en esta misma página.

- [RFN-01 – Registro de usuarios y selección de rol](#requerimiento-1)  
- [RFN-02 – Creación y publicación de servicios ofrecidos](#requerimiento-2)  
- [RFN-03 – Búsqueda de servicios con filtros](#requerimiento-3)  
- [RFN-04 – Visualización detallada de un servicio seleccionado](#requerimiento-4)  
- [RFN-05 – Agendamiento de servicios (citas)](#requerimiento-5)  
- [RFN-06 – Panel personal del usuario Buscador](#requerimiento-6)  
- [RFN-07 – Panel personal del usuario Prestador](#requerimiento-7)


## 🧩 Observaciones

- La implementación se realizó de manera modular, permitiendo el avance paralelo e independiente del frontend y backend.
- Se utilizaron ramas y control de versiones en GitHub, manteniendo un flujo de trabajo claro y organizado.
- Algunas funcionalidades avanzadas (como reseñas completas, validación cruzada, y notificaciones en tiempo real) están en desarrollo o pendientes de integración en próximas entregas.




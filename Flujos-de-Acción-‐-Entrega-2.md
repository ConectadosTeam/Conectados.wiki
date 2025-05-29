# Flujo de Acciones y Requerimientos Implementados

Durante el desarrollo de la aplicación **Conectados** en la entrega 2, se incorporaron nuevas funcionalidades que fortalecen la personalización, interacción y autonomía de los usuarios dentro del sistema. Se abordaron mejoras clave en los flujos de uso tanto para buscadores como prestadores, cubriendo aspectos como la edición de perfil, la visualización del perfil profesional, la comunicación directa y la flexibilidad en los roles. A continuación, se detallan los flujos implementados y los requerimientos funcionales involucrados:

## Flujo del Usuario con Rol *BUSCADOR*

El usuario con rol **BUSCADOR** mantiene el flujo básico de búsqueda y agendamiento desarrollado en la entrega anterior, pero ahora cuenta con funcionalidades adicionales que enriquecen su experiencia.

Al navegar por los resultados de búsqueda o al ingresar al detalle de un servicio, el buscador puede acceder al **perfil completo del prestador** ([RFN-08](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-8)). Esta vista incluye su descripción profesional, los servicios activos, la disponibilidad horaria y la valoración general obtenida mediante reseñas de otros usuarios.

Además, se ha habilitado un botón **“Contactar”** que redirige directamente a una conversación por **WhatsApp** con el prestador correspondiente ([RFN-10](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-10)). Esta solución permite una comunicación directa y rápida usando una plataforma familiar para la mayoría de los usuarios, evitando la necesidad de desarrollar un sistema de mensajería interna completo en esta etapa.

Asimismo, el buscador ahora puede ingresar a su panel personal y acceder a la opción **“Editar perfil”**, desde donde puede modificar su correo electrónico, contraseña y foto de perfil ([RFN-12](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-12)). Esta funcionalidad permite mantener actualizada su información de forma autónoma y segura, con validaciones adecuadas.

Finalmente, si el usuario desea ofrecer servicios además de buscar, puede cambiar su rol desde el panel personal a **Prestador**, accediendo al formulario correspondiente para completar su perfil profesional ([RFN-14](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-14)). Esta funcionalidad habilita ambos roles sin perder el historial ni la información anterior.

## Flujo del Usuario con Rol *PRESTADOR*

El usuario con rol **PRESTADOR** también se ha beneficiado de nuevas funcionalidades implementadas en esta entrega.

Desde su panel personal, ahora puede acceder a la sección **“Editar perfil”**, permitiéndole actualizar su correo, contraseña o imagen de perfil, con validaciones y confirmaciones visuales apropiadas ([RFN-12](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-12)).

Además, si el prestador desea también buscar servicios, puede acceder a la opción **“Cambiar rol”** y activar el rol de *Buscador*, accediendo así al flujo completo de búsqueda y agendamiento sin necesidad de crear una nueva cuenta ([RFN-14](https://github.com/ConectadosTeam/Conectados/wiki/Requerimientos#-requerimiento-14)).

De este modo, los prestadores ahora tienen mayor control sobre su información y mayor flexibilidad de uso, gestionando su identidad y roles desde una interfaz integrada.

## Requerimientos Funcionales Implementados (Entrega 2)

Los siguientes requerimientos fueron implementados total o parcialmente como parte de los flujos funcionales abordados en esta segunda entrega:

* **RFN-08** – Acceso al perfil del prestador  
* **RFN-10** – Chat interno entre usuarios (implementado vía redirección a WhatsApp)  
* **RFN-12** – Edición de perfil personal del usuario  
* **RFN-14** – Cambio de rol posterior al registro

## Requerimientos No Implementados (Pendientes)

Los siguientes requerimientos **no se abordaron en esta entrega** y están pendientes para próximas iteraciones:

* **RFN-09** – Notificaciones automáticas por eventos *(Aún no se genera ni muestra notificación automática en panel ni por correo)*  
* **RFN-13** – Panel de administración del sistema *(No se encuentra implementado el panel exclusivo para gestionar contenido y usuarios)*

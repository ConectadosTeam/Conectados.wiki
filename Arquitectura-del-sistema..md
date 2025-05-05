La arquitectura de conectados se basa en una estructura de tres capas.
*  **Frontend**: Interfaz de usuario desarrollada con React.
*  **Backend**: API REST construida con Spring Boot (Java).
*  **Base de datos**: Sistema de gestión de base de datos MySQL.
* **Despliegue**: Actualmente en entorno local con proyección a ser desplegado en la nube mediante AWS.

<u>Tecnologías utilizadas</u>
* Frontend: React + Vite + Tailwind CSS (en desarrollo)
* Backend: Java + Spring Boot
* Base de datos: MySQL (local)
* Testing:
* Despliegue: 
* Control de versiones: Git + GitHub
* Gestión de tareas: Jira + Slack

**Interacción en el sistema**
![CONECTADOS INF331](https://github.com/user-attachments/assets/504db6a1-95fd-4627-8d36-3d1be4a4397e)

** Flujo de comunicación. **
* Cliente: Interactúa con el frontend para buscar y agendar servicios, se comunica indirectamente con el backend vía HTTP.
* Prestador: Publica servicios, revisa solicitudes desde frontend.
* Backend: Expone endpoints REST organizados por entidades. Realiza validaciones, lógica de negocio, acceso a datos.
* Base de datos: Almacena inforamción persistente.





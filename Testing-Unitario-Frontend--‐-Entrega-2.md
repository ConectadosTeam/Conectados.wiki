# Tests Unitario - Frontend 

**13-05-2025: Tras finalizar las modificaciones de la entrega 1, queda pendiente completar los ajustes correspondientes en los casos de prueba.**

Este documento describe las pruebas automatizadas realizadas con **Jest + React Testing Library** en la aplicación **Conectados**.

---

## Cómo ejecutar las pruebas

Asegúrate de tener Jest y React Testing Library instalados. Puedes ejecutar todas las pruebas con:

```bash
npm test
```

También puedes correr un archivo específico, por ejemplo:

```bash
npm test CreateServicePage.test.jsx
```

Para ver la cobertura de pruebas:

```bash
npm test -- --coverage
```

---

### Pruebas en Componentes:

```
src/components/AvailabilityCalendar.test.jsx
  AvailabilityCalendar
    ✓ debe renderizar el título y los 7 días de la semana correctamente cuando no hay disponibilidad
    ✓ debe marcar los días correctos como disponibles (Sí y verde)
    ✓ debe mostrar todos los días como disponibles (Sí y verde) cuando se le pasa todos los índices
    ✓ debe mostrar todos los días como no disponibles (No y gris) cuando se le pasa un arreglo vacío
    ✓ el orden de los días en la prop availability no debe afectar el renderizado
    ✓ debe comportarse como si no hubiera disponibilidad si la prop availability es undefined o null
    ✓ debe mostrar el mensaje de horario habitual

src/components/CategoryList.test.jsx
  CategoryList
    ✓ debe renderizar todas las categorías definidas en el array
    ✓ cada enlace de categoría debe navegar a la URL de búsqueda correcta
    ✓ debe renderizar el ícono correcto para cada categoría
    ✓ el contenedor principal debe tener las clases CSS de grid correctas
    ✓ cada enlace de categoría debe tener las clases de estilo correctas

src/components/Footer.test.jsx
  Footer
    ✓ debe renderizar las secciones principales del footer: Conectados, Enlaces y Contacto
    ✓ debe renderizar el texto descriptivo de la sección "Conectados"
    ✓ debe renderizar los enlaces de navegación con las rutas correctas
    ✓ debe renderizar la información de contacto (email y teléfono)
    ✓ debe renderizar el texto de copyright con el año actual
    ✓ el footer debe tener la clase de fondo bg-gray-100

src/components/Header.test.jsx
  Header
    ✓ debe mostrar los enlaces "Iniciar Sesión" y "Registrarse" cuando el usuario no está autenticado
    ✓ debe tener un enlace a la página principal con el texto "Conectados"
    ✓ debe mostrar el enlace "Buscar Servicios" siempre
    ✓ debe navegar a /login al hacer clic en "Iniciar Sesión"
    ✓ debe navegar a /register al hacer clic en "Registrarse"
    ✓ debe mostrar enlaces de usuario autenticado (Mi Panel, Saludo, Cerrar Sesión) y no el selector de rol si tiene un solo rol
    ✓ debe navegar a /dashboard al hacer clic en "Mi Panel"
    ✓ debe llamar a logout y navegar a la página principal al hacer clic en "Cerrar Sesión"
    ✓ debe mostrar el selector de rol cuando el usuario tiene múltiples roles
    ✓ debe llamar a switchRole con el nuevo rol cuando se selecciona una opción en el combobox
    ✓ debe mostrar "Profesional" para el rol "PRESTADOR" y "Buscador" para otros roles en el selector

src/components/ProtectedRoute.test.jsx
  ProtectedRoute
    ✓ debe redirigir al usuario a /login si no está autenticado
    ✓ debe renderizar los componentes hijos si el usuario está autenticado

src/components/RequireRole.test.jsx
  RequireRole
    ✓ debe renderizar los componentes hijos cuando el rol activo coincide con el rol requerido
    ✓ debe redirigir a /login si rolActivo es null
    ✓ debe redirigir a /dashboard/rolactivo cuando el rol activo no coincide con el rol requerido
    ✓ la redirección debe usar la propiedad "replace" cuando rolActivo es diferente

src/components/RoleRedirector.test.jsx
  RoleRedirector
    ✓ should not redirect on the first render (initial mount)
    ✓ should redirect to the dashboard of the active role when rolActivo changes after first render
    ✓ should redirect to the dashboard of the new role when rolActivo changes subsequent times
    ✓ should not redirect if rolActivo is null/undefined after initial run and does not become a role
    ✓ should always use { replace: true } when redirecting

src/components/SearchBar.test.jsx
  SearchBar
    ✓ debe renderizar el campo de entrada de búsqueda y un botón "Buscar"
    ✓ debe actualizar el valor del input cuando el usuario escribe
    ✓ debe navegar a la página de resultados de búsqueda con la consulta correcta al enviar el formulario
    ✓ debe navegar a la búsqueda con una consulta vacía si el término de búsqueda está vacío
    ✓ debe aplicar la className personalizada pasada a través de las props al formulario

src/components/ServiceCard.test.jsx
  ServiceCard
    ✓ should render service name, description, category, and price
    ✓ should render the provider name and avatar
    ✓ should display the correct service image
    ✓ should use placeholder image when service.foto is null or undefined
    ✓ should use UI Avatars for provider image when service.prestador.imagen is null or undefined
    ✓ should render the "Ver detalles" link with the correct URL
    ✓ should apply the line-clamp-2 class to the description paragraph

src/components/TestimonialCard.test.jsx
  TestimonialCard
    ✓ should render the user name, testimonial text, and service name
    ✓ should display the user image from the testimonial object
    ✓ should use a placeholder image when userImage is null or undefined
    ✓ should display the correct number of filled stars based on the rating
    ✓ should display all 5 stars as filled for a 5-star rating
    ✓ should display all 5 stars as empty for a 0-star rating
```


### Pruebas en Contexto:

```
src/context/AuthContext.test.jsx
  AuthContext
    ✓ debería inicializarse con valores nulos si no hay nada en localStorage
    ✓ debería inicializarse con datos de localStorage si existen
    ✓ login debería establecer user, token, rolActivo y navegar
    ✓ logout debería limpiar user, token, rolActivo y navegar
    switchRole
      ✓ debería actualizar el rol activo y navegar al dashboard correcto si la API es exitosa
      ✓ debería mostrar una alerta si no hay usuario o token
      ✓ debería mostrar una alerta si la llamada a la API falla
    ✓ useEffect debería configurar el header de autorización cuando el token está presente
    ✓ useEffect debería eliminar el header de autorización cuando el token es nulo
```

### Pruebas en Paginas

```
src/pages/ServiceDetailPage.test.jsx
  ServiceDetailPage
    ✓ muestra el loader al inicio
    ✓ renderiza correctamente los datos del servicio 
    ✓ muestra mensaje si el servicio no existe 
    ✓ muestra modal si el usuario no está logueado 
    ✓ muestra errores si no se elige fecha u hora
    ✓ permite agendar servicio y muestra modal de éxito 

src/pages/ProProfilePage.test.jsx
  ProProfilePage
    ✓ muestra loader inicial
    ✓ renderiza los datos del profesional
    ✓ renderiza servicios ofrecidos 
    ✓ renderiza reseñas del profesional
    ✓ muestra mensaje si el profesional no existe 
    ✓ muestra mensajes si no hay servicios ni reseñas 

src/pages/EditServicePage.test.jsx
  EditServicePage
    ✓ redirige si el usuario no está logueado 
    ✓ redirige si el usuario no es profesional 
    ✓ redirige si el servicio no existe
    ✓ redirige si el servicio no pertenece al usuario
    ✓ renderiza el formulario con valores pre-cargados 
    ✓ muestra errores si el formulario está incompleto 
    ✓ actualiza el servicio y redirige 

src/pages/CreateServicePage.test.jsx
  CreateServicePage
    ✓ redirecciona si no hay usuario 
    ✓ redirecciona si el usuario no es profesional 
    ✓ renderiza el formulario correctamente si el usuario es profesional 
    ✓ muestra errores si se envía el formulario vacío 
    ✓ envía el formulario y redirige al dashboard 

src/pages/RegisterPage.test.jsx
  Página de Registro (RegisterPage)
    ✓ renderiza el formulario completo 
    ✓ muestra error si las contraseñas no coinciden al intentar enviar
    ✓ muestra error si el email ya está registrado al intentar enviar 
    ✓ abre el modal de términos y condiciones al hacer clic en el checkbox 
    ✓ abre el modal de términos y condiciones al hacer clic en el enlace de texto
    ✓ el botón 'Aceptar' en el modal está inicialmente deshabilitado 
    ✓ scrollear el contenido del modal habilita el botón 'Aceptar' 
    ✓ hacer clic en 'Aceptar' en el modal cierra el modal y acepta los términos 
    ✓ hacer clic en 'Cancelar' en el modal cierra el modal pero no acepta los términos 
    ✓ registra correctamente y redirige al dashboard después de aceptar los términos 
    ✓ muestra error y NO registra si los términos no están aceptados 

src/pages/RegisterProPage.test.jsx
  RegisterProPage
    ✓ renderiza todos los campos 
    ✓ muestra error si contraseñas no coinciden 
    ✓ muestra error si no se selecciona disponibilidad 
    ✓ muestra error si el email ya está registrado 
    ✓ registra correctamente y redirige a /pro-dashboard

src/pages/HomePage.test.jsx
  HomePage
    ✓ renderiza el título y el texto principal
    ✓ renderiza el botón 'Buscar Servicios' y 'Ofrecer mis Servicios'
    ✓ renderiza el componente SearchBar 
    ✓ renderiza secciones de Categorías, Destacados y Testimonios 
    ✓ renderiza al menos un servicio destacado
    ✓ renderiza al menos un testimonio 
    ✓ renderiza sección CTA para profesionales 

src/pages/SearchPage.test.jsx
  SearchPage
    ✓ renderiza el título y barra de búsqueda 
    ✓ muestra servicios filtrados por término de búsqueda
    ✓ filtra por categoría correctamente (70 ms)
    ✓ filtra por rango de precio (53 ms)
    ✓ muestra mensaje cuando no hay resultados (32 ms)
    ✓ restablece los filtros al hacer clic en 'Limpiar filtros' (86 ms)

src/pages/ProDashboard.test.jsx
  ProDashboard
    ✓ redirige a /login si no hay usuario
    ✓ redirige a /user-dashboard si no es profesional
    ✓ muestra servicios del profesional     
    ✓ cambia a pestaña de citas programadas y muestra la cita 
    ✓ muestra modal de confirmación al eliminar un servicio     
    ✓ elimina un servicio al confirmar desde el modal

src/pages/LoginPage.test.jsx
  LoginPage
    ✓ renderiza el formulario y enlaces
    ✓ muestra error si las credenciales son incorrectas 
    ✓ redirige a /pro-dashboard si el usuario es profesional
    ✓ redirige a /user-dashboard si el usuario es normal
```


Total General de Pruebas Unitarias Exitosas: 134 pruebas



## Errores de Testing y Soluciones Aplicadas

###Componente Header (Encabezado)

 - **Problema Inicial**: El Header mostraba opciones inconsistentes para usuarios autenticados y no autenticados. Por ejemplo, "Iniciar Sesión" seguía visible después de iniciar sesión, o "Mi Panel" aparecía para usuarios no logueados. Además, el selector de rol se mostraba siempre, incluso si el usuario solo tenía un rol, generando redundancia.

 - **Solución Clave**: Los casos de prueba TC-007 (autenticado con un solo rol) y TC-008 (autenticado con múltiples roles) obligaron a refinar la lógica de renderizado condicional. Ahora, el Header muestra dinámicamente las opciones relevantes al estado de autenticación y a la cantidad de roles del usuario, mejorando significativamente la experiencia de usuario.

Componente AvailabilityCalendar (Calendario de Disponibilidad)
 - **Problema Inicial**: Si la propiedad availability (que define los días disponibles) se pasaba como null o undefined en lugar de un arreglo vacío, el componente podía fallar o mostrar un estado inesperado.

 - **Solución Clave**: El caso de prueba TC-004 ("debe comportarse como si no hubiera disponibilidad si la prop availability es undefined o null") fue crucial. Se implementó una gestión robusta de la propiedad, asegurando que el calendario siempre renderice todos los días como "No disponibles" si la prop no es un arreglo válido, previniendo errores y garantizando un comportamiento predecible.

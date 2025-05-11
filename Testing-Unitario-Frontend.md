# Tests Unitario - Frontend 

Este documento describe las pruebas automatizadas realizadas con **Jest + React Testing Library** en la aplicación **Conectados**.

---

## Índice

- [Componentes](#componentes)
  - [AvailabilityCalendar](#availabilitycalendartestjsx)
  - [CategoryList](#categorylisttestjsx)
  - [ConfirmationModal](#confirmationmodaltestjsx)
  - [Footer](#footertestjsx)
  - [Header](#headertestjsx)
  - [SearchBar](#searchbartestjsx)
  - [ServiceCard](#servicecardtestjsx)
  - [TestimonialCard](#testimonialcardtestjsx)
- [Contextos](#contextos)
  - [AuthContext](#authcontexttestjsx)
- [Páginas](#páginas)
  - [CreateServicePage](#createservicepagetestjsx)
  - [EditServicePage](#editservicepagetestjsx)
  - [HomePage](#homepagetestjsx)
  - [LoginPage](#loginpagetestjsx)
  - [ProDashboard](#prodashboardtestjsx)
  - [ProProfilePage](#proprofilepagetestjsx)
  - [RegisterPage](#registerpagetestjsx)
  - [RegisterProPage](#registerpropagetestjsx)
  - [SearchPage](#searchpagetestjsx)
  - [ServiceDetailPage](#servicedetailpagetestjsx)
  - [UserDashboard](#userdashboardtestjsx)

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

## Componentes

### `AvailabilityCalendar.test.jsx`
- **Renderiza días de la semana:** Verifica que se muestren correctamente los nombres de los días.
- **Días disponibles:** Muestra "Sí" para los días incluidos en `availability`.
- **Días no disponibles:** Muestra "No" para los días restantes.
- **Nota informativa:** Se muestra el horario habitual.

### `CategoryList.test.jsx`
- **Renderizado:** Íconos, nombres y estructura visual correcta.
- **URLs:** Cada categoría debe apuntar a `/search?category=slug`.

### `ConfirmationModal.test.jsx`
- **Texto dinámico:** Renderiza título, mensaje y botones.
- **Acciones:** Ejecuta `onConfirm` y `onCancel` correctamente.
- **Estilo destructivo:** Cambia estilo si `isDestructive` es `true`.

### `Footer.test.jsx`
- **Secciones:** Contiene "Conectados", "Enlaces" y "Contacto".
- **Links:** Enlaces funcionales a inicio, búsqueda y registro.
- **Año dinámico:** Se actualiza automáticamente.

### `Header.test.jsx`
- **Navegación condicional:** Muestra opciones según sesión.
- **Logout:** Ejecuta `logout` y redirige.
- **Menú móvil:** Funciona correctamente en dispositivos pequeños.

### `SearchBar.test.jsx`
- **Renderizado básico:** Input + botón.
- **Interacción:** Cambio en input y envío con navegación.

### `ServiceCard.test.jsx`
- **Contenido:** Muestra título, categoría, descripción y precio.
- **Navegación:** Enlace hacia la vista del servicio.
- **Fallback de imágenes:** Usa placeholder si faltan.

### `TestimonialCard.test.jsx`
- **Datos visibles:** Nombre, comentario y servicio.
- **Estrellas:** Renderiza 5, coloreadas según `rating`.
- **Imagen del usuario:** Placeholder si no hay.

---

## Contextos

### `AuthContext.test.jsx`
- **Estado inicial:** Sin usuario si no hay nada en `localStorage`.
- **Login/Register:** Guardan usuario en contexto y `localStorage`.
- **Logout:** Limpia usuario y borra datos guardados.

---

## Páginas

### `CreateServicePage.test.jsx`
- **Autorización:** Redirige si el usuario no está autenticado o no es profesional.
- **Validación:** Muestra errores si el formulario está incompleto.
- **Creación:** Agrega un nuevo servicio y redirige a `/pro-dashboard`.

### `EditServicePage.test.jsx`
- **Acceso restringido:** Redirige si el usuario no es dueño del servicio.
- **Carga previa:** Muestra los datos cargados para edición.
- **Validación y edición:** Muestra errores y simula actualización con éxito.

### `HomePage.test.jsx`
- **Renderización:** Muestra sección de categorías, destacados y testimonios.
- **Navegación:** Los botones llevan a búsqueda y registro de profesionales.

### `LoginPage.test.jsx`
- **Formulario:** Valida credenciales correctas e incorrectas.
- **Redirección:** Según el tipo de usuario (cliente o profesional).

### `RegisterPage.test.jsx`
- **Validaciones:** Muestra error por contraseñas diferentes o email repetido.
- **Registro:** Simula registro exitoso y redirige a `/user-dashboard`.

### `RegisterProPage.test.jsx`
- **Validaciones:** Muestra errores por disponibilidad vacía o email repetido.
- **Registro:** Crea un usuario profesional y redirige a `/pro-dashboard`.

### `ProDashboard.test.jsx`
- **Tablas:** Renderiza servicios, citas y historial según la pestaña.
- **Eliminar:** Muestra modal de confirmación y elimina el servicio.

### `ProProfilePage.test.jsx`
- **Carga:** Muestra perfil, servicios y testimonios del profesional.
- **Fallbacks:** Indica si no hay servicios o testimonios.

### `SearchPage.test.jsx`
- **Filtros:** Aplica búsqueda, categoría y precio correctamente.
- **Resultados:** Muestra tarjetas o mensaje si no hay coincidencias.

### `ServiceDetailPage.test.jsx`
- **Carga:** Muestra información del servicio y proveedor.
- **Reserva:** Valida campos, simula reserva o exige login.

### `UserDashboard.test.jsx`
- **Tabs:** Muestra próximas, historial y canceladas.
- **Acciones:** Cancela o reprograma una reserva con formularios y validación.

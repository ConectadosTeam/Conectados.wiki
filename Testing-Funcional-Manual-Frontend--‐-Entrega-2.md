# Set de Pruebas Funcional Manual
**Aplicación:** Conectados App
**Módulo:** Frontend - Componentes UI
**Versión:** 1.0
**Fecha:** 10/05/2025
**Objetivo:** Verificar que los componentes de la interfaz de usuario de la aplicación **Conectados App** funcionen correctamente según lo esperado desde la perspectiva del usuario final, validando su comportamiento, interacción y contenido visual básico en distintos contextos (desktop y móvil).
**Componentes cubiertos:**
- Header
- Footer
- SearchBar
- Login
- Formulario general
- Botones
- ServiceCard
- CategoryList
- AvailabilityCalendar
- ConfirmationModal
- TestimonialCard
- **Citas Programadas (Buscador/Prestador)**
- **Cambiar Rol**

---

## Matriz de Casos de Prueba

| ID | Componente | Caso de prueba | Pasos | Resultado Esperado | Estado |
|----|------------|----------------|-------|---------------------|--------|
| TC-001 | Header | Mostrar menú móvil | 1. Cargar página<br>2. Reducir a vista móvil<br>3. Click en botón de menú | Se muestran enlaces “Servicios”, “Iniciar Sesión”, etc. | ✅ |
| TC-002 | Header | Enlace "Servicios" visible y sin duplicados en desktop | 1. Cargar página en modo desktop<br>2. Verificar existencia de enlace "Servicios" | Solo un enlace "Servicios" visible en modo desktop | ✅ |
| TC-003 | Footer | Footer visible con contenido legal o enlaces | 1. Ir al final de la página<br>2. Verificar texto o enlaces del footer | Footer renderizado correctamente | ✅ |
| TC-004 | SearchBar | Input visible y permite escribir | 1. Buscar “electricista”<br>2. Click en buscar | Input acepta texto, inicia búsqueda o imprime query | ✅ |
| TC-005 | Login | Renderizar campos de usuario y contraseña | 1. Ir a /login<br>2. Verificar inputs y botón | Inputs visibles, botón visible | ✅ |
| TC-006 | Login | Autenticación con campos vacíos | 1. Click en Login sin rellenar | Muestra error de validación | ✅ |
| TC-007 | Login | Autenticación válida | 1. Ingresar datos válidos<br>2. Click en Login | Redirige al dashboard | ✅ |
| TC-008 | Formulario | Validación de campos requeridos | 1. Enviar formulario vacío | No envía y muestra errores | ✅ |
| TC-009 | Botón | Ejecuta onClick correctamente | 1. Renderizar botón<br>2. Click en él | Se ejecuta la función | ✅ |
| TC-010 | ServiceCard | Muestra datos del servicio | 1. Renderizar tarjeta<br>2. Verificar datos | Información visible | ✅ |
| TC-011 | CategoryList | Renderiza categorías dinámicas | 1. Renderizar<br>2. Verificar ítems | Categorías visibles | ✅ |
| TC-012 | AvailabilityCalendar | Muestra fechas disponibles | 1. Abrir calendario<br>2. Navegar entre fechas | Fechas bien renderizadas | ✅ |
| TC-013 | ConfirmationModal | Se abre y ejecuta acción | 1. Abrir modal<br>2. Click en Aceptar | Ejecuta confirmación y se cierra | ✅ |
| TC-014 | TestimonialCard | Renderiza contenido del testimonial | 1. Renderizar tarjeta | Nombre y texto visibles | ✅ |
| TC-015 | Citas Programadas (Buscador) | Contactar Prestador vía WhatsApp (RFN-10) | 1. Iniciar sesión como Buscador.<br>2. Ir a "Citas Programadas".<br>3. Hacer clic en el botón de contacto de una cita agendada con un prestador que tiene número de teléfono registrado. | Se abre una nueva ventana o pestaña con el enlace a WhatsApp con el número del prestador precargado. | ✅ |
| TC-016 | Citas Programadas (Buscador) | Mensaje si Prestador no tiene número (RFN-10) | 1. Iniciar sesión como Buscador.<br>2. Ir a "Citas Programadas".<br>3. Hacer clic en el botón de contacto de una cita agendada con un prestador que NO tiene número de teléfono registrado. | El sistema muestra un mensaje indicando que el prestador no tiene su número registrado. | ✅ |
| TC-017 | Citas Programadas (Prestador) | Contactar Buscador vía WhatsApp (RFN-10) | 1. Iniciar sesión como Prestador.<br>2. Ir a "Citas Programadas".<br>3. Hacer clic en el botón de contacto de una cita agendada con un buscador que tiene número de teléfono registrado. | Se abre una nueva ventana o pestaña con el enlace a WhatsApp con el número del buscador precargado. | ✅ |
| TC-018 | Citas Programadas (Prestador) | Mensaje si Buscador no tiene número (RFN-10) | 1. Iniciar sesión como Prestador.<br>2. Ir a "Citas Programadas".<br>3. Hacer clic en el botón de contacto de una cita agendada con un buscador que NO tiene número de teléfono registrado. | El sistema muestra un mensaje indicando que el buscador no tiene su número registrado. | ✅ |
| TC-019 | Cambiar Rol (Buscador) | Cambiar a rol Prestador (RFN-14) | 1. Iniciar sesión como Buscador.<br>2. Acceder a la opción "Cambiar rol".<br>3. Seleccionar "Prestador". | El sistema redirige al formulario para completar el perfil profesional del prestador, manteniendo la información y el historial del usuario. | ✅ |
| TC-020 | Cambiar Rol (Prestador) | Cambiar a rol Buscador (RFN-14) | 1. Iniciar sesión como Prestador.<br>2. Acceder a la opción "Cambiar rol".<br>3. Seleccionar "Buscador". | El sistema activa el rol de Buscador y redirige al flujo de búsqueda y agendamiento, manteniendo la información y el historial del usuario. | ✅ |

---

## Reglas generales y Consideraciones
- Navegadores: Chrome, Firefox.
- Resoluciones: Desktop (≥1024px), Mobile (≤768px).
- Datos de prueba generados manualmente.
- No incluye pruebas de seguridad, accesibilidad ni rendimiento.
- Se asume autenticación funcional en backend.
- Tests ejecutados manualmente, no automatizados.

---

**Requerimientos No Implementados (Pendientes):**
- RFN-08 – Acceso al perfil del prestador
- RFN-12 – Edición de perfil personal del usuario
- RFN-09 – Notificaciones automáticas por eventos
- RFN-13 – Panel de administración del sistema
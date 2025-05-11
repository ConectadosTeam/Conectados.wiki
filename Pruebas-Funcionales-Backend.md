
## 1. Pruebas Funcionales – CRUD de Usuario

Se realizaron pruebas sobre los principales escenarios del endpoint de creación de usuarios. A continuación se detalla cada caso, con su resultado y observaciones.


### 🟢 Caso 1: Registro exitoso como **usuario BUSCADOR**

<img src="https://github.com/user-attachments/assets/ce35bb9f-37d9-4750-819f-786736663821" alt="Registro Buscador" width="500"/>

* **Entrada:** nombre, correo, contraseña
* **Rol seleccionado:** BUSCADOR
* **Resultado esperado:** 200 OK
* **Resultado obtenido:** ✅ 200 OK
* **Observación:** El usuario fue registrado correctamente con el rol BUSCADOR.

---

### 🟢 Caso 2: Registro exitoso como **usuario PRESTADOR**

<img src="https://github.com/user-attachments/assets/95f609e2-bf77-41e6-a410-56e89d083a64" alt="Registro Prestador" width="500"/>

* **Entrada:** nombre, correo, contraseña, zona, categoría, disponibilidad, descripción
* **Rol seleccionado:** PRESTADOR
* **Resultado esperado:** 200 OK
* **Resultado obtenido:** ✅ 200 OK
* **Observación:** El usuario fue registrado correctamente con datos adicionales asociados al rol PRESTADOR.

---

### 🔴 Caso 3: Intento de registrar usuario con **correo duplicado**

<img src="https://github.com/user-attachments/assets/37302f66-b34c-4a3a-9130-baf4203da0f0" alt="Error correo duplicado" width="500"/>

* **Entrada:** correo ya registrado previamente
* **Resultado esperado:** ❌ Rechazo con **409 Conflict** y mensaje de error
* **Resultado obtenido (inicialmente):** ⚠️ 200 OK *(incorrecto – usuario duplicado fue aceptado)*
* **Corrección aplicada:** Se ajustó la lógica de validación para controlar unicidad del correo.
* **Resultado actual:** ✅ 409 Conflict


---






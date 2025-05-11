
# Pruebas Funcionales 

Se realizaron pruebas sobre los principales escenarios de los distintos endpoints creados en el backend de Conectados. Sin embargo, no se ejecutó el CRUD completo de cada entidad. Solo se validaron los endpoints utilizados en los flujos funcionales implementados durante la Entrega 1 (por ejemplo, creación de usuarios, creación de servicios y agendamiento de citas).

A continuación se detallan los casos evaluados, junto con sus resultados y observaciones:


## 1. Pruebas entidad Usuarios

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

### caso 4: Obtener usuario por su id

<img src="https://github.com/user-attachments/assets/3eae9b69-dc23-4b75-a900-4d8a7e9c4099" alt="Error correo duplicado" width="500"/>

* **Resultado esperado:** 200 OK y el detalle completo del usuario asociado al id indicado.
* **Resultado obtenido:** ✅ 200 OK y el detalle completo del usuario asociado al id.
* **Observación:** Se obtienen correctamente los usuarios a partr de su id.

---

## 1. Pruebas entidad Servicios


### caso 1: Crear Servicio

<img src="https://github.com/user-attachments/assets/1f60599a-5981-490a-b417-1d226ef15611" alt="Error correo duplicado" width="500"/>

* **Entrada:** 
* **Resultado esperado:** 200 OK
* **Resultado obtenido:** ✅ 200 OK
* **Observación:** 










# Pruebas Funcionales

Se realizaron pruebas sobre los principales escenarios de los endpoints desarrollados en el backend de **Conectados**. No se ejecutó el CRUD completo de cada entidad. Solo se validaron los **endpoints utilizados directamente en los flujos funcionales** implementados durante la Entrega 1 (por ejemplo: registro de usuarios, creación de servicios y agendamiento de citas).

A continuación se detallan los casos evaluados, junto con sus resultados y observaciones:

## 1. Pruebas sobre la entidad **Usuario**

### 🟢 Caso 1: Registro exitoso como **usuario BUSCADOR**

<img src="https://github.com/user-attachments/assets/ce35bb9f-37d9-4750-819f-786736663821" alt="Registro Buscador" width="500"/>

* **Entrada:** nombre, correo, contraseña
* **Rol seleccionado:** BUSCADOR
* **Resultado esperado:** 200 OK
* **Resultado obtenido:** ✅ 200 OK
* **Observación:** El usuario fue registrado correctamente con el rol BUSCADOR y sin errores.

---

### 🟢 Caso 2: Registro exitoso como **usuario PRESTADOR**

<img src="https://github.com/user-attachments/assets/95f609e2-bf77-41e6-a410-56e89d083a64" alt="Registro Prestador" width="500"/>

* **Entrada:** nombre, correo, contraseña, zona, categoría, disponibilidad, descripción
* **Rol seleccionado:** PRESTADOR
* **Resultado esperado:** 200 OK
* **Resultado obtenido:** ✅ 200 OK
* **Observación:** El usuario fue registrado correctamente con los campos adicionales asociados a su rol.

---

### 🔴 Caso 3: Intento de registro con **correo duplicado**

<img src="https://github.com/user-attachments/assets/37302f66-b34c-4a3a-9130-baf4203da0f0" alt="Error correo duplicado" width="500"/>

* **Entrada:** correo ya registrado previamente
* **Resultado esperado:** ❌ 409 Conflict
* **Resultado obtenido (inicialmente):** ⚠️ 200 OK *(incorrecto – aceptó duplicado)*
* **Corrección aplicada:** Se agregó validación de unicidad para el campo `correo`.
* **Resultado actual:** ✅ 409 Conflict
* **Mensaje devuelto:**

  ```json
  {
    "message": "Ya existe una cuenta con este correo"
  }
  ```

---

### 🟢 Caso 4: Obtener usuario por su **ID**

<img src="https://github.com/user-attachments/assets/3eae9b69-dc23-4b75-a900-4d8a7e9c4099" alt="Obtener Usuario" width="500"/>

* **Entrada:** ID válido de un usuario existente
* **Resultado esperado:** 200 OK y detalle completo del usuario
* **Resultado obtenido:** ✅ 200 OK
* **Observación:** Se obtuvo correctamente el detalle del usuario según el ID consultado.

---

## 2. Pruebas sobre la entidad **Servicio**

---

### 🟢 Caso 1: Crear un servicio

<img src="https://github.com/user-attachments/assets/1f60599a-5981-490a-b417-1d226ef15611" alt="Crear servicio" width="500"/>

* **Entrada:** nombre, precio, zona de atención, descripción, imagen, categoría, ID del prestador
* **Resultado esperado:** 200 OK
* **Resultado obtenido:** ✅ 200 OK
* **Observación:** El servicio fue creado correctamente y quedó asociado al prestador correspondiente. Se validaron todos los campos obligatorios.

---


### 🟢 Caso 2: Editar un servicio

<img src="https://github.com/user-attachments/assets/1f60599a-5981-490a-b417-1d226ef15611" alt="Crear servicio" width="500"/>

* **Entrada:** nombre, precio, zona de atención, descripción, imagen, categoría, ID del prestador
* **Resultado esperado:** 200 OK
* **Resultado obtenido:** ✅ 200 OK
* **Observación:** El servicio fue creado correctamente y quedó asociado al prestador correspondiente. Se validaron todos los campos obligatorios.

---

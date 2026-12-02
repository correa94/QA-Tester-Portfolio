# Casos de Prueba - Aplicación Ecommerce

## 1. Inicio de Sesión (Autenticación de Usuario)

### TC-001 - Inicio de sesión con credenciales válidas

- **ID del Caso de Prueba:** TC-001
- **Módulo:** Inicio de Sesión
- **Escenario de Prueba:** Verificar que un usuario registrado pueda iniciar sesión correctamente.
- **Precondiciones:** El usuario debe tener una cuenta existente.
- **Datos de Prueba:**
  - Correo electrónico: testuser@gmail.com
  - Contraseña: Password123
- **Pasos de Prueba:**
  1. Abrir la aplicación Ecommerce.
  2. Navegar hasta la página de inicio de sesión.
  3. Ingresar una dirección de correo electrónico válida.
  4. Ingresar una contraseña válida.
  5. Hacer clic en el botón Iniciar Sesión.
- **Resultado Esperado:** El sistema debe autenticar al usuario y redirigirlo a la página principal.
- **Resultado Actual:** No ejecutado.
- **Estado:** No ejecutado.

### TC-002 - Inicio de sesión con contraseña incorrecta

- **ID del Caso de Prueba:** TC-002
- **Módulo:** Inicio de Sesión
- **Escenario de Prueba:** Verificar que el sistema rechace una contraseña incorrecta.
- **Precondiciones:** El usuario debe tener una cuenta existente.
- **Datos de Prueba:**
  - Correo electrónico: testuser@gmail.com
  - Contraseña: WrongPassword123
- **Pasos de Prueba:**
  1. Abrir la aplicación Ecommerce.
  2. Navegar hasta la página de inicio de sesión.
  3. Ingresar una dirección de correo electrónico válida.
  4. Ingresar una contraseña incorrecta.
  5. Hacer clic en el botón Iniciar Sesión.
- **Resultado Esperado:** El sistema debe rechazar el intento de inicio de sesión y mostrar un mensaje de error apropiado.
- **Resultado Actual:** No ejecutado.
- **Estado:** No ejecutado.

### TC-003 - Inicio de sesión con campos vacíos

- **ID del Caso de Prueba:** TC-003
- **Módulo:** Inicio de Sesión
- **Escenario de Prueba:** Verificar que el sistema impida iniciar sesión cuando los campos obligatorios están vacíos.
- **Precondiciones:** El usuario debe encontrarse en la página de inicio de sesión.
- **Datos de Prueba:**
  - Correo electrónico: Vacío
  - Contraseña: Vacía
- **Pasos de Prueba:**
  1. Abrir la aplicación Ecommerce.
  2. Navegar hasta la página de inicio de sesión.
  3. Dejar vacío el campo de correo electrónico.
  4. Dejar vacío el campo de contraseña.
  5. Hacer clic en el botón Iniciar Sesión.
- **Resultado Esperado:** El sistema debe impedir el inicio de sesión y mostrar mensajes de validación para los campos obligatorios.
- **Resultado Actual:** No ejecutado.
- **Estado:** No ejecutado.

:::writing{variant="document" id="62841"}
## 2. Registro de Usuarios (User Registration)

### TC-004 - Registro con datos válidos

- **ID del Caso de Prueba:** TC-004
- **Módulo:** Registro de Usuarios
- **Escenario de Prueba:** Verificar que un usuario pueda crear una cuenta ingresando datos válidos.
- **Precondiciones:** El usuario no debe tener una cuenta registrada previamente con ese correo electrónico.
- **Datos de Prueba:**
  - Nombre: Juan
  - Apellido: Pérez
  - Correo electrónico: juan.perez.test@gmail.com
  - Contraseña: Password123
- **Pasos de Prueba:**
  1. Abrir la aplicación Ecommerce.
  2. Navegar hasta la página de registro.
  3. Ingresar un nombre válido.
  4. Ingresar un apellido válido.
  5. Ingresar un correo electrónico válido.
  6. Ingresar una contraseña válida.
  7. Hacer clic en el botón Registrarse.
- **Resultado Esperado:** El sistema debe crear la cuenta correctamente y mostrar un mensaje de confirmación.
- **Resultado Actual:** No ejecutado.
- **Estado:** No ejecutado.

### TC-005 - Registro con correo electrónico inválido

- **ID del Caso de Prueba:** TC-005
- **Módulo:** Registro de Usuarios
- **Escenario de Prueba:** Verificar que el sistema rechace un correo electrónico con formato incorrecto.
- **Precondiciones:** El usuario debe encontrarse en la página de registro.
- **Datos de Prueba:**
  - Nombre: Juan
  - Apellido: Pérez
  - Correo electrónico: juanperez.gmail.com
  - Contraseña: Password123
- **Pasos de Prueba:**
  1. Abrir la aplicación Ecommerce.
  2. Navegar hasta la página de registro.
  3. Ingresar un nombre válido.
  4. Ingresar un apellido válido.
  5. Ingresar un correo electrónico con formato incorrecto.
  6. Ingresar una contraseña válida.
  7. Hacer clic en el botón Registrarse.
- **Resultado Esperado:** El sistema debe rechazar el correo electrónico y mostrar un mensaje indicando que el formato no es válido.
- **Resultado Actual:** No ejecutado.
- **Estado:** No ejecutado.

### TC-006 - Registro con campos obligatorios vacíos

- **ID del Caso de Prueba:** TC-006
- **Módulo:** Registro de Usuarios
- **Escenario de Prueba:** Verificar que el sistema impida registrar una cuenta cuando los campos obligatorios están vacíos.
- **Precondiciones:** El usuario debe encontrarse en la página de registro.
- **Datos de Prueba:**
  - Nombre: Vacío
  - Apellido: Vacío
  - Correo electrónico: Vacío
  - Contraseña: Vacía
- **Pasos de Prueba:**
  1. Abrir la aplicación Ecommerce.
  2. Navegar hasta la página de registro.
  3. Dejar todos los campos obligatorios vacíos.
  4. Hacer clic en el botón Registrarse.
- **Resultado Esperado:** El sistema debe impedir el registro y mostrar mensajes de validación para los campos obligatorios.
- **Resultado Actual:** No ejecutado.
- **Estado:** No ejecutado.
:::
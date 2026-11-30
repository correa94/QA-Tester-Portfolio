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
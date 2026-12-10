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

writing{variant="document" id="62841"}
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

## TC-007 - Visualizar catálogo de productos

**ID del caso de prueba:** TC-007

**Escenario:** Verificar que el catálogo de productos se visualice correctamente.

**Precondiciones:**
- La aplicación se encuentra disponible.
- El usuario puede acceder a la sección del catálogo de productos.

**Pasos de ejecución:**
1. Ingresar a la aplicación.
2. Navegar hasta la sección Catálogo de productos.
3. Verificar que se muestren los productos disponibles.
4. Comprobar que cada producto muestre su nombre, precio e imagen.

**Datos de prueba:** Productos disponibles en el catálogo.

**Resultado esperado:**
El catálogo debe mostrar correctamente los productos disponibles, incluyendo sus respectivos nombres, precios e imágenes.

**Resultado obtenido:** Pendiente de ejecución.

**Estado:** No ejecutado.

---

## TC-008 - Buscar un producto existente

**ID del caso de prueba:** TC-008

**Escenario:** Verificar que el usuario pueda buscar un producto existente en el catálogo.

**Precondiciones:**
- La aplicación se encuentra disponible.
- El catálogo contiene productos disponibles.

**Pasos de ejecución:**
1. Ingresar a la aplicación.
2. Navegar hasta la sección Catálogo de productos.
3. Ingresar el nombre de un producto existente en el campo de búsqueda.
4. Hacer clic en el botón de búsqueda.
5. Verificar los resultados obtenidos.

**Datos de prueba:** Nombre del producto: Mancuerna.

**Resultado esperado:**
La aplicación debe mostrar el producto que coincide con el criterio de búsqueda ingresado.

**Resultado obtenido:** Pendiente de ejecución.

**Estado:** No ejecutado.

---

## TC-009 - Buscar un producto inexistente

**ID del caso de prueba:** TC-009

Escenario: Verificar el comportamiento de la aplicación cuando se busca un producto que no existe en el catálogo.

Precondiciones:

La aplicación se encuentra disponible.

El catálogo de productos está habilitado.

Pasos de ejecución:

1. Ingresar a la aplicación.

2. Navegar hasta la sección Catálogo de productos.

3. Ingresar un nombre de producto que no exista en el catálogo.

4. Hacer clic en el botón de búsqueda.

5. Verificar el resultado de la búsqueda.

Datos de prueba: Nombre del producto: ProductoInexistente123.

Resultado esperado:
La aplicación debe mostrar un mensaje indicando que no se encontraron productos coincidentes con la búsqueda realizada.

Resultado obtenido: Pendiente de ejecución.

Estado: No ejecutado.

(Add product catalog test cases (TC-007 to TC-009))

## TC-010 - Agregar un producto al carrito

**ID del caso de prueba:** TC-010

**Escenario:** Verificar que el usuario pueda agregar correctamente un producto al carrito de compras.

**Precondiciones:**
- La aplicación se encuentra disponible.
- El catálogo de productos está habilitado.
- Existe al menos un producto disponible en stock.

**Pasos de ejecución:**
1. Ingresar a la aplicación.
2. Navegar hasta la sección Catálogo de productos.
3. Seleccionar un producto disponible.
4. Hacer clic en el botón "Agregar al carrito".
5. Acceder al carrito de compras.
6. Verificar que el producto seleccionado aparezca en el carrito.

**Datos de prueba:** Producto: Mancuerna.

**Resultado esperado:**
El producto seleccionado debe agregarse correctamente al carrito de compras y visualizarse con su nombre, precio y cantidad correspondiente.

**Resultado obtenido:** Pendiente de ejecución.

**Estado:** No ejecutado.

## TC-011 - Eliminar un producto del carrito

**ID del caso de prueba:** TC-011

**Escenario:** Verificar que el usuario pueda eliminar correctamente un producto del carrito de compras.

**Precondiciones:**
- La aplicación se encuentra disponible.
- El usuario tiene al menos un producto agregado al carrito.
- El carrito de compras está habilitado.

**Pasos de ejecución:**
1. Ingresar a la aplicación.
2. Acceder al carrito de compras.
3. Identificar el producto que se desea eliminar.
4. Hacer clic en el botón "Eliminar" o "Quitar del carrito".
5. Verificar que el producto haya sido eliminado.

**Datos de prueba:** Producto: Mancuerna.

**Resultado esperado:**
El producto seleccionado debe eliminarse correctamente del carrito y dejar de visualizarse en la lista de productos agregados.

**Resultado obtenido:** Pendiente de ejecución.

**Estado:** No ejecutado.

## TC-012 - Verificar el precio total del carrito

**ID del caso de prueba:** TC-012

**Escenario:** Verificar que el precio total del carrito se calcule correctamente según los productos agregados.

**Precondiciones:**
- La aplicación se encuentra disponible.
- El usuario tiene acceso al carrito de compras.
- Existen productos disponibles en el catálogo.

**Pasos de ejecución:**
1. Ingresar a la aplicación.
2. Navegar hasta la sección Catálogo de productos.
3. Seleccionar un producto y verificar su precio.
4. Agregar el producto al carrito.
5. Repetir el procedimiento con un segundo producto.
6. Acceder al carrito de compras.
7. Verificar que el importe total coincida con la suma de los precios de los productos agregados.

**Datos de prueba:**
- Producto 1: Mancuerna - $25.000.
- Producto 2: Barra - $30.000.
- Cantidad: 1 unidad de cada producto.
- Total esperado: $55.000.

**Resultado esperado:**
El carrito debe mostrar un importe total de $55.000, correspondiente a la suma de los precios de ambos productos.

**Resultado obtenido:** Pendiente de ejecución.

**Estado:** No ejecutado.


## TC-013 - Completar una compra correctamente

**ID del caso de prueba:** TC-013

**Escenario:** Verificar que el usuario pueda completar correctamente el proceso de compra.

**Precondiciones:**
- La aplicación se encuentra disponible.
- El usuario tiene al menos un producto agregado al carrito.
- El usuario se encuentra autenticado.
- El proceso de Checkout está habilitado.

**Pasos de ejecución:**
1. Ingresar a la aplicación.
2. Iniciar sesión con un usuario válido.
3. Acceder al carrito de compras.
4. Verificar que los productos seleccionados se encuentren en el carrito.
5. Hacer clic en el botón "Finalizar compra".
6. Completar los datos de envío y facturación solicitados.
7. Seleccionar un método de pago disponible.
8. Confirmar la compra.
9. Verificar que la aplicación muestre un mensaje de confirmación del pedido.

**Datos de prueba:**
- Usuario: usuario válido.
- Producto: Mancuerna.
- Cantidad: 1 unidad.
- Método de pago: Disponible en la aplicación.

**Resultado esperado:**
La aplicación debe procesar correctamente la compra y mostrar un mensaje de confirmación con los datos correspondientes al pedido.

**Resultado obtenido:** Pendiente de ejecución.

**Estado:** No ejecutado.


## TC-014 - Intentar comprar sin completar los datos obligatorios

**ID del caso de prueba:** TC-014

**Escenario:** Verificar que la aplicación impida finalizar una compra cuando faltan datos obligatorios.

**Precondiciones:**
- La aplicación se encuentra disponible.
- El usuario inició sesión correctamente.
- El usuario tiene al menos un producto agregado al carrito.
- El proceso de Checkout está habilitado.

**Pasos de ejecución:**
1. Ingresar a la aplicación.
2. Iniciar sesión con un usuario válido.
3. Acceder al carrito de compras.
4. Hacer clic en el botón "Finalizar compra".
5. Dejar vacío uno o más campos obligatorios del formulario de compra.
6. Intentar confirmar la compra.
7. Verificar el comportamiento de la aplicación.

**Datos de prueba:**
- Nombre: Campo vacío.
- Dirección de envío: Campo vacío.
- Código postal: Campo vacío.

**Resultado esperado:**
La aplicación debe impedir que se complete la compra y mostrar mensajes de validación indicando cuáles son los campos obligatorios que deben completarse.

**Resultado obtenido:** Pendiente de ejecución.

**Estado:** No ejecutado.



## TC-015 - Verificar el importe final de la compra

**ID del caso de prueba:** TC-015

**Escenario:** Verificar que el importe final de la compra se calcule correctamente durante el proceso de Checkout.

**Precondiciones:**
- La aplicación se encuentra disponible.
- El usuario inició sesión correctamente.
- El usuario tiene productos agregados al carrito.
- El proceso de Checkout está habilitado.

**Pasos de ejecución:**
1. Ingresar a la aplicación.
2. Iniciar sesión con un usuario válido.
3. Acceder al carrito de compras.
4. Verificar los productos y sus respectivos precios.
5. Hacer clic en el botón "Finalizar compra".
6. Revisar el resumen de la compra.
7. Verificar que el importe final coincida con la suma de los productos y los costos adicionales aplicables.

**Datos de prueba:**
- Producto 1: Mancuerna - $25.000.
- Producto 2: Barra - $30.000.
- Cantidad: 1 unidad de cada producto.
- Costo de envío: $0.
- Total esperado: $55.000.

**Resultado esperado:**
La aplicación debe mostrar un importe final de $55.000, correspondiente a la suma de ambos productos, sin diferencias en el cálculo.

**Resultado obtenido:** Pendiente de ejecución.

**Estado:** No ejecutado.



## TC-016 - Intentar agregar un producto sin stock

**ID del caso de prueba:** TC-016

**Escenario:** Verificar que el usuario no pueda agregar al carrito un producto que no tiene unidades disponibles.

**Precondiciones:**
- La aplicación se encuentra disponible.
- El catálogo de productos está habilitado.
- Existe un producto registrado con stock igual a cero.

**Pasos de ejecución:**
1. Ingresar a la aplicación.
2. Navegar hasta la sección Catálogo de productos.
3. Seleccionar un producto que no tenga unidades disponibles.
4. Intentar agregar el producto al carrito.
5. Verificar el comportamiento de la aplicación.

**Datos de prueba:**
- Producto: Mancuerna.
- Stock disponible: 0 unidades.

**Resultado esperado:**
La aplicación debe impedir que el producto se agregue al carrito y mostrar un mensaje indicando que no hay unidades disponibles.

**Resultado obtenido:** Pendiente de ejecución.

**Estado:** No ejecutado.


## TC-017 - Verificar que no se permitan cantidades negativas

**ID del caso de prueba:** TC-017

**Escenario:** Verificar que la aplicación no permita ingresar cantidades negativas de productos en el carrito de compras.

**Precondiciones:**
- La aplicación se encuentra disponible.
- El usuario tiene al menos un producto agregado al carrito.
- El carrito de compras está habilitado.

**Pasos de ejecución:**
1. Ingresar a la aplicación.
2. Acceder al carrito de compras.
3. Identificar un producto agregado.
4. Ubicar el campo correspondiente a la cantidad del producto.
5. Intentar ingresar un valor negativo, por ejemplo -1.
6. Confirmar el cambio o actualizar la cantidad.
7. Verificar el comportamiento de la aplicación.

**Datos de prueba:**
- Producto: Mancuerna.
- Cantidad ingresada: -1.

**Resultado esperado:**
La aplicación debe impedir el ingreso de cantidades negativas y mostrar un mensaje de validación o mantener la cantidad anterior sin modificarla.

**Resultado obtenido:** Pendiente de ejecución.

**Estado:** No ejecutado.



## TC-018 - Verificar que el carrito mantenga los productos al actualizar la página

**ID del caso de prueba:** TC-018

**Escenario:** Verificar que los productos agregados al carrito permanezcan después de actualizar la página.

**Precondiciones:**
- La aplicación se encuentra disponible.
- El usuario tiene al menos un producto agregado al carrito.
- El carrito de compras está habilitado.

**Pasos de ejecución:**
1. Ingresar a la aplicación.
2. Navegar hasta la sección Catálogo de productos.
3. Seleccionar un producto disponible.
4. Agregar el producto al carrito.
5. Acceder al carrito de compras.
6. Verificar que el producto aparezca correctamente.
7. Actualizar la página del navegador.
8. Volver a verificar el contenido del carrito.

**Datos de prueba:**
- Producto: Mancuerna.
- Cantidad: 1 unidad.

**Resultado esperado:**
El producto debe permanecer en el carrito después de actualizar la página, conservando su nombre, precio y cantidad.

**Resultado obtenido:** Pendiente de ejecución.

**Estado:** No ejecutado.
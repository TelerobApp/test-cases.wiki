Inicio de sesión - Validaciones

### Descripción:
Este caso de prueba verifica varias validaciones posibles durante el proceso de inicio de sesión en el sistema.

### Precondiciones:
El sistema web está en funcionamiento.
El usuario tiene una cuenta válida.

### Pasos:
1. **Navegación a la página de inicio de sesión:**
   - [x] Abrir el navegador web.
   - [x] Ingresar la URL del sistema.
   - [x] Verificar que se muestra la página de inicio de sesión.

2. **Validación de campos obligatorios:**
   - [x] Dejar en blanco el campo de nombre de usuario.
   - [x] Dejar en blanco el campo de contraseña.
   - [x] Intentar iniciar sesión con campos en blanco.

3. **Validación de credenciales inválidas:**
   - [x] Ingresar un nombre de usuario válido y una contraseña incorrecta.
   - [x] Ingresar un nombre de usuario incorrecto y una contraseña válida.
   - [x] Ingresar credenciales incorrectas que no estén registradas en el sistema.

4. **Validación de longitud del nombre de usuario y la contraseña:**
   - [x] Ingresar un nombre de usuario con más caracteres de lo permitido.
   - [x] Ingresar una contraseña con menos caracteres de lo permitido.
   - [x] Ingresar una contraseña con más caracteres de lo permitido.

5. **Validación de comportamiento al hacer clic en "Iniciar sesión":**
   - [x] Hacer clic en "Iniciar sesión" sin ingresar datos en los campos.
   - [x] Hacer clic en "Iniciar sesión" después de ingresar datos válidos.

### Resultados esperados:
- [x] Se muestran mensajes de error apropiados para cada validación fallida.
- [x] El usuario es redirigido a la página principal del sistema después de un inicio de sesión exitoso.

### Datos de entrada:
- Nombre de usuario: administrator
- Contraseña: Pa55w0rd

### Resultados obtenidos:
- [x] Se muestran mensajes de error adecuados para las validaciones fallidas.
- [x] El usuario es redirigido correctamente a la página principal del sistema después de un inicio de sesión exitoso.

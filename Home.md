### Título del caso de prueba:
Inicio de sesión - Validaciones

### Descripción:
Este caso de prueba verifica varias validaciones posibles durante el proceso de inicio de sesión en el sistema.

### Precondiciones:
El sistema web está en funcionamiento.
El usuario tiene una cuenta válida.

### Pasos:
1. **Navegación a la página de inicio de sesión:**
   - Abrir el navegador web.
   - Ingresar la URL del sistema.
   - Verificar que se muestra la página de inicio de sesión.

2. **Validación de campos obligatorios:**
   - Dejar en blanco el campo de nombre de usuario.
   - Dejar en blanco el campo de contraseña.
   - Intentar iniciar sesión con campos en blanco.

3. **Validación de credenciales inválidas:**
   - Ingresar un nombre de usuario válido y una contraseña incorrecta.
   - Ingresar un nombre de usuario incorrecto y una contraseña válida.
   - Ingresar credenciales incorrectas que no estén registradas en el sistema.

4. **Validación de longitud del nombre de usuario y la contraseña:**
   - Ingresar un nombre de usuario con más caracteres de lo permitido.
   - Ingresar una contraseña con menos caracteres de lo permitido.
   - Ingresar una contraseña con más caracteres de lo permitido.

5. **Validación de formato de correo electrónico (si aplica):**
   - Ingresar un correo electrónico sin el símbolo "@".
   - Ingresar un correo electrónico sin el dominio (por ejemplo, "usuario@").
   - Ingresar un correo electrónico con un formato inválido.

6. **Validación de comportamiento al hacer clic en "Iniciar sesión":**
   - Hacer clic en "Iniciar sesión" sin ingresar datos en los campos.
   - Hacer clic en "Iniciar sesión" después de ingresar datos válidos.

### Resultados esperados:
- Se muestran mensajes de error apropiados para cada validación fallida.
- El usuario es redirigido a la página principal del sistema después de un inicio de sesión exitoso.

### Datos de entrada (si es aplicable):
- Nombre de usuario: [nombre de usuario válido]
- Contraseña: [contraseña válida]

### Resultados obtenidos (opcional):
- Se muestran mensajes de error adecuados para las validaciones fallidas.
- El usuario es redirigido correctamente a la página principal del sistema después de un inicio de sesión exitoso.


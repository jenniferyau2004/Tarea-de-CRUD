# 📦 CRUD de Productos con Fetch, PHP OOP y MySQL

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)

## 🎓 Información académica

- **Universidad:** Universidad Tecnológica de Panamá
- **Facultad:** Ingeniería de Sistemas Computacionales
- **Asignatura:** Desarrollo Web
- **Estudiantes:** Alcibiades Chanis y Jennifer Yau
- **Grupo:** 1S3122
- **Instructora:** Ing. Irina Fong

## 📋 Descripción

Sistema web para la gestión de productos que permite registrar, consultar, modificar, buscar y eliminar registros almacenados en una base de datos MySQL. Utiliza programación orientada a objetos en PHP y Fetch API para intercambiar información entre el cliente y el servidor sin recargar toda la página.

## 🎯 Objetivo

Implementar las operaciones CRUD mediante PHP orientado a objetos, JavaScript y MySQL, aplicando validaciones y consultas preparadas para gestionar los productos de manera organizada y segura.

## ⚙️ Funcionalidades

- ➕ Registrar nuevos productos.
- 📋 Listar productos registrados.
- 🔍 Buscar productos.
- ✏️ Modificar productos existentes.
- 🗑️ Eliminar productos con confirmación.
- ✅ Validar datos desde el cliente y el servidor.
- 🔔 Mostrar notificaciones mediante SweetAlert2.

## 🛠️ Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| HTML5 | Estructura del formulario y la tabla. |
| Bootstrap | Diseño de la interfaz. |
| JavaScript | Validaciones y manejo de eventos. |
| Fetch API | Comunicación asíncrona con PHP. |
| FormData | Envío de datos del formulario. |
| PHP OOP | Lógica del sistema mediante clases y objetos. |
| PDO | Conexión y consultas preparadas a la base de datos. |
| MySQL | Almacenamiento de los productos. |
| JSON | Intercambio de respuestas entre cliente y servidor. |
| SweetAlert2 | Alertas y confirmaciones. |
| XAMPP / WampServer | Entorno de ejecución local. |

## 📁 Estructura del proyecto

```text
CRUD_Productos/
├── bd.sql
├── index.html
├── script.js
├── registrar.php
└── Modelo/
    ├── conexion.php
    └── Productos.php
```

| Archivo | Descripción |
|---|---|
| `bd.sql` | Crea la base de datos y la tabla de productos. |
| `index.html` | Contiene el formulario, la tabla y la búsqueda. |
| `script.js` | Maneja Fetch, FormData, switch y SweetAlert2. |
| `registrar.php` | Controlador que procesa las acciones y responde en JSON. |
| `Modelo/conexion.php` | Clase DB con PDO, patrón Singleton y métodos insertSeguro, updateSeguro, deleteSeguro y query. |
| `Modelo/Productos.php` | Clase Producto con métodos guardar, editar, buscar, listar, eliminar y validar. |

## 🗄️ Base de datos

- **Base de datos:** `productosdb`
- **Tabla:** `productos`
- **Archivo de instalación:** `bd.sql`

## 🔄 Funcionamiento del sistema

1. El usuario realiza una operación desde la interfaz.
2. JavaScript envía los datos mediante Fetch y FormData.
3. `registrar.php` identifica la acción utilizando `switch($accion)`.
4. La clase Producto procesa la operación y utiliza la clase DB para acceder a MySQL.
5. El servidor devuelve una respuesta JSON.
6. JavaScript procesa la respuesta y muestra el resultado al usuario.

## 📡 Formato de respuesta JSON

```json
{
  "success": true,
  "message": "...",
  "accion": "Guardar",
  "errors": {},
  "data": []
}
```

## 🔐 Validaciones y reglas de negocio

- Al registrar un producto, la cantidad mínima es **1**.
- Al modificar un producto, la cantidad mínima es **0**, lo que permite indicar que está agotado.
- El código de cada producto debe ser único.
- Los datos se validan tanto en JavaScript como en PHP.
- Se utilizan consultas preparadas mediante PDO para reducir el riesgo de inyección SQL.
- Se solicita confirmación antes de eliminar un producto.

## 🚀 Instalación y ejecución

1. Iniciar Apache y MySQL desde XAMPP o WampServer.
2. Abrir [phpMyAdmin](http://localhost/phpmyadmin/).
3. Importar el archivo `bd.sql`.
4. Copiar la carpeta `CRUD_Productos` en la ruta correspondiente:

   **XAMPP:**
   ```text
   C:\xampp\htdocs\CRUD_Productos
   ```

   **WampServer (ruta habitual):**
   ```text
   C:\wamp64\www\CRUD_Productos
   ```

5. Revisar las credenciales de MySQL en `Modelo/conexion.php` y modificarlas si es necesario.
6. Abrir el proyecto en el navegador:

   [http://localhost/CRUD_Productos/](http://localhost/CRUD_Productos/)

## 📚 Documentación de referencia

- [PHP](https://www.php.net/manual/es/)
- [MySQL](https://dev.mysql.com/doc/)
- [Fetch API](https://developer.mozilla.org/es/docs/Web/API/Fetch_API)
- [Bootstrap](https://getbootstrap.com/)
- [SweetAlert2](https://sweetalert2.github.io/)

## 📝 Conclusión

Este proyecto permite aplicar los conocimientos de desarrollo web, programación orientada a objetos y bases de datos mediante un sistema CRUD. La integración de Fetch API y PHP facilita la comunicación entre la interfaz y el servidor, mientras que las validaciones ayudan a mantener la integridad de los datos.

---

**Universidad Tecnológica de Panamá | Desarrollo Web | 2026**

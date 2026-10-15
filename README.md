# 🚌 Gestión de Autobuses – Lógica del Sistema

Aplicación de **consola en C#** que implementa la lógica de un sistema de gestión de autobuses: administración de flota, choferes y rutas, asignaciones entre ellos y venta de tickets.

## 📌 Descripción

Proyecto académico/introductorio que modela, mediante un menú interactivo, los procesos básicos de una empresa de transporte. Su objetivo es practicar la lógica de programación, el manejo de colecciones y el diseño de módulos funcionales en C#.

## ⚙️ Funcionalidades

| Módulo | Operaciones |
|---|---|
| **Autobuses** | Crear, editar, borrar y listar (marca, modelo, capacidad, placa). |
| **Choferes** | Agregar, editar, borrar y listar (nombre, apellido, teléfono). |
| **Rutas** | CRUD de rutas (ID, origen, destino, costo). |
| **Asignaciones** | Asignar chofer ↔ autobús ↔ ruta y consultar las asignaciones realizadas. |
| **Ventas** | Venta de tickets con cálculo de total y cambio, y listado de reservaciones. |

## 🏗️ Diseño

- **Entidades** modeladas con `struct`: `autobus`, `chofer`, `Ruta`, `asignar_autobuses`, `asignar_ruta` y `reservaciones`.
- **Almacenamiento en memoria** mediante `List<T>`: los datos se pierden al cerrar la aplicación.
- **Navegación por menús** jerárquicos (menú principal → submenús por módulo).
- **Métodos genéricos** de apoyo (`Agregar<T>`, `Editar<T>`, `Borrar<T>`, `Listar<T>`).
- Manejo de errores con `try/catch` en cada operación.

## 🛠️ Tecnologías

- C# / .NET (aplicación de consola)
- Visual Studio

## 🚀 Cómo ejecutarlo

1. Clona el repositorio:
```bash
   git clone https://github.com/Astra-Dev01/Gestion_de_Autobuses-Logica.git
```
2. Abre la solución o el archivo `Program.cs` en **Visual Studio** (o crea un proyecto de consola y copia el archivo).
3. Ejecuta con `F5` o con `dotnet run`.

## 🔮 Posibles mejoras

- Persistencia de datos (base de datos o archivos JSON).
- Separar la lógica en clases y capas (modelos, servicios, interfaz).
- Validación de entradas y de relaciones entre entidades (placas únicas, rutas existentes).
- Reemplazar la navegación con `goto` y llamadas recursivas al menú por bucles.
- Control de asientos disponibles por autobús y ruta.

## 👤 Autor

Desarrollado por [Astra-Dev01](https://github.com/Astra-Dev01).

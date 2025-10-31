-----

# Sistema de Gestión de Empleados y Legajos

Trabajo Práctico Integrador - Programación 2

## Descripción del Proyecto

Este Trabajo Práctico Integrador tiene como objetivo demostrar la aplicación práctica de los conceptos fundamentales de Programación Orientada a Objetos y Persistencia de Datos. El proyecto consiste en desarrollar un sistema completo de **gestión de empleados y legajos** que permita realizar operaciones **CRUD** (Crear, Leer, Actualizar, Eliminar) sobre estas entidades, implementando una arquitectura robusta y profesional.

## Objetivos Académicos

El desarrollo de este sistema permite aplicar y consolidar los siguientes conceptos clave de la materia:

1.  **Arquitectura en Capas (Layered Architecture)**
    * Implementación de separación de responsabilidades en 4 capas diferenciadas.
    * Capa de Presentación (Main/UI): Interacción con el usuario mediante consola.
    * Capa de Lógica de Negocio (**Service**): Validaciones y reglas de negocio.
    * Capa de Acceso a Datos (**DAO**): Operaciones de persistencia.
    * Capa de Modelo (**Models**): Representación de entidades del dominio.
2.  **Programación Orientada a Objetos**
    * Uso de herencia mediante clase abstracta **Base**.
    * Implementación de interfaces genéricas (**GenericDAO**, **GenericService**).
3.  **Persistencia de Datos con JDBC**
    * Conexión a base de datos MySQL mediante JDBC.
    * Consultas con **LEFT JOIN** para la relación **Empleado** (1) ↔ **Legajo** (1).
4.  **Patrones de Diseño**
    * **Soft Delete Pattern** (eliminación lógica de registros).
    * **DAO Pattern** y **Service Layer Pattern**.
5.  **Validación de Integridad de Datos**
    * Validación de unicidad (**DNI único por Empleado** y **Número de Legajo único**).
    * Implementación de **eliminación segura** para prevenir referencias huérfanas en la relación Empleado/Legajo.

## Funcionalidades Implementadas

El sistema permite gestionar dos entidades principales con las siguientes operaciones:

| Entidad | Operación | HU Asociada |
| :--- | :--- | :--- |
| **Empleado** | Crear, Listar, Actualizar, Eliminar (Soft Delete) | HU-001 a HU-004 |
| **Legajo** | Crear, Listar, Eliminar (Soft Delete) | HU-005 a HU-007 |
| **Coordinación** | Eliminar Legajo de forma segura (por Empleado) | HU-008 |

### Características Principales

* **Gestión de Empleados**: Crear, listar, actualizar y eliminar empleados con validación de DNI único.
* **Gestión de Legajos**: Administrar legajos de forma independiente o asociados a empleados.
* **Soft Delete**: Eliminación lógica que preserva la integridad de datos.
* **Validación Multi-capa**: Validaciones en capa de servicio y base de datos.
* **Transacciones**: Soporte para operaciones atómicas con rollback automático.

## Requisitos del Sistema

| Componente | Versión Requerida |
| :--- | :--- |
| Java JDK | 17 o superior |
| MySQL | 8.0 o superior |
| Gradle | 8.12 (incluido wrapper) |

### 1\. Configurar Base de Datos

Ejecutar el siguiente script SQL en MySQL:

```sql
CREATE DATABASE IF NOT EXISTS dbtpi3;
USE dbtpi3;

-- Nueva tabla: Legajos
CREATE TABLE legajos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    numero VARCHAR(50) NOT NULL UNIQUE,
    eliminado BOOLEAN DEFAULT FALSE
);

-- Nueva tabla: Empleados
CREATE TABLE empleados (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    dni VARCHAR(20) NOT NULL UNIQUE,
    legajo_id INT UNIQUE, -- Relación 1:1, debe ser UNIQUE
    eliminado BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (legajo_id) REFERENCES legajos(id)
);
```

### 3\. Configurar Conexión (Opcional)

*(Se mantiene la misma información, ya que la configuración JDBC es genérica)*

## Ejecución

*(Se mantiene la misma información, solo cambiando el contexto)*

## Uso del Sistema

### Menú Principal

```
========= MENU =========
1. Crear empleado
2. Listar empleados
3. Actualizar empleado
4. Eliminar empleado
5. Crear legajo
6. Listar legajos
7. Eliminar legajo por ID (ADVERTENCIA)
8. Eliminar legajo por ID de empleado (RECOMENDADO)
0. Salir
```

### Operaciones Disponibles

1.  **Crear Empleado**: Captura nombre, apellido y DNI. Permite agregar legajo opcionalmente. Valida DNI único.
2.  **Listar Empleados**: Muestra todos los empleados activos.
3.  **Actualizar Empleado**: Permite modificar nombre, apellido, DNI. Permite actualizar o agregar legajo.
4.  **Eliminar Empleado**: Eliminación lógica (soft delete).
5.  **Crear Legajo**: Crea legajo independiente (valida número único).
6.  **Listar Legajos**: Muestra todos los legajos activos.
7.  **Eliminar Legajo por ID**: ⚠️ **ADVERTENCIA**: Puede dejar referencias huérfanas.
8.  **Eliminar Legajo por Empleado (RECOMENDADO)**: ✅ Eliminación segura: Primero actualiza la referencia en empleado (`legajo_id = NULL`), luego elimina el legajo.

## Arquitectura

### Estructura en Capas

*(Se actualizan los nombres de las clases en las capas)*

```
┌─────────────────────────────────────┐
│     Main / UI Layer                 │
│  (Interacción con usuario)          │
│  AppMenu, MenuHandler, MenuDisplay  │
└───────────┬─────────────────────────┘
            │
┌───────────▼─────────────────────────┐
│     Service Layer                   │
│  (Lógica de negocio y validación)   │
│  EmpleadoServiceImpl                │
│  LegajoServiceImpl                  │
└───────────┬─────────────────────────┘
            │
┌───────────▼─────────────────────────┐
│     DAO Layer                       │
│  (Acceso a datos)                   │
│  EmpleadoDAO, LegajoDAO             │
└───────────┬─────────────────────────┘
            │
┌───────────▼─────────────────────────┐
│     Models Layer                    │
│  (Entidades de dominio)             │
│  Empleado, Legajo, Base             │
└─────────────────────────────────────┘
```

### Componentes Principales

* **Models/**: `Base.java`, **`Empleado.java`** (nombre, apellido, dni, legajo), **`Legajo.java`** (numero).
* **Dao/**: `GenericDAO<T>`, **`EmpleadoDAO`** (implementación con LEFT JOIN), **`LegajoDAO`**.
* **Service/**: `GenericService<T>`, **`EmpleadoServiceImpl`** (validaciones de empleado y coordinación con legajos), **`LegajoServiceImpl`** (validaciones de legajo).
* `PersonaDAO` y `DomicilioDAO` **eliminados**.

## Modelo de Datos

*(Se actualiza el diagrama y las reglas)*

```
┌────────────────────┐          ┌──────────────────┐
│     empleados      │          │     legajos      │
├────────────────────┤          ├──────────────────┤
│ id (PK)            │          │ id (PK)          │
│ nombre             │          │ numero (UNIQUE)  │
│ apellido           │          │ eliminado        │
│ dni (UNIQUE)       │          └──────────────────┘
│ legajo_id (FK)     │──────┐
│ eliminado          │      │
└────────────────────┘      │
                            │
                            └──▶ Relación 0..1 (1:1)
```

### Reglas:

* Un **Empleado** puede tener **0 o 1 Legajo**.
* **DNI** de Empleado es único.
* **Número de Legajo** es único.
* La FK `legajo_id` es **única** (relación 1:1) y puede ser **NULL**.

## Reglas de Negocio Principales

* **DNI único**: No se permiten empleados con DNI duplicado.
* **Número de Legajo único**: No se permiten legajos con números duplicados.
* **Campos obligatorios**: Nombre, apellido y DNI son requeridos para empleado.
* **Eliminación segura de legajo**: Usar opción 8 (por empleado) en lugar de opción 7 (por ID).

*(El resto de las secciones ("Solución de Problemas", "Limitaciones Conocidas", etc.) se mantienen igual, ya que describen aspectos genéricos de la arquitectura JDBC que no cambian).*#   T P I P R O G R A M 2  
 #   T P I P R O G R A M 2  
 
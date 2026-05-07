# Catálogo de Productos — Unidad 11

**Refactorización con SOLID, DAO/DTO y @ControllerAdvice**
Programación Web · Ingeniería de Sistemas UDES 2026

---

## Objetivo

Refactorizar una aplicación Spring Boot aplicando los principios **SOLID** (SRP y DIP),
los patrones **DAO** y **DTO** para separar capas, una **Factory** para la construcción de
objetos de respuesta, y un manejador global de excepciones con **@RestControllerAdvice**
que retorna errores estandarizados.

---

## Tecnologías

| Tecnología        | Versión  |
|-------------------|----------|
| Java              | 21       |
| Spring Boot       | 3.2.5    |
| Maven             | 3.9.x    |
| H2 (en memoria)   | Runtime  |
| Bean Validation   | Jakarta  |
| Spring Data JPA   | incluido |

---

## Arquitectura en capas

```
Cliente HTTP
     │
     ▼
┌─────────────────────────┐
│   ProductoController    │  ← HTTP mapping, validación de entrada
│   (controller/)         │     depende de ProductoService (DIP)
└────────────┬────────────┘
             │  ProductoService (interfaz)
             ▼
┌─────────────────────────┐
│  ProductoServiceImpl    │  ← Lógica de negocio (SRP)
│  (service/)             │     usa ProductoFactory y ProductoRepository
└──────┬─────────┬────────┘
       │         │
       ▼         ▼
┌──────────┐  ┌──────────────────────┐
│ Producto │  │  ProductoRepository  │  ← DAO (JpaRepository)
│ Factory  │  │  (repository/)       │
│(factory/)│  └──────────┬───────────┘
└──────────┘             │
       │                 ▼
       │        ┌─────────────────┐
       │        │   Producto      │  ← Entidad JPA (entity/)
       │        │   (H2 en mem.)  │
       │        └─────────────────┘
       │
  ┌────┴──────────────────┐
  │  ProductoRequestDTO   │  ← Entrada (dto/)
  │  ProductoResponseDTO  │  ← Salida  (dto/)
  └───────────────────────┘

Errores centralizados:
┌────────────────────────────────┐
│  GlobalExceptionHandler        │  ← @RestControllerAdvice
│  RecursoNoEncontradoException  │     retorna ApiError (status, error,
│  ApiError                      │     mensaje, timestamp, path)
│  (exception/)                  │
└────────────────────────────────┘
```

---

## Estructura del proyecto

```
castellanos-post1-u11/
├── src/
│   └── main/
│       ├── java/com/empresa/catalogo/
│       │   ├── CatalogoApplication.java
│       │   ├── controller/
│       │   │   └── ProductoController.java
│       │   ├── service/
│       │   │   ├── ProductoService.java        ← interfaz (DIP)
│       │   │   └── ProductoServiceImpl.java
│       │   ├── repository/
│       │   │   └── ProductoRepository.java     ← DAO
│       │   ├── dto/
│       │   │   ├── ProductoRequestDTO.java     ← entrada con validaciones
│       │   │   └── ProductoResponseDTO.java    ← salida sin campos sensibles
│       │   ├── entity/
│       │   │   └── Producto.java
│       │   ├── factory/
│       │   │   └── ProductoFactory.java        ← conversión Entidad ↔ DTOs
│       │   └── exception/
│       │       ├── ApiError.java
│       │       ├── GlobalExceptionHandler.java ← @RestControllerAdvice
│       │       └── RecursoNoEncontradoException.java
│       └── resources/
│           └── application.properties
├── capturas/                                   ← evidencia de checkpoints
├── pom.xml
└── README.md
```

---

## Prerrequisitos

- Java 21 instalado (`java -version`)
- Maven 3.9.x instalado (`mvn -version`)
- Conexión a internet (primera ejecución descarga dependencias)

---

## Ejecución paso a paso

```bash
# 1. Clonar el repositorio
git clone https://github.com/KeiverJ/castellanos-post1-u11.git
cd castellanos-post1-u11

# 2. Compilar (Checkpoint 1)
mvn compile

# 3. Iniciar la aplicación (Checkpoint 2)
mvn spring-boot:run
```

La aplicación queda disponible en `http://localhost:8080`.

---

## Endpoints

| Método   | URL                     | Descripción                          | Status OK |
|----------|-------------------------|--------------------------------------|-----------|
| `GET`    | `/api/productos`        | Lista productos activos              | 200       |
| `GET`    | `/api/productos/{id}`   | Busca producto por id                | 200 / 404 |
| `POST`   | `/api/productos`        | Crea un producto nuevo               | 201       |
| `DELETE` | `/api/productos/{id}`   | Elimina un producto                  | 204 / 404 |

### Ejemplo — POST exitoso (Checkpoint 2)

```bash
curl -X POST http://localhost:8080/api/productos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Laptop","precio":3500000,"categoria":"ELECTRONICA"}'
```

Respuesta `201 Created`:

```json
{
  "id": 1,
  "nombre": "Laptop",
  "precio": 3500000.0,
  "categoria": "ELECTRONICA"
}
```

### Ejemplo — GET 404 (Checkpoint 3)

```bash
curl http://localhost:8080/api/productos/999
```

Respuesta `404 Not Found`:

```json
{
  "status": 404,
  "error": "Not Found",
  "mensaje": "Producto con id 999 no encontrado.",
  "timestamp": "2026-05-07 02:00:00",
  "path": "/api/productos/999"
}
```

### Ejemplo — POST inválido 400 (Checkpoint 3)

```bash
curl -X POST http://localhost:8080/api/productos \
  -H "Content-Type: application/json" \
  -d '{}'
```

Respuesta `400 Bad Request`:

```json
{
  "status": 400,
  "error": "Bad Request",
  "mensaje": "nombre: El nombre es obligatorio; precio: El precio debe ser mayor a cero",
  "timestamp": "2026-05-07 02:00:00",
  "path": "/api/productos"
}
```

---

## Principios SOLID aplicados

| Principio | Clase(s)                                          | Evidencia                                                      |
|-----------|---------------------------------------------------|----------------------------------------------------------------|
| **SRP**   | `ProductoController`, `ProductoServiceImpl`, `ProductoFactory` | Cada clase tiene una única responsabilidad bien delimitada |
| **DIP**   | `ProductoController` → `ProductoService` (interfaz) | El controlador nunca importa `ProductoServiceImpl` directamente |

---

## Patrones implementados

| Patrón      | Implementación                                                          |
|-------------|-------------------------------------------------------------------------|
| **DAO**     | `ProductoRepository extends JpaRepository` — acceso a datos abstraído  |
| **DTO**     | `ProductoRequestDTO` (entrada) / `ProductoResponseDTO` (salida)         |
| **Factory** | `ProductoFactory` — conversión centralizada Entidad ↔ DTOs             |

---

## Manejo de excepciones

`GlobalExceptionHandler` (`@RestControllerAdvice`) intercepta:

| Handler                           | Excepción                          | HTTP |
|-----------------------------------|------------------------------------|------|
| `handleNotFound`                  | `RecursoNoEncontradoException`     | 404  |
| `handleValidation`                | `MethodArgumentNotValidException`  | 400  |
| `handleGeneral`                   | `Exception` (cualquier otra)       | 500  |

Todas retornan un `ApiError` con: `status`, `error`, `mensaje`, `timestamp`, `path`.

---

## Evidencia de checkpoints

Las capturas se encuentran en la carpeta `/capturas/`:

| Checkpoint | Archivo                          | Descripción                                          |
|------------|----------------------------------|------------------------------------------------------|
| 1          | `capturas/checkpoint1-compile.png`  | `mvn compile` sin errores                         |
| 2          | `capturas/checkpoint2-post201.png`  | POST exitoso con body y respuesta 201             |
| 3a         | `capturas/checkpoint3-get404.png`   | GET `/api/productos/999` → 404 con ApiError       |
| 3b         | `capturas/checkpoint3-post400.png`  | POST vacío → 400 con mensajes de validación       |

---

## Decisiones técnicas

| Decisión                    | Justificación                                                              |
|-----------------------------|----------------------------------------------------------------------------|
| H2 en memoria               | Simplifica el laboratorio: sin instalación de BD externa                  |
| Inyección por constructor   | Permite inmutabilidad, facilita tests y es la práctica recomendada de Spring |
| `toList()` en lugar de `collect(Collectors.toList())` | Java 16+, código más limpio    |
| `@RestControllerAdvice`     | Combina `@ControllerAdvice` + `@ResponseBody` sin configuración extra      |

---

## Solución de problemas frecuentes

| Síntoma                              | Causa probable                    | Solución                              |
|--------------------------------------|-----------------------------------|---------------------------------------|
| Puerto 8080 ocupado                  | Otro proceso usando el puerto     | `server.port=8081` en properties      |
| `mvn` no reconocido                  | Maven no está en el PATH          | Agregar `M2_HOME/bin` al PATH         |
| H2 Console no abre                   | `spring.h2.console.enabled=false` | Verificar el properties               |
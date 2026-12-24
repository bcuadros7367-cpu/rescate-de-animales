# Sistema de Control de Rescate de Animales

## Información académica

- **Universidad:** Universidad Técnica de Manabí
- **Facultad:** Ciencias Informáticas
- **Carrera:** Tecnologías de la Información
- **Asignatura:** Desarrollo de Sistemas Informáticos
- **Unidad:** IV - Desarrollo de sistemas y uso de bases de datos
- **Actividad:** 8 - Resolución de ejercicios
- **Estudiante:** Byron Alexander Cuadros Zambrano
- **Docente:** Ing. Jorge Zambrano Cedeño, Mg.
- **Periodo académico:** Septiembre 2026 - Enero 2027

## 1. Descripción del proyecto

El Sistema de Control de Rescate de Animales es una aplicación
orientada a la gestión de los ingresos de animales rescatados,
permitiendo registrar, consultar, actualizar y eliminar expedientes
mediante una API REST.

El backend se desarrolló utilizando Node.js, Express y MongoDB,
siguiendo una arquitectura modular que facilita el mantenimiento
y la integración posterior con una aplicación frontend.

## 2. Objetivo

Desarrollar un servicio web que permita gestionar la información
de animales rescatados mediante operaciones CRUD, garantizando
la persistencia de los datos y la validación de la información.

## 3. Tecnologías utilizadas

| Tecnología | Versión | Función |
|---|---|---|
| Node.js | 24.15.0 | Entorno de ejecución |
| npm | 11.12.1 | Gestión de dependencias |
| Express | 5.3.0 | Desarrollo de la API REST |
| MongoDB | Community | Base de datos documental |
| Mongoose | 9.13.6 | Modelado y conexión a MongoDB |
| CORS | 2.8.6 | Comunicación entre diferentes orígenes |
| Dotenv | 18.0.10 | Variables de entorno |
| Nodemon | 3.1.14 | Reinicio automático del servidor |
| Postman | - | Pruebas de la API REST |
| Git y GitHub | - | Control de versiones |
├── docs/
│   └── capturas/
│       ├── delete.png
│       ├── get.png
│       ├── mongo.png
│       ├── post.png
│       ├── put.png
│       └── servidor.png
## 4. Estructura del proyecto

```text
rescate-de-animales/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── database.js
│   │   ├── controllers/
│   │   │   └── rescateController.js
│   │   ├── models/
│   │   │   └── Rescate.js
│   │   ├── routes/
│   │   │   └── rescateRoutes.js
│   │   └── index.js
│   ├── .env.example
│   ├── package.json
│   └── package-lock.json
├── docs/
│   └── capturas/
│       ├── delete.png
│       ├── get.png
│       ├── mongo.png
│       ├── post.png
│       ├── put.png
│       └── servidor.png
├── .gitignore
└── README.md
```

## 5. Requisitos previos

Para ejecutar el proyecto se requiere disponer de las siguientes
herramientas instaladas.

- Node.js y npm.
- MongoDB Community Server.
- Git.
- MongoDB Compass (opcional).
- Postman (opcional).

## 6. Instalación y configuración

### 6.1. Clonar el repositorio

```bash
git clone https://github.com/bcuadros7367-cpu/rescate-de-animales.git
```

### 6.2. Ingresar al proyecto

```bash
cd rescate-de-animales
```

### 6.3. Seleccionar la rama del backend

```bash
git switch feature/backend-api
```

### 6.4. Ingresar al backend

```bash
cd backend
```

### 6.5. Instalar las dependencias

```bash
npm ci
```

### 6.6. Configurar las variables de entorno

Crear el archivo .env a partir del archivo de ejemplo
utilizando Git Bash.

```bash
cp .env.example .env
```

El archivo debe contener la siguiente configuración.

```env
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/rescate_animales
```

### 6.7. Configurar MongoDB

Verificar que el servicio MongoDB se encuentre en ejecución.

- Servidor: localhost
- Puerto: 27017
- Base de datos: rescate_animales
- Colección: rescates

La colección puede crearse desde MongoDB Compass o mediante
el modelo de Mongoose al ejecutar la aplicación.

### 6.8. Ejecutar el servidor

Modo desarrollo:

```bash
npm run dev
```

Modo normal:

```bash
npm start
```

El servidor estará disponible en:

http://localhost:3000

## 7. Modelo de datos

La colección rescates contiene los siguientes atributos.

| Atributo | Tipo | Descripción |
|---|---|---|
| _id | ObjectId | Identificador único |
| titulo | String | Título del expediente |
| descripcion | String | Descripción del rescate |
| categoria | String | Clasificación del animal |
| urgencia | String | Nivel de prioridad |
| estado | String | Estado actual del animal |
| createdAt | Date | Fecha de creación |
| updatedAt | Date | Fecha de actualización |

### Categorías permitidas

- Perro
- Gato
- Silvestre

### Niveles de urgencia

- Alta
- Media
- Baja

### Estados permitidos

- Rescatado
- En Tratamiento
- En Adopción
- Adoptado

## 8. Documentación de la API REST

URL base: http://localhost:3000

| Método | Endpoint | Descripción |
|---|---|---|
| GET | /rescates | Obtener todos los rescates |
| GET | /rescates/:id | Consultar un rescate por ID |
| POST | /rescates | Registrar un rescate |
| PUT | /rescates/:id | Actualizar un rescate |
| DELETE | /rescates/:id | Eliminar un rescate |

### 8.1. Registrar un rescate

**POST** `/rescates`

Content-Type: application/json

```json
{
    "titulo": "Perro herido en la vía pública",
    "descripcion": "Perro encontrado con una lesión en la pata delantera.",
    "categoria": "Perro",
    "urgencia": "Alta",
    "estado": "Rescatado"
}
```

Respuesta esperada: 201 Created.

### 8.2. Listar todos los rescates

**GET** `/rescates`

Devuelve un arreglo JSON con los registros existentes,
ordenados desde el más reciente.

Respuesta esperada: 200 OK.

### 8.3. Consultar un rescate por identificador

**GET** `/rescates/:id`

Reemplazar :id por el identificador generado por MongoDB.

Respuesta esperada: 200 OK.

### 8.4. Actualizar un rescate

**PUT** `/rescates/:id`

```json
{
    "urgencia": "Media",
    "estado": "En Tratamiento"
}
```

Respuesta esperada: 200 OK.

### 8.5. Eliminar un rescate

**DELETE** `/rescates/:id`

Elimina el documento correspondiente al identificador recibido.

Respuesta esperada: 200 OK.

## 9. Manejo de errores y validaciones

El sistema incorpora validaciones mediante Mongoose para
controlar los campos obligatorios y los valores permitidos.

| Código HTTP | Descripción |
|---|---|
| 200 | Solicitud procesada correctamente |
| 201 | Registro creado correctamente |
| 400 | Datos o identificador incorrectos |
| 404 | Registro o ruta inexistente |
| 500 | Error interno del servidor |

Ejemplo de respuesta ante una categoría incorrecta:

```json
{
    "mensaje": "Datos no válidos",
    "errores": [
        "Categoría no válida"
    ]
}
```

## 10. Pruebas de funcionamiento

Las pruebas se realizaron mediante Postman y MongoDB Compass,
verificando las operaciones CRUD y la persistencia de los datos.

| Prueba | Código HTTP | Resultado |
|---|---|---|
| Registro de animales | 201 Created | Exitoso |
| Consulta general | 200 OK | Exitoso |
| Consulta por identificador | 200 OK | Exitoso |
| Actualización de registros | 200 OK | Exitoso |
| Eliminación de registros | 200 OK | Exitoso |
| Validación de categorías | 400 Bad Request | Exitoso |
| Registro inexistente | 404 Not Found | Exitoso |

### 10.1. Ejecución del servidor

Conexión del servidor Express con la base de datos MongoDB.

![Servidor](docs/capturas/servidor.png)

### 10.2. Registro de un rescate (POST)

Creación de un expediente mediante una petición HTTP POST.

![Registro POST](docs/capturas/post.png)

### 10.3. Almacenamiento en MongoDB

Verificación de los documentos almacenados en MongoDB Compass.

![MongoDB](docs/capturas/mongo.png)

### 10.4. Consulta de rescates (GET)

Obtención de los registros existentes en la base de datos.

![Consulta GET](docs/capturas/get.png)

### 10.5. Actualización de un rescate (PUT)

Modificación del estado y nivel de urgencia de un expediente.

![Actualización PUT](docs/capturas/put.png)

### 10.6. Eliminación de un rescate (DELETE)

Eliminación de un registro mediante su identificador único.

![Eliminación DELETE](docs/capturas/delete.png)

## 11. Control de versiones

El proyecto utiliza Git y GitHub para gestionar las siguientes
ramas de desarrollo.

| Rama | Función |
|---|---|
| main | Rama principal |
| develop | Integración de funcionalidades |
| feature/backend-api | Desarrollo de la API REST |

## 12. Buenas prácticas implementadas

- Organización modular del código fuente.
- Separación de modelos, controladores y rutas.
- Uso de variables de entorno.
- Exclusión de dependencias mediante .gitignore.
- Validación de datos mediante Mongoose.
- Manejo de excepciones.
- Utilización de códigos de respuesta HTTP.
- Control de versiones mediante Git.

## 13. Autor

**Byron Alexander Cuadros Zambrano**

Universidad Técnica de Manabí

Tecnologías de la Información

Repositorio:
https://github.com/bcuadros7367-cpu/rescate-de-animales
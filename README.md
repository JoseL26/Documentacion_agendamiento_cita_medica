# Appointment API

_Documentación y template para la API de gestión de citas (appointments)_

## Comenzando 🚀

Estas instrucciones te permitirán obtener una copia de la documentación y pruebas de la API Appointment en tu entorno local.

### Pre-requisitos

- Node.js ([descargar](https://nodejs.org/es/download/))
- VSCode ([descargar](https://code.visualstudio.com/download))
    - Plugins recomendados:
        - OpenApi Swagger
        - npm
        - ReDoc Viewer

Instalar dependencias:
```bash
npm install
```

### Instalación 🔧

Clona el repositorio y edita los archivos según las necesidades de tu proyecto.

### Estructura del Proyecto

```
├── openapi
│   ├── components
│   │   ├── parameters
│   │   ├── requestBodies
│   │   ├── responses
│   │   └── schemas
│   ├── paths
│   └── openapi.yaml
├── package.json
└── README.md
```

### Endpoints Documentados

- `POST /appointment`  
  Crea una nueva cita.  
  Body de ejemplo:
  ```json
  {
    "insuredId": "12345",
    "scheduleId": 1,
    "countryISO": "PE",
    "status": "pending"
  }
  ```

- `GET /appointment/{insuredId}`  
  Obtiene la información de la cita para el insuredId proporcionado.

### Despliegue y uso local 📦

- Iniciar la documentación en local:
    ```bash
    npm start
    ```
- Acceder en el navegador:
    ```
    http://127.0.0.1:8084
    ```

- Validar la documentación:
    ```bash
    npm run test
    ```

- Construir la documentación unificada:
    ```bash
    npm run build
    ```

- Generar HTML de la documentación:
    ```bash
    npm run build-html
    ```

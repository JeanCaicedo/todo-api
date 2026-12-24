# todo-api

> Repositorio archivado. Lo conservo como referencia de lo que practiqué; ya no lo mantengo.

API de tareas con Express y MongoDB: crear, listar, consultar, actualizar y borrar. No tiene usuarios ni pruebas.

La versión siguiente, con registro, sesión y roles, es [To-Do-2.0](https://github.com/JeanCaicedo/To-Do-2.0).

## Ejecución

Necesita Node.js 18 o superior y una base de datos MongoDB.

```bash
npm install
cp .env.example .env   # y poner la cadena de conexión en MONGO_URI
npm start
```

| Método | Ruta |
| --- | --- |
| GET, POST | `/api/tasks` |
| GET, PUT, DELETE | `/api/tasks/:id` |

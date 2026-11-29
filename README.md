# RecetaYa - Microservicio de Usuarios

Microservicio responsable de la administración de usuarios, roles y autenticación.

## Funcionalidades

- CRUD de usuarios y roles.
- Inicio de sesión mediante correo y contraseña.
- Generación de tokens JWT.
- Protección de contraseñas mediante BCrypt.
- Registro en Eureka.

## Endpoints

| Método | Ruta |
|---|---|
| POST | /usuarios/login |
| GET, POST | /usuarios |
| GET, PUT, DELETE | /usuarios/{id} |
| GET | /usuarios/correo/{correo} |
| GET, POST | /roles |
| GET, PUT, DELETE | /roles/{id} |

## Configuración

- Puerto: 8081.
- Base de datos local: H2.
- Perfil docker: MySQL, base de datos usuariosdb.
- JWT_SECRET compartido con API Gateway.

En una base de datos nueva se deben registrar los roles MEDICO y FARMACEUTICO antes de crear usuarios.

## Compilación

```bash
bash mvnw clean package
docker build -t recetaya-usuarios:ev3 .
```

La ejecución integrada se realiza desde Docker Compose del repositorio recetayaapigateway.

Verificacion AWS
Se comprobaron los roles MEDICO y FARMACEUTICO, el inicio de sesion
mediante HTTPS y la consulta autenticada de usuarios.
Las solicitudes sin token o con token invalido fueron rechazadas.

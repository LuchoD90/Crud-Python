# PetCare: backend

API y panel en Flask para PetCare, una veterinaria: gestiona usuarios con roles, turnos y productos sobre una base MySQL.

Trabajo integrador grupal (Grupo 8) del curso Full Stack Python de Codo a Codo. El sitio público está en [PetCare-Veterinaria](https://github.com/LuchoD90/PetCare-Veterinaria).

## Funciones

- Inicio de sesión con contraseñas cifradas (bcrypt) y roles de usuario.
- ABM de usuarios, turnos y productos.
- Plantillas HTML para cada sección: turnos, productos, usuarios, servicios y contacto.

## Endpoints

| Recurso | Rutas | Métodos |
|---|---|---|
| Login | `/login` | POST |
| Usuarios | `/usuarios`, `/usuarios/<id>` | GET, POST, PUT, DELETE |
| Turnos | `/turnos`, `/turnos/<id>` | GET, POST, PUT, DELETE |
| Productos | `/productos`, `/productos/<id>` | GET, POST, PUT, DELETE |

## Tecnologías

Python · Flask · Flask-SQLAlchemy · Marshmallow · Flask-Bcrypt · Flask-CORS · MySQL

## Cómo correrlo

1. Crear la base `pet_care` en MySQL con el script `database/pet_care.sql`.
2. Instalar las dependencias:

   ```bash
   pip install flask flask-sqlalchemy flask-marshmallow marshmallow flask-cors flask-bcrypt pymysql
   ```

3. Revisar la conexión en `app.py` (`SQLALCHEMY_DATABASE_URI`) y levantar el servidor:

   ```bash
   python app.py
   ```

> La clave secreta y la conexión a la base están escritas en el código porque es un proyecto de curso. Para usarlo fuera de un entorno local, conviene pasarlas a variables de entorno.

## Estructura

```
app.py            # modelos, esquemas y rutas
database/         # script de la base MySQL
templates/        # vistas HTML
```

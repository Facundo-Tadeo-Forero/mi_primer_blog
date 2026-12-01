# Mi Blog

Blog web desarrollado con Django, que permite publicar posts con imágenes, registrarse e iniciar sesión.

## Tecnologías utilizadas

- Python
- Django
- Pillow
- SQLite
- Bootstrap 5

## Funcionalidades principales

- Listar posts, ver detalle, crear, editar y eliminar posts
- Carga y visualización de imágenes (el post puede no tener imagen)
- Registro, login y logout de usuarios
- Rutas protegidas: solo usuarios autenticados pueden crear posts, y solo el autor puede editarlos o eliminarlos
- Panel de administración de Django

## Instalación

1. Clonar el repositorio:

```
git clone git clone https://github.com/Facundo-Tadeo-Forero/mi_primer_blog.git
cd mi_primer_blog

```

2. Crear el entorno virtual:

```
python -m venv .venv
```

3. Activarlo (Windows PowerShell):

```
.venv\Scripts\Activate.ps1
```

En Mac/Linux: `source .venv/bin/activate`

4. Instalar las dependencias:

```
pip install -r requirements.txt
```

5. Ejecutar las migraciones (crea la base de datos):

```
python manage.py migrate
```

6. Iniciar el servidor:

```
python manage.py runserver
```

7. Abrir en el navegador: http://127.0.0.1:8000/

## Crear un superusuario (panel de administración)

```
python manage.py createsuperuser
```

Luego ingresar a http://127.0.0.1:8000/admin/

## Nota

La base de datos (`db.sqlite3`) y la carpeta `media/` no se incluyen en el repositorio. Se generan al ejecutar las migraciones y al subir imágenes desde el sitio.

## Autor

[Forero,Facundo Tadeo]
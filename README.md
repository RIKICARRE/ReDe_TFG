# Instrucciones de despliegue y arranque desde cero (Django)

## Requisitos
- Python 3.10+
- Git
- VS Code
- Acceso al repo remoto: https://github.com/RIKICARRE/ReDe_TFG.git

## 1. Preparar entorno
```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 2. Base de datos desde cero
```sh
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
```

## 3. Archivos estáticos (si aplica)
```sh
python manage.py collectstatic --noinput
```

## 4. Ejecutar en local
```sh
python manage.py runserver
```


## 5. Despliegue (Render/Heroku, opcional)
- Añadir `gunicorn` en requirements si no está.
- Activar `WHITENOISE` para estáticos en producción.
- Configurar `DATABASE_URL` en el proveedor (PostgreSQL).
- Ejecutar migraciones en el proveedor:
```sh
python manage.py migrate
python manage.py collectstatic --noinput
```
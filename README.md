# TimeBridge AI

Asistente conversacional tipo chat construido como proyecto académico en el SENA (2024).
Un frontend en React habla con un modelo de OpenAI, y una API en Django REST Framework guarda los usuarios, los chats y las conversaciones.

## Stack

| Capa | Tecnología |
| ---- | ---------- |
| Frontend | React 18, Vite, Tailwind CSS, React Router, React Hook Form, Axios |
| Backend | Python, Django, Django REST Framework (ViewSets + Router) |
| IA | API de OpenAI |
| Base de datos | MySQL (script en `db_privilege_team.sql`) |

## Funcionalidades

- Registro e inicio de sesión de usuarios.
- Chat con IA: el usuario crea conversaciones y el historial queda guardado por chat.
- API REST con CRUD para usuarios, chats, conversaciones y datos de entrenamiento (`/usuario/pagina/v1/...`).
- Landing page del producto.

## Estructura

```
app/              # Django app: modelos, serializers, vistas y rutas de la API
timebridge_api/   # Configuración del proyecto Django
client/           # Frontend React + Vite
db_privilege_team.sql
```

## Cómo correrlo

Las llaves y credenciales se leen de variables de entorno. Usa `.env.example` y `client/.env.example` como guía.

```bash
# Backend: exporta DJANGO_SECRET_KEY y DB_* (ver .env.example)
pip install django djangorestframework django-cors-headers mysqlclient
python manage.py migrate
python manage.py runserver

# Frontend: copia client/.env.example a client/.env.local y define VITE_SECRET_KEY
cd client
npm install
npm run dev
```

El frontend espera la API key de OpenAI en `client/src/constantes/apikey.js` (no está versionado).

## Lo que haría distinto hoy

Este fue uno de mis primeros proyectos completos. Con lo que he aprendido trabajando en producción, ya hice esta limpieza:

- ✅ **Llaves fuera del código:** la `SECRET_KEY` de Django, las credenciales de la base de datos y la llave de cifrado del frontend ahora vienen de variables de entorno, con su `.env.example`.
- ✅ **Sin `node_modules` ni `__pycache__` en el repo:** se agregó un `.gitignore`.

Y esto queda pendiente:

- **Llamar a OpenAI desde el backend**, no desde el navegador, para que la API key nunca llegue al cliente.
- **Guardar contraseñas con hash** (Django ya trae `make_password`) y usar autenticación por token en vez de validar en el frontend.
- **Agregar pruebas** a la API (pytest + DRF test client) y un pipeline de CI en GitHub Actions.

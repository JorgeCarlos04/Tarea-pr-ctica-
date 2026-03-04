# SmartFall

Una aplicación web con registro de usuarios, autenticación y un área de trabajo para gestionar componentes arrastrables.

## Requisitos

- Python 3.12+
- Node.js 18+
- npm 9+

## Instalación

### Backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Backend en: `http://localhost:8000`

### Frontend

```bash
cd frontend
npm install
npm start
```

Frontend en: `http://localhost:3000`

## Cómo usar

1. Regístrate en `http://localhost:3000/register`
2. Inicia sesión
3. Crea tableros en el workspace
4. Añade componentes arrastrables

## Estructura

```
├── backend/               # API REST con Django
│   ├── users/            # Autenticación
│   ├── workspace/        # Tableros y componentes
│   └── manage.py
├── frontend/             # Aplicación React
│   ├── src/
│   │   ├── pages/       # Auth y Workspace
│   │   ├── components/  # Formas geométricas
│   │   └── api.js       # Cliente HTTP
│   └── package.json
└── README.md
```

## Tecnologías

- **Backend**: Django + DRF + JWT
- **Frontend**: React + React Router + Axios
- **Base de datos**: SQLite

---

**Última actualización**: 3 de marzo de 2026

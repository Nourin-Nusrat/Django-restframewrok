# 🐕 Dog API

A RESTful API built with **Django REST Framework** for managing dogs and dog breeds. It supports full CRUD operations, a relational data model (each dog belongs to a breed), and the DRF browsable API for easy testing.

## Features

- Full CRUD for **Dogs** and **Breeds** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)
- One-to-many relationship: a `Breed` has many `Dog`s (foreign key)
- Breed traits rated 1–5: friendliness, trainability, shedding, exercise needs
- API root endpoint with links to all resources
- Django admin panel
- Interactive browsable API provided by DRF

## Tech Stack

Python · Django 4.2 · Django REST Framework 3.14 · SQLite

## Project Structure

```
apiproject/
├── manage.py
├── apiproject/        # project settings and root URLs
└── myapp/
    ├── models.py      # Breed and Dog models
    ├── serializers.py # DRF serializers
    ├── views.py       # generic class-based API views
    ├── urls.py        # API routes
    └── options.py     # choice fields (size, gender, 1-5 ratings)
screenshot/            # API screenshots
requirements.txt
```

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/Nourin-Nusrat/Django-restframewrok.git
cd Django-restframewrok

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up the database
cd apiproject
python manage.py migrate

# 5. (Optional) create an admin user
python manage.py createsuperuser

# 6. Run the server
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | API root with links to resources |
| GET, POST | `/api/dogs/` | List all dogs / create a dog |
| GET, PUT, PATCH, DELETE | `/api/dogs/<id>/` | Retrieve, update or delete a dog |
| GET, POST | `/api/breeds/` | List all breeds / create a breed |
| GET, PUT, PATCH, DELETE | `/api/breeds/<id>/` | Retrieve, update or delete a breed |
| — | `/admin/` | Django admin panel |

## Data Models

**Breed**: `name`, `size` (`tiny` / `small` / `medium` / `large`), `friendliness` (1–5), `trainability` (1–5), `sheddingamount` (1–5), `exerciseneeds` (1–5)

**Dog**: `name`, `age`, `breed` (FK → Breed), `gender` (`Female` / `Male`), `color`, `favoritefood`, `favoritetoy`

### Example requests

Create a breed, then a dog that belongs to it:

```bash
curl -X POST http://127.0.0.1:8000/api/breeds/ \
  -H "Content-Type: application/json" \
  -d '{"name": "Labrador", "size": "large", "friendliness": 5, "trainability": 4, "sheddingamount": 3, "exerciseneeds": 4}'

curl -X POST http://127.0.0.1:8000/api/dogs/ \
  -H "Content-Type: application/json" \
  -d '{"name": "Buddy", "age": 3, "breed": 1, "gender": "Male", "color": "Golden", "favoritefood": "Chicken", "favoritetoy": "Ball"}'
```

## Screenshots

**Dog list** (`GET /api/dogs/`)
![Dog list](screenshot/dog-list.png)

**Single dog** (`/api/dogs/1/`)
![Dog detail](screenshot/dog-detail.png)

**Breed list** (`GET /api/breeds/`)
![Breed list](screenshot/breed-list.png)

## Author

**Nourin Nusrat** — [GitHub](https://github.com/Nourin-Nusrat)

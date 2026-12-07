## Installation

### 1. Clone the repository

```bash
git clone https://github.com/monicagiraldochica/recipe-meal-planner.git
cd recipe-meal-planner
```

### 2. Create and activate a virtual environment

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the root directory of the project.

```dotenv
DJANGO_SECRET_KEY=your-secret-key
```

Use a unique, unpredictable secret key.
Never commit the `.env` file to source control.

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Start the development server

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser.

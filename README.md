# Smart Campus Canteen Ordering & Rating System

A full-stack demo application for browsing campus canteens, ordering dishes, and rating menu items.  
The project is built with **FastAPI + SQLite** on the backend and a **vanilla HTML/CSS/JS** single-page frontend.

The app supports:

- Browsing canteens and stalls, and viewing detailed dish information.
- Multi-language UI (Chinese / English) for dish, canteen, and stall names.
- User registration & login with password hashing.
- Submitting and updating dish ratings.
- Generating daily and weekly dish recommendations.
- Creating orders with configurable dish options (e.g. add egg, sweetness level).
- A chat-based recommendation assistant powered by **Moonshot** LLM (optional, via API key).

---

## Tech Stack

- **Backend**
  - [FastAPI](https://fastapi.tiangolo.com/) – web framework / REST API
  - [SQLite](https://www.sqlite.org/) – relational database
  - `sqlite3` – Python SQLite driver
  - [Pydantic](https://docs.pydantic.dev/) – request/response models & validation
  - [python-dotenv](https://github.com/theskumar/python-dotenv) – environment variable loading
  - [httpx](https://www.python-httpx.org/) – HTTP client for calling Moonshot LLM

- **Frontend**
  - Static **HTML/CSS/JavaScript**
  - Font Awesome icons (CDN)
  - No frontend framework required (no React/Vue)

---

## Project Structure

```text
canteen-rating-app/
├── app/
│   ├── __init__.py
│   ├── main.py               # FastAPI entrypoint
│   ├── db.py                 # SQLite connection & DB initialization / migrations
│   ├── models.py             # Pydantic response models
│   └── routers/              # API routers (modularized endpoints)
│       ├── __init__.py
│       ├── auth.py           # User registration, login, basic user info
│       ├── canteens.py       # Canteen list & dishes in a canteen
│       ├── chat.py           # Chat-based recommendation assistant (Moonshot LLM)
│       ├── dishes.py         # Global dish list, single dish, dish ratings (read-only)
│       ├── options.py        # Dish option configurations (e.g. add egg / sugar level)
│       ├── orders.py         # Order creation, listing, detail, payment
│       ├── ratings.py        # Creating & listing ratings
│       └── stats.py          # Top dishes & recommendation endpoints
│
├── static/
│   ├── index.html            # Single-page app UI
│   ├── css/
│   │   └── style.css         # Layout & components styling
│   └── js/
│       └── app.js            # Frontend logic (menu tree, cart, i18n, API calls, etc.)
│
├── schema.sql                # Database schema (users, canteens, dishes, orders, ratings, options, favorites)
├── canteen.db                # SQLite database file (generated after initialization)
├── requirements.txt          # Python dependencies
├── seed_dish_options.py      # Script to populate dish option configurations
├── update_ingredients_zh.py  # Script to add Chinese ingredient translations to dishes
├── update_users.py           # Script to update user password hashes for test accounts
├── readmezh.md               # Original Chinese README / notes
├── .env                      # Environment variables (not committed)
└── venv/                     # (Optional) Local virtualenv
```

---

## Features

- **Canteen & Dish Browsing**
  - Organized by canteen and stall/category.
  - Each dish shows name, category, price, ingredients, calories, availability.

- **Bilingual Support (ZH / EN)**
  - Dish, canteen, and stall names are translated on the frontend.
  - User can switch language via the sidebar toggle.
  - Ingredients are stored in English and Chinese in the database.

- **User Accounts & Authentication**
  - Register with username, optional email, and password.
  - Login to persist session (stored locally in `localStorage`).
  - Passwords are stored using **SHA-256 hashes** (demo-level security, not for production).

- **Dish Ratings**
  - Users can rate dishes (1–5 stars) and leave comments.
  - Updating the rating for the same dish by the same user overwrites the previous rating.
  - Rating data is used for recommendation APIs and the chat assistant.

- **Recommendations**
  - Top dishes globally, based on average score and rating count.
  - Personalized recommendations by:
    - User’s highly rated categories.
    - Daily and weekly recommendation endpoints.
  - Frontend “Recommendations” view that shows:
    - Today’s recommended dishes.
    - A weekly recommendation plan (per weekday).

- **Orders & Shopping Cart**
  - Client-side cart management:
    - Add dishes with quantity and custom options.
    - Auto-calculated total price (base price + option surcharges).
  - Order creation via backend:
    - Saves order + order items in the database.
    - Supports marking an order as “paid”.
  - Order history and order detail retrieval.

- **Dish Options / Customization**
  - Flexible `dish_option_configs` table for add-ons:
    - Examples: add egg, add sausage, spicy level, drink temperature, sugar level.
  - Frontend dynamically renders radio-button groups for available options.
  - Extra cost is parsed from the option label and included in the final price.

- **Chat-based Recommendation Assistant (Optional)**
  - Backend calls Moonshot LLM (`/chat` endpoint) with:
    - Global top dishes.
    - User’s historical favorites.
  - LLM answers queries such as:
    - “I don’t want spicy food, what should I eat today?”
    - “Recommend a cheap dinner in the north canteen.”
  - Requires configuring `MOONSHOT_API_KEY` and related env vars.

---

## Installation

### 1. Clone the Repository

```bash
git clone <your-repo-url> canteen-rating-app
cd canteen-rating-app
```

### 2. (Optional but Recommended) Create Virtual Environment

```bash
python -m venv venv
# On macOS / Linux:
source venv/bin/activate
# On Windows:
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Database Setup

The project uses a single SQLite database file `canteen.db` located at the project root.

### 1. Initialize Schema

On application startup, `app.db.init_db()` will:

- Create tables defined in `schema.sql` if they do not exist.
- Perform basic “migrations” on existing DB (e.g. adding new columns).
- Ensure the `dish_option_configs` table exists.

If `canteen.db` does not exist, it will be created and initialized from `schema.sql` automatically.

### 2. Seed Data & Scripts

Depending on your workflow, you may choose to run some helper scripts manually:

- **Dish option configurations**

  ```bash
  python seed_dish_options.py
  ```

  This script will:

  - Insert or update `dish_option_configs` for various dishes.
  - Add options like add egg, add sausage, spicy level, drink temperature, sugar level, etc.

- **Chinese ingredient translations**

  ```bash
  python update_ingredients_zh.py
  ```

  This script:

  - Reads `dishes.ingredients` (English text).
  - Writes Chinese translations into `dishes.ingredients_zh` where available.

- **Update test user passwords**

  ```bash
  python update_users.py
  ```

  This script updates password hashes for several demo accounts:

  - `student1 / password123`
  - `student2 / password123`
  - `student3 / password123`
  - `admin / admin123`

> If your database already has the necessary data, you may skip some of these scripts.

---

## Environment Configuration

Create a `.env` file in the project root (same directory as `schema.sql`) for runtime configuration.  
At minimum:

```env
# Moonshot LLM API (for chat assistant)
MOONSHOT_API_KEY=sk-xxxxxx
MOONSHOT_MODEL_NAME=kimi-k2-0711-preview
MOONSHOT_API_BASE=https://api.moonshot.cn/v1

# Default language used in chat assistant response
LLM_DEFAULT_LANGUAGE=zh

# Assistant display name in system prompt
LLM_ASSISTANT_NAME=CampusCanteenAssistant

# (Optional) HTTP/HTTPS proxy for calling Moonshot
# HTTP_PROXY=http://127.0.0.1:7890
# HTTPS_PROXY=http://127.0.0.1:7890
```

Notes:

- `MOONSHOT_API_KEY` **must** start with `sk-`, otherwise the chat endpoint will return a configuration error.
- If you don’t need the chat assistant, you can omit these variables; just avoid calling the `/chat` endpoint from the frontend.

`app.main` automatically loads `.env` from the project root:

```python
from dotenv import load_dotenv
BASE_DIR = Path(__file__).resolve().parent.parent
load_dotenv(BASE_DIR / ".env")
```

---

## Running the Application

### 1. Start the FastAPI Server

From the project root:

```bash
uvicorn app.main:app --reload
```

By default, the server runs at:

- Main app: <http://127.0.0.1:8000/>
- Interactive docs (Swagger UI): <http://127.0.0.1:8000/docs>

### 2. Access the Frontend

The `GET /` endpoint in `app.main` serves the static `index.html`:

```python
@app.get("/")
async def root() -> FileResponse:
    index_path = BASE_DIR / "static" / "index.html"
    return FileResponse(index_path)
```

So you can open:

- **Web UI**: <http://127.0.0.1:8000/>

The frontend assets (CSS/JS) are served under `/static`:

- `/static/css/style.css`
- `/static/js/app.js`

---

## API Overview

Below is a brief summary of key endpoints. For full details, use `/docs`.

### Auth (`/auth`)

- `POST /auth/register`
  - Body: `{"username", "email?", "password", "role? = "student"}`
  - Registers a new user; checks username/email uniqueness and minimal password length.

- `POST /auth/login`
  - Body: `{"username", "password"}`
  - Verifies hashed password; updates `last_login`; returns basic user info.

- `GET /auth/user/{user_id}`
  - Returns user info by ID (no password fields).

### Canteens (`/canteens`)

- `GET /canteens/`
  - Returns a list of all canteens.

- `GET /canteens/{canteen_id}/dishes`
  - Returns dishes belonging to a specific canteen (with ingredients, calories, etc.).

### Dishes (`/dishes`)

- `GET /dishes/`
  - Returns all dishes.

- `GET /dishes/{dish_id}`
  - Returns a single dish by ID.

- `GET /dishes/{dish_id}/ratings`
  - Returns ratings for a specific dish (used by the frontend).

### Ratings (`/ratings`)

- `GET /ratings/`
  - Returns all ratings (global feed).

- `GET /ratings/dish/{dish_id}`
  - Returns ratings for a specific dish (joined with user names).

- `POST /ratings/`
  - Body: `{"user_id", "dish_id", "score", "comment?"}`
  - Creates or updates a rating for `(user_id, dish_id)` and returns the record with username.

### Orders (`/orders`)

- `POST /orders/`
  - Body: `{"user_id", "items": [...], "total_price?"}`
  - Validates dish availability, computes total price (or trusts frontend `total_price` including options), inserts into `orders` and `order_items`.

- `GET /orders/?user_id=...`
  - Returns all orders for the given user, including associated order items and decoded `options`.

- `GET /orders/{order_id}`
  - Returns details of a single order and its items.

- `POST /orders/{order_id}/pay`
  - Changes order status from `pending` to `paid` after basic validation.

### Options (`/options`)

- `GET /options/dish/{dish_id}`
  - Returns all option configurations for the given dish:
    - `option_type`, `option_name_zh`, `option_name_en`, `option_values` (list of value/label pairs), `is_required`.

### Stats & Recommendations (`/stats`)

- `GET /stats/top-dishes?limit=5`
  - Returns top dishes based on average rating and rating count.

- `GET /stats/recommendations/{user_id}?limit=5`
  - Personalized recommendations:
    - Uses categories where the user has given ratings ≥ 4.
    - Excludes dishes already rated by the user.
    - Falls back to global top dishes if the user has no history.

- `GET /stats/daily-recommendations?weekday=&limit=`
  - Daily recommendations for a given weekday or today by default.

- `GET /stats/weekly-recommendations?limit_per_day=4`
  - Weekly recommendation plan for all 7 days:
    - Each day has English and Chinese weekday names and corresponding dishes.

### Chat Assistant (`/chat`)

- `POST /chat/chat`
  - Body: `{"user_id?", "message"}`
  - Builds context from:
    - User top dishes.
    - Global top dishes.
  - Calls Moonshot LLM with a system prompt tailored for “Campus Canteen Assistant”.
  - Returns `{"answer": "..."}` in the configured language.

---

## Frontend Behavior

The single-page frontend (`static/index.html` + `static/js/app.js`):

- Builds a **left navigation tree** of canteens → stalls/categories → dishes.
- Shows a **dish detail pane** with:
  - Name, price, category, ingredients, calories.
  - Dynamic option groups (generated from `/options/dish/{id}`).
  - User ratings and a rating submission form.
- Manages a **shopping cart** on the right side:
  - Displays dish name, quantity, unit price, options summary, and subtotal.
  - Shows aggregated total and enables a “Checkout” button.
- Handles **multi-language UI**:
  - Content strings via `translations` object.
  - Names of canteens/stalls/dishes via translation maps.
  - Stores chosen language in `localStorage`.
- Manages **authentication UI**:
  - Login / register modal.
  - Displays logged-in username.
  - Stores user info in `localStorage`.

---

## Development Notes

- The password hashing scheme is **simple SHA-256**.  
  This is acceptable for a demo but **not secure enough for production** (consider using bcrypt, argon2, etc. if you extend this project).

- Most validation is basic. If you turn this into a real product, you should:
  - Strengthen input validation and error handling.
  - Introduce proper authentication/authorization mechanisms (JWT, sessions).
  - Separate admin vs student roles more clearly.

- The recommendation logic is intentionally simple and transparent:
  - Purely based on existing ratings and categories.
  - Easy to extend with more advanced algorithms (e.g. collaborative filtering).

---

## How to Extend

Some ideas for further development:

- **Admin management UI** for adding/editing dishes, canteens, and options.
- **More robust auth**: JWT, password reset, roles/permissions.
- **Real image support** for dishes and canteens.
- **Analytics dashboard** for canteen managers.
- **CI/CD & deployment** to a cloud platform (e.g. deploying via Uvicorn/Gunicorn + Nginx).

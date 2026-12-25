# Students API

A REST API for basic student-record management, built with **FastAPI** and **MySQL**. It exposes CRUD endpoints and provides interactive API documentation through Swagger UI.

## Preview

![Students API project preview](./images/image.png)

## Features

- Retrieve all students.
- Create a student record.
- Update a student record by ID.
- Delete a student record by ID.
- Validate request payloads with Pydantic models.
- Read database connection settings from environment variables.
- Interactive API documentation at `/docs`.

## Tech Stack

- Python
- FastAPI
- Pydantic
- MySQL Connector/Python
- python-dotenv
- Uvicorn

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/students` | List student records |
| POST | `/students` | Create a student |
| PUT | `/students` | Update a student using the ID in the request body |
| DELETE | `/students` | Delete a student using the ID in the request body |
| GET | `/docs` | Swagger UI documentation |

### Example request body

```json
{
  "id": 1,
  "name": "Alex",
  "age": 18,
  "grade": 90.5
}
```

## Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Abdalrahman7401/studens-api-pyfastapi.git
   cd studens-api-pyfastapi
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   ```
   On Windows:
   ```powershell
   .venv\Scripts\Activate.ps1
   ```
   On macOS/Linux:
   ```bash
   source .venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Create a local `.env` file with the database settings expected by the application:
   ```env
   host=localhost
   user=your_mysql_user
   password=your_mysql_password
   database=your_database_name
   ```
5. Ensure your MySQL database contains a `students` table with compatible `id`, `name`, `age`, and `grade` columns.
6. Start the API:
   ```bash
   uvicorn main:app --reload
   ```
7. Open [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

## Configuration

Do not commit real database credentials. Keep `.env` local and add it to `.gitignore`. The current application reads the lowercase environment variables `host`, `user`, `password`, and `database`.

## Current Limitations

- The API currently uses wildcard CORS settings.
- Database connections and cursors should be managed with guaranteed cleanup.
- The update and delete routes accept IDs in request bodies rather than URL path parameters.
- Authentication, authorization, pagination, and automated tests are not currently documented as implemented.

## Related Project

The [Student Management System frontend](https://github.com/Abdalrahman7401/student-mangement-system) consumes this API.

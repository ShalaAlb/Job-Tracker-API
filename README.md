# Job Tracker API

A RESTful Job Tracking API built with Flask and MongoDB, designed to help users manage and organize their job applications. Users can create accounts, securely log in, and manage their own job application records. The API supports filtering, sorting, and pagination, allowing users to retrieve and organize their application data efficiently.

## Features

- **User Authentication:** Account registration and login using JWT-based authentication.
- **Password Security:** Passwords are hashed using `bcrypt` before being stored.
- **Job Management:** Create, retrieve, update, and delete job application records.
- **User-Specific Data:** Users can only access and manage their own job applications.
- **Filtering:** Filter job applications based on supported criteria.
- **Sorting:** Sort retrieved job applications by supported fields.
- **Pagination:** Retrieve job applications in manageable page sizes.
- **Application Logging:** Record API activity and relevant application events.

## Technologies

- **Language:** Python
- **Framework:** Flask
- **Database:** MongoDB
- **Authentication:** Flask-JWT-Extended
- **Password Hashing:** bcrypt
- **Testing:** Pytest
- **API Testing:** Postman
- **API Documentation:** OpenAPI
- **Version Control:** Git

## Project Structure

```text
job_tracker/
├── auth/
│   ├── __init__.py
│   └── routes.py
├── jobs/
│   ├── __init__.py
│   └── routes.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   └── test_routes.py
├── logs/
│   └── app.log          # Created automatically when the app runs
├── __init__.py
├── app.py
├── config.py
├── extensions.py
├── logging_config.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

- `auth/`: Contains the registration and login endpoints.
- `jobs/`: Contains endpoints for managing job application records.
- `tests/`: Contains automated tests for application functionality.
- `app.py`: Initializes the Flask application and registers the application components.
- `config.py`: Contains application configuration settings.
- `extensions.py`: Initializes and manages application extensions.
- `logging_config.py`: Contains logging configuration settings.

## Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/ShalaAlb/Job-Tracker-API.git
cd Job-Tracker-API
```

### 2. Create and activate a Python virtual environment
```bash
python -m venv .venv
```

- **Windows (Command Prompt / PowerShell):**
  ```bash
  .venv\Scripts\activate
  ```
- **macOS / Linux:**
  ```bash
  source .venv/bin/activate
  ```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure environment variables
Create a `.env` file using `.env.example` as a template:

- **macOS / Linux:**
  ```bash
  cp .env.example .env
  ```
- **Windows (PowerShell):**
  ```powershell
  Copy-Item .env.example .env
  ```

### 5. Configure MongoDB
Ensure that MongoDB is installed and running locally, or add your MongoDB Atlas connection URI to the `.env` file.

## Running the Application

```bash
python -m job_tracker.app
```

## API Endpoints

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :---: |
| `POST` | `/auth/register` | Register a new user account | No |
| `POST` | `/auth/login` | Log in and receive a JWT access token | No |
| `GET` | `/jobs` | Retrieve all jobs (supports filtering, sorting, pagination) | Yes |
| `POST` | `/jobs` | Create a new job application record | Yes |
| `GET` | `/jobs/<id>` | Retrieve a specific job application | Yes |
| `PUT` | `/jobs/<id>` | Update a specific job application | Yes |
| `DELETE` | `/jobs/<id>` | Delete a specific job application | Yes |

## Running Tests

Run the automated test suite using `pytest`:

```bash
python -m pytest job_tracker/tests/test_routes.py -v --tb=long
```

The test suite covers:
- Authentication and account registration
- Job application CRUD operations
- Authorization and user-specific data access
- Filtering, sorting, and pagination
- Input validation and error handling

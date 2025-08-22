# Project

## FastAPI Authentication Example

This project demonstrates a simple authentication system using FastAPI and JWT tokens.

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. **Create a virtual environment**
   ```bash
   python3 -m venv env
   source env/bin/activate  # On Windows use `env\Scripts\activate`
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   uvicorn app.main:app --reload
   ```

5. **Access the API**
   Open your browser or API client and go to `http://127.0.0.1:8000/docs` to see the interactive API documentation.

### Environment Variables

- Copy `.env.example` to `.env` and modify the values as needed.

### Endpoints

- **POST /token**: Obtain a JWT token by providing a username and password.
- **GET /users/me/**: Retrieve the current user's information using the JWT token.

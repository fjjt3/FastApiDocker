# FastAPI with Docker

Example project demonstrating how to create a REST API with FastAPI and containerize it using Docker.

## 📋 Description

This application is a simple REST API that implements CRUD operations (Create, Read, Update, Delete) to manage items. The project includes:

- **FastAPI**: Modern and fast framework for building APIs with Python
- **Docker**: Application containerization to facilitate deployment
- **Uvicorn**: High-performance ASGI server for running FastAPI

## 🚀 Features

- REST API with endpoints to manage items
- Data validation with Pydantic
- Automatic API documentation (Swagger UI)
- Docker containerization
- Production-ready

## 📦 Requirements

- Python 3.9 or higher
- Docker (optional, for containerized version)

## 🔐 Virtual Environment vs Docker

### Do I need a virtual environment?

**If you're only using Docker:**
- ❌ **No virtual environment needed** - Docker already isolates dependencies inside the container
- Just run `docker build` and `docker run` commands

**If you're developing locally:**
- ✅ **Yes, use a virtual environment** - Recommended for local development
- Allows you to test changes quickly without rebuilding the Docker image
- Useful for debugging and development

**Best practice:** Use both approaches:
- **Virtual environment** for local development and testing
- **Docker** for production deployment and consistent environments

## 🛠️ Installation

### Local Installation

1. Clone or download this repository

2. Create and activate a virtual environment (recommended):
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
# venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run the application:
```bash
uvicorn app:app --reload
```

The application will be available at `http://localhost:8000`

> **Note:** If you prefer not to use a virtual environment, you can skip step 2, but it's not recommended as it may cause dependency conflicts with other Python projects.

### Docker Installation

1. Build the Docker image:
```bash
docker build -t fastapi-app .
```

2. Run the container:
```bash
docker run -p 8000:8000 fastapi-app
```

The application will be available at `http://localhost:8000`

## 📚 Available Endpoints

### GET `/`
Welcome endpoint
- **Response**: `{"data": "Hello World"}`

### GET `/items/`
Get the list of items
- **Response**: `{"items": ["apple", "banana", "cherry"]}`

### POST `/items/`
Create a new item
- **Body** (JSON):
  ```json
  {
    "name": "string",
    "price": 0.0
  }
  ```
- **Response**: `{"message": "Item created successfully", "item": {...}}`

### PUT `/items/{item_id}`
Update an existing item
- **Parameters**: `item_id` (int) - Item ID
- **Body** (JSON):
  ```json
  {
    "name": "string",
    "price": 0.0
  }
  ```
- **Response**: `{"item_id": 1, "updated_item": {...}}`

### DELETE `/items/{item_id}`
Delete an item
- **Parameters**: `item_id` (int) - Item ID
- **Response**: `{"message": "Item with ID {item_id} deleted successfully"}`

## 📖 API Documentation

Once the application is running, you can access the interactive documentation:

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

## 💡 Usage Examples

### Create an item
```bash
curl -X POST "http://localhost:8000/items/" \
  -H "Content-Type: application/json" \
  -d '{"name": "laptop", "price": 999.99}'
```

### Get all items
```bash
curl -X GET "http://localhost:8000/items/"
```

### Update an item
```bash
curl -X PUT "http://localhost:8000/items/1" \
  -H "Content-Type: application/json" \
  -d '{"name": "laptop", "price": 899.99}'
```

### Delete an item
```bash
curl -X DELETE "http://localhost:8000/items/1"
```

## 📁 Project Structure

```
Fastapi/
├── app.py              # Main FastAPI application (full version)
├── app_2.py            # Alternative version of the application
├── main.py             # Simple version of the application
├── Dockerfile          # Docker configuration
├── requirements.txt    # Project dependencies
└── README.md          # This file
```

## 🔧 Technologies Used

- **FastAPI**: Modern web framework for Python
- **Pydantic**: Data validation using Python types
- **Uvicorn**: ASGI server
- **Docker**: Containerization
- **Python 3.9**: Programming language

## 📝 Notes

- The Dockerfile is configured to run `app.py` which contains the full version with all CRUD endpoints
- For local development, you can use `--reload` with uvicorn for automatic reloading
- The application exposes port 8000 by default

## 🤝 Contributing

Contributions are welcome. Feel free to open an issue or submit a pull request.

## 📄 License

This project is open source and available for educational use.

# Cafe & WiFi API

A RESTful API built with Flask for managing cafe information, including locations, amenities, and pricing data.

## Features

- **Random Cafe**: Get a random cafe from the database
- **All Cafes**: Retrieve all cafes with full details
- **Search by Location**: Find cafes in specific locations
- **Add New Cafe**: Create new cafe entries
- **Update Pricing**: Modify coffee prices for existing cafes
- **Delete Cafe**: Remove cafes from the database (requires API key)

## API Endpoints

### GET /random
Returns a random cafe from the database.

**Response:**
```json
{
  "cafe": {
    "id": 1,
    "name": "Cafe Name",
    "map_url": "https://...",
    "img_url": "https://...",
    "location": "Location",
    "seats": "20-30",
    "has_toilet": true,
    "has_wifi": true,
    "has_sockets": true,
    "can_take_calls": false,
    "coffee_price": "£2.50"
  }
}
```

### GET /all
Returns all cafes ordered by name.

**Response:**
```json
{
  "cafes": [
    {
      "id": 1,
      "name": "Cafe Name",
      "map_url": "https://...",
      "img_url": "https://...",
      "location": "Location",
      "seats": "20-30",
      "has_toilet": true,
      "has_wifi": true,
      "has_sockets": true,
      "can_take_calls": false,
      "coffee_price": "£2.50"
    }
  ]
}
```

### GET /search
Search for cafes by location.

**Parameters:**
- `loc` (string): Location to search for

**Example:** `/search?loc=London`

**Response:**
```json
{
  "cafes": [
    {
      "id": 1,
      "name": "Cafe Name",
      "location": "London",
      ...
    }
  ]
}
```

### POST /add
Add a new cafe to the database.

**Form Data Parameters:**
- `name` (string): Cafe name
- `map_url` (string): Google Maps URL
- `img_url` (string): Image URL
- `location` (string): Location
- `seats` (string): Number of seats
- `has_toilet` (boolean): Toilet availability
- `has_wifi` (boolean): WiFi availability
- `has_sockets` (boolean): Power socket availability
- `can_take_calls` (boolean): Call-taking capability
- `coffee_price` (string): Coffee price

**Response:**
```json
{
  "response": {
    "success": "Successfully added the new cafe."
  }
}
```

### PATCH /update-price/{cafe_id}
Update the coffee price for a specific cafe.

**Parameters:**
- `new_price` (string): New coffee price

**Example:** `/update-price/1?new_price=£3.00`

**Response:**
```json
{
  "response": {
    "success": "Successfully updated the price."
  }
}
```

### DELETE /report-closed/{cafe_id}
Delete a cafe from the database.

**Parameters:**
- `api-key` (string): API key for authentication

**Example:** `/report-closed/1?api-key=TopSecretAPIKey`

**Response:**
```json
{
  "response": {
    "success": "Successfully deleted the cafe from the database."
  }
}
```

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd cafe-api
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application:**
   ```bash
   python main.py
   ```

5. **Access the API:**
   - Home page: http://localhost:5000/
   - API endpoints: http://localhost:5000/[endpoint]

## Testing with Postman

This API was designed and tested using Postman. You can import the collection from the following documentation link or create your own requests:

[API Documentation on Postman](https://documenter.getpostman.com/view/2568017/TVRhd9qR)

### Sample Postman Requests:

1. **Get Random Cafe**: `GET http://localhost:5000/random`
2. **Get All Cafes**: `GET http://localhost:5000/all`
3. **Search Cafes**: `GET http://localhost:5000/search?loc=London`
4. **Add Cafe**: `POST http://localhost:5000/add` (with form data)
5. **Update Price**: `PATCH http://localhost:5000/update-price/1?new_price=£3.50`
6. **Delete Cafe**: `DELETE http://localhost:5000/report-closed/1?api-key=TopSecretAPIKey`

## Database

The application uses SQLite with SQLAlchemy ORM. The database file (`cafes.db`) is created automatically when you run the application. The included database contains sample data for demonstration purposes only.

## Security Note

The API key used for DELETE operations (`TopSecretAPIKey`) is for testing purposes only. In a production environment, implement proper authentication and use environment variables for sensitive data.

## Technologies Used

- **Flask**: Web framework
- **Flask-SQLAlchemy**: Database ORM
- **SQLAlchemy**: SQL toolkit
- **SQLite**: Database engine

## Project Structure

```
cafe-api/
├── main.py              # Main Flask application
├── requirements.txt     # Python dependencies
├── instance/
│   └── cafes.db        # SQLite database (sample data)
└── templates/
    └── index.html      # Home page template
```
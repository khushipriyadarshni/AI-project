# Multi-Agent Tourism System

A production-ready multi-agent system for tourism planning that provides weather information and tourist attractions for any location. The system uses a parent agent to orchestrate two specialized child agents: a Weather Agent and a Places Agent.

## Features

- **Place Validation**: Validates locations using Nominatim geocoding API
- **Weather Information**: Fetches current temperature and precipitation probability using Open-Meteo API
- **Tourist Attractions**: Retrieves up to 5 tourist attractions using Overpass API
- **Natural Language Processing**: Extracts place names from user input
- **RESTful API**: FastAPI-based backend with clean endpoints

## Architecture

The system follows a multi-agent architecture:

- **Parent Agent**: Orchestrates the workflow and coordinates between child agents
- **Weather Agent**: Fetches weather data from Open-Meteo API
- **Places Agent**: Validates places using Nominatim and fetches attractions from Overpass API

## Tech Stack

- **Python 3.8+**
- **FastAPI**: Modern, fast web framework for building APIs
- **httpx**: Async HTTP client for API calls
- **Pydantic**: Data validation using Python type annotations

## Installation

1. **Clone or navigate to the project directory**

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Starting the Server

Run the FastAPI server:

```bash
python main.py
```

Or using uvicorn directly:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`

### API Documentation

Once the server is running, you can access:
- **Interactive API docs**: http://localhost:8000/docs
- **Alternative docs**: http://localhost:8000/redoc

### Making Requests

#### Endpoint: `POST /trip`

Send a POST request to `/trip` with a JSON body containing a message:

```bash
curl -X POST "http://localhost:8000/trip" \
     -H "Content-Type: application/json" \
     -d '{"message": "I'\''m going to go to Bangalore, let'\''s plan my trip."}'
```

#### Example Requests

1. **Full trip planning:**
   ```json
   {
     "message": "I'm going to go to Bangalore, let's plan my trip."
   }
   ```

2. **Weather only:**
   ```json
   {
     "message": "What is the weather in Mumbai?"
   }
   ```

3. **Places only:**
   ```json
   {
     "message": "I'm going to go to Delhi, what places can I visit?"
   }
   ```

4. **Both weather and places:**
   ```json
   {
     "message": "I'm going to Chennai, what's the weather and top attractions?"
   }
   ```

#### Example Responses

**Weather response:**
```json
{
  "response": "In Bangalore it's currently 24°C with a chance of 35% to rain.",
  "place": "Bangalore",
  "valid": true
}
```

**Places response:**
```json
{
  "response": "In Bangalore these are the places you can go:\nLalbagh\nSri Chamarajendra Park\n...",
  "place": "Bangalore",
  "valid": true
}
```

**Combined response:**
```json
{
  "response": "In Bangalore it's currently 24°C with a chance of 35% to rain. And these are the places you can go:\nLalbagh\n...",
  "place": "Bangalore",
  "valid": true
}
```

**Invalid place:**
```json
{
  "response": "I don't know this place exists.",
  "place": "InvalidPlace",
  "valid": false
}
```

## Project Structure

```
.
├── main.py                 # FastAPI application and endpoints
├── agents/
│   ├── __init__.py        # Agent module exports
│   ├── parent_agent.py    # Parent orchestrator agent
│   ├── weather_agent.py   # Weather data agent
│   └── places_agent.py    # Places and attractions agent
├── requirements.txt       # Python dependencies
└── README.md             # This file
```

## API Details

### External APIs Used

1. **Nominatim Geocoding API**
   - URL: `https://nominatim.openstreetmap.org/search`
   - Purpose: Validate and geocode place names
   - Rate Limits: Please use responsibly (add User-Agent header)

2. **Open-Meteo Weather API**
   - URL: `https://api.open-meteo.com/v1/forecast`
   - Purpose: Get current weather and precipitation probability
   - No API key required

3. **Overpass API**
   - URL: `https://overpass-api.de/api/interpreter`
   - Purpose: Query OpenStreetMap for tourist attractions
   - Query: Finds tourism attractions within 5km radius

## Development

### Running Tests

You can test the API using the interactive docs at `/docs` or using curl/Postman.

### Code Structure

- **Modular Design**: Each agent is a separate class for easy maintenance
- **Async/Await**: All API calls are asynchronous for better performance
- **Error Handling**: Comprehensive error handling throughout
- **Type Hints**: Full type annotations for better code clarity

## Limitations

- Place name extraction uses simple pattern matching; may not work for all input formats
- Tourist attractions are limited to OpenStreetMap data
- Weather data is current only (no forecasts)
- Nominatim has rate limits; use responsibly

## License

This project is provided as-is for educational and development purposes.

## Support

For issues or questions, please check the code comments or API documentation at `/docs`.


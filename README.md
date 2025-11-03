# Search API

This project is a Node.js Express server that provides two API endpoints: one for searching the web using the Google Custom Search API and another for generating content using the Gemini API.

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Navigate to the project directory:
   ```bash
   cd search-api
   ```
3. Install the dependencies:
   ```bash
   npm install
   ```

## Configuration

1. Create a `.env` file in the root of the project.
2. Add the following environment variables to the `.env` file:
   ```
   PORT=5000
   GOOGLE_API_KEY=<your-google-api-key>
   SEARCH_ENGINE_ID=<your-search-engine-id>
   GEMINI_API_KEY=<your-gemini-api-key>
   ```

## Running the Server

Start the server with the following command:
```bash
npm start
```
The server will be running on `http://localhost:5000`.

## API Endpoints

### GET /search

This endpoint retrieves search results from the Google Custom Search API.

**Parameters:**

- `q` (query string, required): The search query.

**Example:**

```bash
curl http://localhost:5000/search?q=hello%20world
```

### POST /get/code

This endpoint generates content using the Gemini API.

**Request Body:**

- `query` (string, required): The query to send to the Gemini API.

**Example:**

```bash
curl -X POST http://localhost:5000/get/code -H "Content-Type: application/json" -d '{"query": "hello world"}'
```

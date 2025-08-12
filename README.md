Fetch Website Backend
This is the backend API for the Fetch Website project.
It receives a URL, fetches the site's HTML, and returns it along with extracted assets (images, CSS, and JS files).

Features
Accepts a website URL via POST request.

Fetches HTML from the target site.

Extracts:

Images

CSS files

JavaScript files

Returns the extracted content as JSON for the frontend.

Tech Stack
Node.js

Express.js

Axios (for HTTP requests)

CORS enabled for frontend connection.

Getting Started
1. Clone the repo
bash
Copy
Edit
git clone https://github.com/<your-username>/fetch-website-backend.git
cd fetch-website-backend
2. Install dependencies
bash
Copy
Edit
npm install
3. Create .env file
In the root folder, create a .env file:

ini
Copy
Edit
PORT=5000
4. Run locally
bash
Copy
Edit
npm start
Server runs on:

arduino
Copy
Edit
http://localhost:5000
API Endpoint
POST /fetch-site
Request body:

json
Copy
Edit
{
  "url": "https://example.com"
}
Response:

json
Copy
Edit
{
  "html": "<!DOCTYPE html>...",
  "assets": {
    "images": ["https://example.com/image1.jpg"],
    "css": ["https://example.com/styles.css"],
    "js": ["https://example.com/script.js"]
  }
}
Deployment
This backend is designed for Render deployment.

Push code to GitHub.

Go to Render.

Create a Web Service.

Connect your GitHub repo.

Set:

Environment: Node

Build Command: npm install

Start Command: npm start

Deploy and get your API URL.
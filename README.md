
# Enterprise Cloud Service Catalog

## Project Description

This is a Node.js web application developed using the Express framework.

It provides a Cloud Service Catalog interface along with two JSON API endpoints for viewing cloud services and checking system health.

## Technologies Used

- Node.js
- Express.js
- HTML
- CSS
- JavaScript

## API Endpoints

1. GET /api/services
2. GET /api/status

## Local Port vs Vercel Production Port

Locally, the application runs on your Windows computer using port 8080 when no environment port is specified. You can access it through http://localhost:8080. The port identifies the communication endpoint used by your browser to connect to the server. In production, Vercel provides a runtime port through the PORT environment variable. The application uses this assigned port instead of the local fallback. Therefore, process.env.PORT || 8080 allows the same application code to work in both environments. Vercel manages incoming public requests and routes them to the deployed application, so developers do not need to manually configure a fixed production port.

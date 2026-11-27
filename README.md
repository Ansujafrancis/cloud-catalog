# Enterprise Cloud Service Catalog

## Project Description

The Enterprise Cloud Service Catalog is a Node.js web application developed using the Express framework. It provides a simple web interface for viewing cloud services and system status information. The application contains two API endpoints: `/api/services`, which returns a JSON list of cloud services, and `/api/status`, which provides system health information. The frontend is built using HTML and CSS, and the application can be deployed on Vercel.

## Local Port vs Production Port (100 words)

Locally, the application uses port 8080 as its default port. The port is specified using `process.env.PORT || 8080`. When running on a personal computer, the PORT environment variable is usually not defined, so the application uses port 8080. Users can access the application through localhost:8080. In production, platforms like Vercel assign the application an appropriate port or runtime environment for handling requests. The PORT environment variable contains the platform configuration when applicable. Therefore, the application uses the cloud-provided port instead of hardcoding 8080, making it flexible, portable, and suitable for deployment across different environments.

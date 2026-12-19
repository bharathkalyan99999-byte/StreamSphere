# StreamSphere
### A Scalable Cloud-Native Video Sharing Platform

## 1. Project Overview

StreamSphere is a cloud-native video-sharing web application developed as part of the Scalable Advanced Software Solutions module at Ulster University.

The platform allows users to discover, search and watch videos, manage their profiles, and interact with video content through comments and ratings.

The application uses a cloud-native architecture with independently deployed frontend and backend components, cloud-based database services, media storage and AI-powered functionality.

## 2. Key Features

- User registration and login.
- JWT-based authentication and protected routes.
- User profile management.
- Profile picture uploads.
- Video dashboard and content discovery.
- Category-based video browsing.
- Video search functionality.
- Video playback.
- Comments and ratings.
- AI-powered natural-language video search.
- AI-assisted video metadata generation.
- AI-powered summary generation.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, JavaScript |
| Backend | Node.js, Express.js |
| API Communication | REST APIs |
| Authentication | JSON Web Tokens (JWT) |
| Database | Azure Cosmos DB |
| Media Storage | Azure Blob Storage |
| Cloud Hosting | Azure App Service |
| AI Runtime | Ollama |
| AI Model | Llama 3.2 3B |
| CI/CD | GitHub Actions |
| Source Code Management | GitHub |

## 4. System Architecture

StreamSphere follows a cloud-native three-tier layered architecture with a separate media storage service.

```text
User
 |
 v
React Frontend (Azure App Service)
 |
 | REST API requests
 v
Node.js / Express Backend (Azure App Service)
 |               |                |
 v               v                v
Azure Cosmos DB  Azure Blob       Ollama AI Service
(application     Storage          (Llama 3.2 3B)
 data)           (videos and
                  profile media)
```

### Presentation Tier
The frontend is developed using React and JavaScript. It provides the user interface for browsing, searching and watching videos, managing profiles and interacting with content.

### Application Tier
The backend is developed using Node.js and Express.js. It provides REST APIs, manages application logic, handles authentication and communicates with cloud services and the AI service.

### Data Tier
Azure Cosmos DB stores structured application information, including user details, video metadata, comments and ratings.

### Media Storage
Azure Blob Storage stores uploaded video files and profile images separately from the database.

### AI Service
Ollama provides the AI runtime using the Llama 3.2 3B model. The backend communicates with this service to support AI-powered features.

## 5. AI-Powered Features

### AI Video Search Assistant
Allows users to describe the videos they are looking for using natural-language queries. The AI processes the query alongside available video information to identify relevant videos.

### AI Upload Assistant
Helps creators generate video metadata from their input, including:
- Video title
- Video description
- Category
- Relevant hashtags

### AI Summary Generation
Generates concise summaries from available video or content information, helping users understand the content more easily.

## 6. Azure Cloud Deployment

The frontend and backend are hosted separately using Azure App Service.

| Component | Service |
|---|---|
| Frontend | Azure App Service (`streamsphere-frontend-bk2026`) |
| Backend | Azure App Service (`streamsphere-backend-bk2026`) |
| Database | Azure Cosmos DB |
| Media storage | Azure Blob Storage |
| AI service | Ollama, deployed separately in the Azure environment |

This separation gives the frontend, backend, database and media storage independent responsibilities.

## 7. CI/CD Pipeline

GitHub Actions automates deployment:

1. Code changes are pushed to the `main` branch.
2. GitHub Actions triggers the configured workflow.
3. The workflow checks out the latest source code and installs dependencies.
4. The frontend application is built.
5. The frontend and backend are deployed to their Azure App Services.
6. Deployment credentials are managed using GitHub Actions Secrets.

## 8. Testing

Functional areas verified:

- User registration and login.
- JWT authentication and protected route access.
- Video discovery, search and playback.
- Comments and ratings.
- Profile management and image uploads.
- AI video search, metadata generation and summary generation.
- Backend connectivity with Azure Cosmos DB and Blob Storage.
- Successful Azure deployment.

Performance and large-scale load testing require further work.

## 9. Current Limitations

- The current implementation is a prototype and has not been validated under large production workloads.
- The backend currently runs as a single application instance.
- Dedicated load balancing and automatic scaling policies are not implemented.
- Automatic video transcoding into multiple streaming qualities is not implemented.

## 10. Future Enhancements

- Automatic scaling policies and load balancing.
- Caching to improve response times.
- Video transcoding and adaptive streaming.
- CDN integration for media delivery.
- Load and stress testing.
- Better monitoring and observability.

## 11. Security

- Authentication is implemented using JWT.
- Protected functionality requires authentication.
- Deployment credentials are managed through GitHub Actions Secrets.
- Application secrets (database keys, JWT secret) are read from environment variables, not hard-coded.

## 12. Author

**Bharath Kalyan Voggu** · MSc Computer Science and Business Development, Ulster University
[LinkedIn](https://linkedin.com/in/bharath-kalyan-030052281) · [GitHub](https://github.com/bharathkalyan99999-byte)

## Project Tech Stack and Architecture
This document explains the technology stack and architecture of our project. The backend is implemented using AWS Lambda and Go language, and is automatically deployed through a CI/CD pipeline.

## Technology Stack

1. Backend Language: Go 1.22.2
2. Serverless Computing: AWS Lambda
3. API Management: Amazon API Gateway
4. CI/CD: GitHub Actions
5. External API: OpenAI GPT API
6. Frontend: HTML, CSS, React

## Architecture Overview
### Our application is structured as follows:

1. Frontend (React application)
2. API Gateway
3. AWS Lambda functions (written in Go)
4. OpenAI GPT API

### Flow of user requests:

1. The user sends a request from the frontend.
2. The request is forwarded to the Lambda function through API Gateway.
3. The Lambda function calls the OpenAI GPT API as needed.
4. The result is returned to the frontend through API Gateway.




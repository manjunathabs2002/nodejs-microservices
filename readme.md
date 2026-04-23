# Nodejs Microservices 2026

This project is a social-style backend built with Node.js microservices.

Services:
- API Gateway
- Identity Service
- Post Service
- Media Service
- Search Service
- Redis
- RabbitMQ

Data and integrations:
- MongoDB Atlas (or local MongoDB)
- Cloudinary (for media uploads)

## Architecture

Client calls API Gateway on port 3000.

Gateway routes:
- /v1/auth -> Identity Service /api/auth
- /v1/posts -> Post Service /api/posts
- /v1/media -> Media Service /api/media
- /v1/search -> Search Service /api/search

Event flow:
- Post Service publishes post.created and post.deleted
- Search Service consumes post.created and post.deleted
- Media Service consumes post.deleted

RabbitMQ exchange used by services: facebook_events

## Prerequisites

- Node.js 20+
- npm
- Docker Desktop
- MongoDB Atlas URI or local MongoDB
- Cloudinary account

## Clone and Run

### 1) Clone

		git clone https://github.com/your-username/nodejs-microservices-2025.git
		cd nodejs-microservices-2025

### 2) Create .env files

Create one .env inside each service folder using the templates below.

### 3) Start infrastructure dependencies

		docker compose up -d redis rabbitmq

RabbitMQ management UI:
- http://localhost:15672
- default username: guest
- default password: guest

### 4) Install dependencies for each service

		cd api-gateway && npm install
		cd ../identity-service && npm install
		cd ../post-service && npm install
		cd ../media-service && npm install
		cd ../search-service && npm install
		cd ..

### 5) Run all services (separate terminals)

Terminal 1:

		cd identity-service
		npm run dev

Terminal 2:

		cd post-service
		npm run dev

Terminal 3:

		cd media-service
		npm run dev

Terminal 4:

		cd search-service
		npm run dev

Terminal 5:

		cd api-gateway
		npm run dev

Gateway base URL:
- http://localhost:3000

## Docker Run (all services)

Important:
- docker-compose.yml starts Redis and RabbitMQ containers.
- You still must provide valid .env files for all services.
- For Docker networking, service URLs should use container names.

Run:

		docker compose up -d --build

Check:

		docker compose ps
		docker compose logs -f api-gateway

## Environment Variables

Use this exact format.

### api-gateway/.env (local run)

		PORT=3000
		NODE_ENV=development
		REDIS_URL=redis://localhost:6379
		RABBITMQ_URL=amqp://guest:guest@localhost:5672
		JWT_SECRET=replace_with_strong_secret
		IDENTITY_SERVICE_URL=http://localhost:3001
		POST_SERVICE_URL=http://localhost:3002
		MEDIA_SERVICE_URL=http://localhost:3003
		SEARCH_SERVICE_URL=http://localhost:3004

### api-gateway/.env (docker run)

		PORT=3000
		NODE_ENV=production
		REDIS_URL=redis://redis:6379
		RABBITMQ_URL=amqp://rabbitmq:5672
		JWT_SECRET=replace_with_strong_secret
		IDENTITY_SERVICE_URL=http://identity-service:3001
		POST_SERVICE_URL=http://post-service:3002
		MEDIA_SERVICE_URL=http://media-service:3003
		SEARCH_SERVICE_URL=http://search-service:3004

### identity-service/.env

		PORT=3001
		NODE_ENV=development
		MONGODB_URI=your_mongodb_connection_string
		REDIS_URL=redis://localhost:6379
		JWT_SECRET=replace_with_strong_secret

### post-service/.env

		PORT=3002
		NODE_ENV=development
		MONGODB_URI=your_mongodb_connection_string
		REDIS_URL=redis://localhost:6379
		RABBITMQ_URL=amqp://guest:guest@localhost:5672

### media-service/.env

		PORT=3003
		NODE_ENV=development
		MONGODB_URI=your_mongodb_connection_string
		RABBITMQ_URL=amqp://guest:guest@localhost:5672
		cloud_name=your_cloudinary_cloud_name
		api_key=your_cloudinary_api_key
		api_secret=your_cloudinary_api_secret

### search-service/.env

		PORT=3004
		NODE_ENV=development
		MONGODB_URI=your_mongodb_connection_string
		REDIS_URL=redis://localhost:6379
		RABBITMQ_URL=amqp://guest:guest@localhost:5672

## API Authentication

For protected gateway APIs, send:
- Authorization: Bearer <access_token>

Gateway validates token and forwards x-user-id to downstream services.

## Complete API Reference

All endpoints below are shown as Gateway URLs.

## Identity APIs

### 1) Register

Method and URL:
- POST /v1/auth/register

Headers:
- Content-Type: application/json

Request body:

		{
			"username": "john_doe",
			"email": "john@example.com",
			"password": "secret123"
		}

Validation:
- username: required, min 3, max 50
- email: required, valid email
- password: required, min 6

Expected success response (201):

		{
			"success": true,
			"message": "User registered successfully!",
			"accessToken": "...",
			"refreshToken": "..."
		}

Expected error response (400 example):

		{
			"success": false,
			"message": "User already exists"
		}

### 2) Login

Method and URL:
- POST /v1/auth/login

Headers:
- Content-Type: application/json

Request body:

		{
			"email": "john@example.com",
			"password": "secret123"
		}

Expected success response (200):

		{
			"accessToken": "...",
			"refreshToken": "...",
			"userId": "<mongo_object_id>"
		}

Expected error response (400 example):

		{
			"success": false,
			"message": "Invalid credentials"
		}

### 3) Refresh Token

Method and URL:
- POST /v1/auth/refresh-token

Headers:
- Content-Type: application/json

Request body:

		{
			"refreshToken": "..."
		}

Expected success response (200):

		{
			"accessToken": "...",
			"refreshToken": "..."
		}

Expected error response (400 example):

		{
			"success": false,
			"message": "Invalid refresh token"
		}

### 4) Logout

Method and URL:
- POST /v1/auth/logout

Headers:
- Content-Type: application/json

Request body:

		{
			"refreshToken": "..."
		}

Expected success response (200):

		{
			"success": true,
			"message": "Logged out successfully!"
		}

## Post APIs

All Post APIs require Authorization header.

### 1) Create Post

Method and URL:
- POST /v1/posts/create-post

Headers:
- Content-Type: application/json
- Authorization: Bearer <access_token>

Request body:

		{
			"content": "My first post",
			"mediaIds": []
		}

Validation:
- content: required, min 3, max 5000
- mediaIds: optional array

Expected success response (201):

		{
			"success": true,
			"message": "Post created successfully"
		}

### 2) Get All Posts

Method and URL:
- GET /v1/posts/all-posts?page=1&limit=10

Headers:
- Authorization: Bearer <access_token>

Expected success response (200):

		{
			"posts": [
				{
					"_id": "...",
					"user": "...",
					"content": "My first post",
					"mediaIds": [],
					"createdAt": "...",
					"updatedAt": "..."
				}
			],
			"currentpage": 1,
			"totalPages": 1,
			"totalPosts": 1
		}

### 3) Get Post By ID

Method and URL:
- GET /v1/posts/:id

Headers:
- Authorization: Bearer <access_token>

Expected success response (200):

		{
			"_id": "...",
			"user": "...",
			"content": "My first post",
			"mediaIds": [],
			"createdAt": "...",
			"updatedAt": "..."
		}

Expected not found response (404):

		{
			"message": "Post not found",
			"success": false
		}

### 4) Delete Post

Method and URL:
- DELETE /v1/posts/:id

Headers:
- Authorization: Bearer <access_token>

Expected success response (200):

		{
			"message": "Post deleted successfully"
		}

## Media APIs

All Media APIs require Authorization header.

### 1) Upload Media

Method and URL:
- POST /v1/media/upload

Headers:
- Authorization: Bearer <access_token>
- Content-Type: multipart/form-data

Form-data:
- file: binary file (max 5 MB)

Expected success response (201):

		{
			"success": true,
			"mediaId": "<mongo_object_id>",
			"url": "https://res.cloudinary.com/...",
			"message": "Media upload is successfully"
		}

Expected error response (400 example):

		{
			"message": "No file found!"
		}

### 2) Get Media List

Method and URL:
- GET /v1/media/get

Headers:
- Authorization: Bearer <access_token>

Current implementation behavior:
- If user has no media, service returns 404 with:

		{
			"success": false,
			"message": "Cann't find any media for this user"
		}

- If media exists, response is intended to return list, but current code path does not send the success payload. This should be fixed in service code.

## Search APIs

All Search APIs require Authorization header.

### 1) Search Posts

Method and URL:
- GET /v1/search/posts?query=hello

Headers:
- Authorization: Bearer <access_token>

Query params:
- query: text to search in indexed post content

Expected success response (200):

		[
			{
				"_id": "...",
				"postId": "...",
				"userId": "...",
				"content": "My first post",
				"createdAt": "...",
				"updatedAt": "...",
				"score": 1.23
			}
		]

## End-to-End Flow (recommended order)

1. Register user
- POST /v1/auth/register

2. Login user
- POST /v1/auth/login
- Save accessToken and refreshToken

3. Upload media (optional)
- POST /v1/media/upload
- Save returned mediaId

4. Create post
- POST /v1/posts/create-post
- If media uploaded, pass mediaIds array

5. List posts
- GET /v1/posts/all-posts

6. Search posts
- GET /v1/search/posts?query=your_text

7. Get single post
- GET /v1/posts/:id

8. Delete post (optional)
- DELETE /v1/posts/:id

9. Refresh token when needed
- POST /v1/auth/refresh-token

10. Logout
- POST /v1/auth/logout

## Common Headers by API Group

Public endpoints:
- POST /v1/auth/register
- POST /v1/auth/login
- POST /v1/auth/refresh-token
- POST /v1/auth/logout

Protected endpoints:
- All /v1/posts/*
- All /v1/media/*
- All /v1/search/*

Protected header format:

		Authorization: Bearer <access_token>

## Troubleshooting

1. Cannot connect to Redis or RabbitMQ
- Ensure docker compose up -d redis rabbitmq is running.

2. MongoDB connection failures
- Verify MONGODB_URI in every service .env file.

3. Cloudinary upload fails
- Verify cloud_name, api_key, api_secret in media-service .env.

4. 401 Authentication required on protected APIs
- Ensure Authorization header includes valid Bearer token from login/register.

5. Search does not return latest post immediately
- Ensure RabbitMQ is running and Search Service is active to consume post.created events.

## Notes

- Keep secrets only in .env files and never commit them.
- Add this to .gitignore:

		.env
		*/.env
		node_modules

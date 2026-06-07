# URLs (Uniform Resource Locator) and Endpoints
https://www.google.com/courses/page?id=1

https = protocol
www.google.com = domain name
/courses/path = path to server
?id=1 = query parameter always in key value pair -> ?key=value

# Request/Response

We as users interact with the Frontend/client/website. We ask for services and sends request to the backend/API server that runs our query and give us a response.

e.g- I want to buy a jacket, I add my choice to the cart, add my address and pay the amount through Frontend, the backend saves the address and checks wether the payment was done or not, if yes it places the order.

Request Components:
Type/Method
Path
Body
Headers

Response Components:
Status code (200: Ok, 404: Not Found)
Body
Headers

# API (Application Programming Interface)

Endpoint /cars

GET /cars 
Lists all the cars in the database

GET /cars/{carId}
Retrieve a specific car based on Id

DELETE /cars/{carId}
Deletes a car based on their Id

POST /cars
Create a car

PUT /cars/{carId}
Method to update a car

We send these requests to the backend for whatever work we want to do.
An API is like a backend server that handles all data operations like creating, reading, updating and deleting. It performs all the ops in a secure way and return that data to frontend.

# HTTP (Hyper Text Transfer Protocol) Status Code
e.g - 
200 Ok
201 Created
202 Accepted

400 Bad request
401 Unauthorized
404 Not found

# What we learned in this FastAPI project

## What is FastAPI?
- FastAPI is a Python tool for building APIs (Application Programming Interfaces).
- It turns Python functions into web routes that accept requests and return responses.
- It is fast, easy to write, and generates automatic API docs.

## Main files in this project
- `app/app.py` - the main server file. It creates the FastAPI app and defines endpoints.
- `app/db.py` - database setup and models.
- `app/schemas.py` - data models for request and response validation.
- `app/users.py` - authentication setup using FastAPI Users.
- `app/images.py` - ImageKit client configuration for file uploads.
- `.env` - environment variables for secrets like ImageKit keys.

## How the app starts
- `FastAPI()` creates the app instance.
- `lifespan` function runs once when the app starts, and it creates database tables.
- `app.include_router(...)` adds groups of routes from other parts of the code.

## Authentication and users
- This app uses `fastapi_users` for user login, registration, verification, and password reset.
- The `/auth/jwt/login` route is for logging in and getting a JWT token.
- The token is required for protected routes like `/upload`, `/feed`, and `/posts/{post_id}`.
- `current_active_user` checks the logged-in user and only lets valid users use protected routes.

## Upload endpoint (`POST /upload`)
- This route is used to upload images or videos.
- It receives a file and a caption from the client.
- The file is saved temporarily on disk.
- Then it uploads the file to ImageKit using `imagekit.files.upload(...)`.
- If upload succeeds, it saves a `Post` record in the database.
- The `Post` includes: user id, caption, file url, file type, file name.

## Feed endpoint (`GET /feed`)
- This route returns all posts from the database.
- It orders posts by newest first.
- It also adds the email of each post owner.
- It checks if the current user owns each post, so the UI can know who can delete it.

## Delete endpoint (`DELETE /posts/{post_id}`)
- This route removes a post by its unique id.
- It converts the `post_id` string into a UUID.
- If the post does not exist, it returns `404 Not Found`.
- If the logged-in user is not the owner, it returns `403 Forbidden`.

## Database model overview
- `User` model comes from FastAPI Users and stores user credentials and identity.
- `Post` model stores uploads with fields:
  - `id`, `user_id`, `caption`, `url`, `file_type`, `file_name`, `created_at`
- The app uses `sqlalchemy` with `sqlite+aiosqlite` for async database access.
- `create_db_and_tables()` creates database tables automatically when the app starts.

## Schemas and validation
- `app/schemas.py` defines data shapes using Pydantic.
- `PostCreate` and `PostResponse` describe the data structure of posts.
- `UserRead`, `UserCreate`, `UserUpdate` are used by FastAPI Users for auth.
- Schemas help make sure the app receives the right data and returns the right data.

## ImageKit and environment variables
- `app/images.py` creates the ImageKit client.
- It uses `IMAGEKIT_PRIVATE_KEY` and `IMAGEKIT_URL` from `.env`.
- This means secret keys are not stored in code.
- In this project, the public key is not needed for backend uploads.

## How to run this project
1. Activate the virtual environment: `\.venv\Scripts\Activate.ps1`
2. Run the server: `python -m uvicorn app.app:app --reload`
3. Open docs at `http://127.0.0.1:8000/docs`

## How the pieces connect
- Frontend/client sends a request to the backend API.
- FastAPI routes in `app/app.py` receive the request.
- Protected routes require a valid JWT token.
- `app/images.py` handles uploading files to ImageKit.
- `app/db.py` handles saving and reading data from the database.
- `app/schemas.py` makes sure data is valid.
- `.env` stores secret keys safely.

## Why this is useful
- This project teaches how to build a real API with login and file upload.
- It shows how to connect authentication, database, and external file storage.
- It is a small example of a social feed or upload service.

## Important terms
- API: a backend interface that answers requests.
- Endpoint: one URL route like `/upload` or `/feed`.
- JWT: token used to prove who is logged in.
- Schema: rules for what data should look like.
- Router: a group of routes added to the app.
- Dependency: a value passed into a route automatically, like the current user.

## Final note
- If you are not sure what FastAPI is, think of it as a way to write web APIs with Python functions.
- It handles the HTTP details for you and gives you a clean way to build backend logic.
- The project is a working example of storing users, uploading files, and showing a feed.


---
title: "Video Game REST API Tutorial"
description: "How to use my video game API with Laravel and MySQL"
draft: false
---

This API stores and manages video game information using Laravel and MySQL. It has 10 resource endpoints, including three that require authentication.

The API runs in Docker. See the [Docker deployment guide](/projects/docker-deployment/) for setup instructions.

## Changes from the Project 1 Plan

| Original PHP Plan | Project 2 |
|---|---|
| Plain PHP | Laravel |
| PDO and SQL | Eloquent ORM |
| Manual token authentication | Laravel Sanctum |
| Local web server | Docker and NGINX |

## Endpoints

| # | Method | Endpoint | Authentication |
|---|---|---|---|
| 1 | GET | /api/games | None |
| 2 | GET | /api/games/{id} | None |
| 3 | POST | /api/games | Bearer token |
| 4 | PUT | /api/games/{id} | Bearer token |
| 5 | DELETE | /api/games/{id} | Bearer token |
| 6 | GET | /api/games/genre/{genre} | None |
| 7 | GET | /api/games/platform/{platform} | None |
| 8 | GET | /api/games/rating/{rating} | None |
| 9 | GET | /api/games/search/{title} | None |
| 10 | GET | /api/games/recent | None |

## Database

The games table stores the following information:

- id
- title
- genre
- platform
- rating
- release_year
- created_at
- updated_at

Laravel migrations create the tables and seeders add sample games and a demo user.

## Authentication

The API uses Laravel Sanctum for Bearer token authentication.

Log in using the local demo account:

```bash
curl -X POST http://localhost:8000/api/login \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"email":"demo@example.com","password":"password123"}'
```

A successful login returns HTTP 200 and a token.

Use the returned token in the Authorization header for protected endpoints.

The following examples use $TOKEN to represent that token. Set it in your terminal before running protected requests.

## 1. Get All Games

```bash
curl -H "Accept: application/json" \
  http://localhost:8000/api/games
```

Response: HTTP 200 with an array of all games.

Example response excerpt:

```json
[
  {
    "id": 1,
    "title": "Red Dead Redemption 2",
    "genre": "Action",
    "platform": "PS4",
    "rating": "M",
    "release_year": 2018
  }
]
```

## 2. Get a Game by ID

```bash
curl -H "Accept: application/json" \
  http://localhost:8000/api/games/1
```

Response: HTTP 200 with the requested game object. If the game does not exist, the response is HTTP 404.

## 3. Create a Game

```bash
curl -X POST http://localhost:8000/api/games \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Game","genre":"Action","platform":"PC","rating":"T","release_year":2026}'
```

Response: HTTP 201 with the newly created game, including its ID.

Save the returned ID for the update and delete examples.

Missing or invalid fields return HTTP 422.

## 4. Update a Game

Set $ID to the ID of the test game created above.

```bash
curl -X PUT http://localhost:8000/api/games/$ID \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Updated Test Game"}'
```

Response: HTTP 200 with the updated game object.

## 5. Delete a Game

```bash
curl -X DELETE http://localhost:8000/api/games/$ID \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN"
```

Response: HTTP 200.

```json
{"message":"Game deleted"}
```

Requesting the deleted game again returns HTTP 404.

## 6. Filter Games by Genre

```bash
curl -H "Accept: application/json" \
  http://localhost:8000/api/games/genre/Action
```

Response: HTTP 200 with an array of games in the Action genre.

## 7. Filter Games by Platform

```bash
curl -H "Accept: application/json" \
  http://localhost:8000/api/games/platform/PC
```

Response: HTTP 200 with an array of PC games.

## 8. Filter Games by Rating

```bash
curl -H "Accept: application/json" \
  http://localhost:8000/api/games/rating/M
```

Response: HTTP 200 with an array of games rated M.

## 9. Search Games by Title

```bash
curl -H "Accept: application/json" \
  http://localhost:8000/api/games/search/Skyrim
```

Response: HTTP 200 with an array of games containing Skyrim in the title.

## 10. Get Recent Games

```bash
curl -H "Accept: application/json" \
  http://localhost:8000/api/games/recent
```

Response: HTTP 200 with up to five of the most recently added games.

## Logout

```bash
curl -X POST http://localhost:8000/api/logout \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN"
```

Response: HTTP 200. The current token is revoked and can no longer be used.

## HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Game created |
| 401 | Missing or invalid token |
| 404 | Game not found |
| 422 | Validation failed |

## Testing

The API was tested using the test_curl.sh script.

```bash
cd code
bash test_curl.sh
```

All 18 automated tests passed, including authentication, validation, CRUD operations, and token revocation.

The browser test client is available at:

http://localhost:8000/test_client.html

## Source Code

[Video Game REST API GitHub Repository](https://github.com/Johnsonj151/ase230-project2)

## References

- ASE 230 Module 2: Laravel, Eloquent, and Sanctum course materials.
- ASE 230 Module 3: Hugo documentation examples.
- ASE 230 Project 2 documentation template.

## API Testing Screenshots

### Automated cURL Tests

![All API tests passed](/images/api-interface.png)

### Successful Login

![Successful login](/images/browser-login.png)

### Retrieving Games

![GET request returning games](/images/browser-games.png)

### Creating a Game

![Game created with HTTP 201](/images/browser-create.png)

### Deleting a Game

![Game deleted successfully](/images/browser-delete.png)

### Unauthorized Access

![Unauthorized request returning HTTP 401](/images/browser-unauthorized.png)

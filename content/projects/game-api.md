---
title: "Video Game REST API"
draft: false
---

## Project Overview

This API manages a collection of video games using Laravel, MySQL, and Docker. Users can view and search games without logging in. Creating, updating, and deleting games requires a bearer token.

## API Endpoints

| Method | Endpoint | Authentication |
|---|---|---|
| GET | /api/games | No |
| GET | /api/games/1 | No |
| GET | /api/games/genre/Action | No |
| GET | /api/games/platform/PC | No |
| GET | /api/games/rating/M | No |
| GET | /api/games/search/Skyrim | No |
| GET | /api/games/recent | No |
| POST | /api/games | Yes |
| PUT | /api/games/1 | Yes |
| DELETE | /api/games/1 | Yes |
| POST | /api/login | No |
| POST | /api/logout | Yes |

## Authentication

Laravel Sanctum provides bearer token authentication. Users receive a token after logging in and include it in the Authorization header when accessing protected endpoints.

## Testing

The API was tested using cURL and a browser-based test page.

All 18 automated API tests passed.

## HTTP Status Codes

- 200: Successful request
- 201: Game created
- 401: Unauthorized
- 404: Game not found
- 422: Validation error

### GET /api/games

```bash
curl http://localhost:8000/api/games
```

```json
[{"id":1,"title":"Red Dead Redemption 2","genre":"Action","platform":"PS4","rating":"M","release_year":2018,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"},{"id":2,"title":"Skyrim","genre":"RPG","platform":"PC","rating":"M","release_year":2011,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"},{"id":3,"title":"Minecraft","genre":"Sandbox","platform":"PC","rating":"E10+","release_year":2011,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"},{"id":4,"title":"God of War Ragnarok","genre":"Action","platform":"PS5","rating":"M","release_year":2022,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"},{"id":5,"title":"Halo Infinite","genre":"Shooter","platform":"Xbox","rating":"T","release_year":2021,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"}]
```

### GET /api/games/1

```bash
curl http://localhost:8000/api/games/1
```

```json
{"id":1,"title":"Red Dead Redemption 2","genre":"Action","platform":"PS4","rating":"M","release_year":2018,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"}
```

### GET /api/games/genre/Action

```bash
curl http://localhost:8000/api/games/genre/Action
```

```json
[{"id":1,"title":"Red Dead Redemption 2","genre":"Action","platform":"PS4","rating":"M","release_year":2018,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"},{"id":4,"title":"God of War Ragnarok","genre":"Action","platform":"PS5","rating":"M","release_year":2022,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"}]
```

### GET /api/games/platform/PC

```bash
curl http://localhost:8000/api/games/platform/PC
```

```json
[{"id":2,"title":"Skyrim","genre":"RPG","platform":"PC","rating":"M","release_year":2011,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"},{"id":3,"title":"Minecraft","genre":"Sandbox","platform":"PC","rating":"E10+","release_year":2011,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"}]
```

### GET /api/games/rating/M

```bash
curl http://localhost:8000/api/games/rating/M
```

```json
[{"id":1,"title":"Red Dead Redemption 2","genre":"Action","platform":"PS4","rating":"M","release_year":2018,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"},{"id":2,"title":"Skyrim","genre":"RPG","platform":"PC","rating":"M","release_year":2011,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"},{"id":4,"title":"God of War Ragnarok","genre":"Action","platform":"PS5","rating":"M","release_year":2022,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"}]
```

### GET /api/games/search/Skyrim

```bash
curl http://localhost:8000/api/games/search/Skyrim
```

```json
[{"id":2,"title":"Skyrim","genre":"RPG","platform":"PC","rating":"M","release_year":2011,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"}]
```

### GET /api/games/recent

```bash
curl http://localhost:8000/api/games/recent
```

```json
[{"id":5,"title":"Halo Infinite","genre":"Shooter","platform":"Xbox","rating":"T","release_year":2021,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"},{"id":4,"title":"God of War Ragnarok","genre":"Action","platform":"PS5","rating":"M","release_year":2022,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"},{"id":3,"title":"Minecraft","genre":"Sandbox","platform":"PC","rating":"E10+","release_year":2011,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"},{"id":2,"title":"Skyrim","genre":"RPG","platform":"PC","rating":"M","release_year":2011,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"},{"id":1,"title":"Red Dead Redemption 2","genre":"Action","platform":"PS4","rating":"M","release_year":2018,"created_at":"2026-12-12T02:17:20.000000Z","updated_at":"2026-12-12T02:17:20.000000Z"}]
```

## Protected Endpoint Examples

Replace TOKEN with the bearer token received after login.

### POST /api/login

```bash
curl -X POST http://localhost:8000/api/login \
-H "Accept: application/json" \
-H "Content-Type: application/json" \
-d '{"email":"demo@example.com","password":"password123"}'
```

Expected response: HTTP 200

```json
{"token":"TOKEN"}
```

### POST /api/games

```bash
curl -X POST http://localhost:8000/api/games \
-H "Authorization: Bearer TOKEN" \
-H "Accept: application/json" \
-H "Content-Type: application/json" \
-d '{"title":"Test Game","genre":"Action","platform":"PC","rating":"T","release_year":2026}'
```

Expected response: HTTP 201 with the newly created game as JSON.

### PUT /api/games/{id}

Replace ID with the ID of the newly created game.

```bash
curl -X PUT http://localhost:8000/api/games/ID \
-H "Authorization: Bearer TOKEN" \
-H "Accept: application/json" \
-H "Content-Type: application/json" \
-d '{"title":"Updated Game","genre":"Action","platform":"PC","rating":"T","release_year":2026}'
```

Expected response: HTTP 200 with the updated game as JSON.

### DELETE /api/games/{id}

```bash
curl -X DELETE http://localhost:8000/api/games/ID \
-H "Authorization: Bearer TOKEN" \
-H "Accept: application/json"
```

Expected response: HTTP 200.

### POST /api/logout

```bash
curl -X POST http://localhost:8000/api/logout \
-H "Authorization: Bearer TOKEN" \
-H "Accept: application/json"
```

Expected response: HTTP 200. The token is revoked.

### Unauthorized Request

```bash
curl -X POST http://localhost:8000/api/games \
-H "Accept: application/json"
```

Response: HTTP 401

```json
{"message":"Unauthenticated."}
```

## Project Screenshots

### Database and API Response

![API test results](/images/api-tests.png)

### Automated API Test Results

![Video Game API interface](/images/api-interface.png)

### Docker Containers

![Running Docker containers](/images/docker-containers.png)

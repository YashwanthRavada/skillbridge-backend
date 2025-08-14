# SkillBridge Backend

SkillBridge is a session management platform that allows users to create, manage, and participate in educational or training sessions. This backend is built with Spring Boot, uses JWT for authentication, and follows RESTful best practices.

## Features

- **User Registration & Authentication** (JWT-based)
- **Session Management**: Create, update, delete, and view sessions
- **Session Status**: Automatic status updates (UPCOMING, ONGOING, COMPLETED)
- **Save/Unsave Sessions**: Users can bookmark sessions
- **View My Sessions**: See sessions created by the logged-in user
- **View Saved Sessions**: See sessions the user has saved
- **Role-based Authorization**: Only creators can update/delete their sessions
- **Consistent API Response Structure**
- **Global Exception Handling**

## Tech Stack

- Java 17
- Spring Boot 3
- Spring Security (JWT)
- Spring Data JPA
- PostgreSQL
- Lombok

## Setup

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd skillbridge-backend
   ```
2. **Configure Database**
   - Update your `application.properties` with your PostgreSQL credentials.
3. **Build and Run**
   ```bash
   ./mvnw spring-boot:run
   ```
4. **API is available at**: `http://localhost:8080`

## API Endpoints

### Authentication

- `POST /api/auth/register` — Register a new user
- `POST /api/auth/login` — Login and receive JWT token

### Sessions

- `GET /api/sessions` — List all sessions
- `POST /api/sessions` — Create a session (auth required)
- `PUT /api/sessions/{sessionId}` — Update a session (creator only)
- `DELETE /api/sessions/{sessionId}` — Delete a session (creator only)
- `GET /api/sessions/my-sessions` — List sessions created by the logged-in user

### Saved Sessions

- `POST /api/sessions/{sessionId}/save` — Save a session
- `DELETE /api/sessions/{sessionId}/unsave` — Remove a saved session
- `GET /api/sessions/saved` — List saved sessions

## Example: Register & Login

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "password": "yourpassword"
  }'

curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com",
    "password": "yourpassword"
  }'
```

## Example: Create Session

```bash
curl -X POST http://localhost:8080/api/sessions \
  -H "Authorization: Bearer <JWT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Spring Boot Workshop",
    "date": "2024-06-10",
    "meetingLink": "https://meet.google.com/abc-defg-hij",
    "category": "Tech",
    "maxParticipants": 30,
    "agenda": "Learn Spring Boot",
    "timezone": "UTC",
    "startTime": "10:00:00",
    "endTime": "12:00:00"
  }'
```

## API Response Structure

All responses follow this format:

```json
{
  "success": true,
  "message": "Operation successful",
  "data": { ... }
}
```

## Error Handling

- All errors return a JSON object with `success: false` and a descriptive `message`.
- Validation, authentication, and database errors are handled globally.

## Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

## License

[MIT](LICENSE)

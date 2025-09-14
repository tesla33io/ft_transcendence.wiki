# File structure

```
ft_transcendence/
|---- services/       ..................  # Each microservice lives here
|    |---- gateway/      ...............  # API gateway / frontend backend
|    |---- auth-service/
|    |---- user-service/
|    |---- game-service/
|    |---- tournament-service/
|---- frontend/   .......................  # Frontend related files, templates, etc.
|---- shared/   .........................  # Shared types, DTOs, events
|---- scripts/    .......................  # Devops, testing, migration, seeding
|---- docs/     .........................  # API specs, internal technical docs...
```

`auth-service` and `user-service` might be combined for this project.
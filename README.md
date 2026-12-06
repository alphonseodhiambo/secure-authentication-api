# secure-authentication-api

ASP.NET Core JWT demo with password hashing, role authorization and login throttling. Single configured demo user; no refresh tokens.

## Run locally

```sh
export JWT_SECRET=replace-with-at-least-32-random-bytes
export DEMO_PASSWORD=replace-with-strong-password
dotnet run --project Auth.csproj
```

## Architecture

```mermaid
flowchart LR
Client --> AuthAPI --> JWT
```

Demo project; review security, configuration and tests before production use. No client data.

POST /login with username demo and configured password. Send returned token as Bearer to /profile. /admin intentionally returns 403 for Reader.

# L02P02-TUM-Social-App-[Strangler-Pattern]-Exercise

A minimal social app showcasing the **strangler pattern**: distinct features live in separate microservices (login, tweet, follow) while a simple client coordinates calls. This allows incrementally replacing legacy parts behind stable interfaces.


- **Services**
  - **login microservice** — user authentication
  - **tweet microservice** — create and delete tweets
  - **follow microservice** — follow and unfollow users

- **Client** (console app) orchestrates calls to the services.

## Structure

- `login-microservice/`  
- `tweet-microservice/`  
- `follow-microservice/`  
- `src/EIST24L03PB01/` - Main application logic and client.

## Building and Running

To build all microservices, run:

```sh
./gradlew build
```

To start each microservice:

```sh
cd login-microservice
./gradlew bootRun
```
Repeat for `tweet-microservice` and `follow-microservice`.

## Usage

Run the main application in `src/EIST24L03PB01/Main.java` to interact with the microservices.

## Architecture and Key Decisions
- Synchronous REST between client and services
- Bounded contexts per capability (login, tweet, follow)
- Stateless in memory data for demonstration
- Default ports: login 8080, tweet 8081, follow 8082

## Features
- Authenticate a user
- Post and delete a tweet
- Follow and unfollow another user
- End to end flow via a simple console client


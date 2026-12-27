# 🌍 LudeLingo

<p>
  <img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET" />
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

## 📖 About

LudeLingo is a language-learning application made of an Angular frontend, an ASP.NET Core Web API and a SQL Server database.

This repository is the **entry point**: it contains the Docker Compose setup that builds and runs the whole application with a single command. The source code lives in two separate repositories:

| Part | Repository | Stack |
|---|---|---|
| Frontend | [LudeLingo-Frontend](https://github.com/MikolajMal/LudeLingo-Frontend) | Angular, Nginx |
| Backend | [LudeLingo-Api](https://github.com/MikolajMal/LudeLingo-Api) | ASP.NET Core, EF Core |

## 🏗️ Architecture

```mermaid
flowchart LR
    Browser -->|localhost:4444| Frontend["frontend<br/>Nginx + Angular"]
    Frontend -->|/api| Api["api<br/>ASP.NET Core"]
    Api --> Db[("sqlserver<br/>SQL Server 2022")]
```

- Nginx serves the Angular app and proxies every `/api` request to the backend, so the browser talks to a single address.
- The API applies EF Core migrations and seeds the database on startup.
- The database keeps its data in a Docker volume, so it survives container restarts.

## 🚀 Getting Started

### Run the whole application (recommended)

The quickest way to try LudeLingo is the Docker Compose setup in the [LudeLingo](https://github.com/MikolajMal/LudeLingo) repository. It builds the frontend, the API and the database and starts them with one command, so nothing else needs to be installed.

**Prerequisites:** [Docker](https://www.docker.com/products/docker-desktop/) with Docker Compose and [Git](https://git-scm.com/). Nothing else needs to be installed: no .NET, Node.js or SQL Server.

**1. Clone the repository**

```bash
git clone https://github.com/MikolajMal/LudeLingo.git
cd LudeLingo
```

**2. Create the environment file**

macOS / Linux / Git Bash:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
copy .env.example .env
```

`.env` holds the password of the SQL Server `sa` user. The example value works out of the box, and you can change it before the first start.

**3. Build and run**

```bash
docker compose up --build
```

The first run takes a few minutes: Docker downloads the source code of both applications from GitHub, builds their images and waits for the database to become healthy before starting the API.

**4. Open the app**

| What | Address |
|---|---|
| Application | <http://localhost:4444> |
| API (Swagger UI) | <http://localhost:5175/swagger> |
| SQL Server | `127.0.0.1,1433`, user `sa`, password from `.env` |

## 🛑 Stopping

Stop the containers and keep the database data:

```bash
docker compose down
```

Stop the containers and delete the database as well:

```bash
docker compose down -v
```

The SQL Server password is applied only when the database volume is created. If you change it in `.env` later, run `docker compose down -v` first.

## 🧰 Troubleshooting

- **A port is already in use:** stop whatever uses ports `4444`, `5175` or `1433`, or change the left-hand side of the mapping in `docker-compose.yaml` (for example `"8080:80"`).
- **The database does not start:** the password must meet SQL Server's complexity rules (at least 8 characters, with upper and lower case letters, digits and a symbol).
- **The first start is slow:** the API waits for SQL Server to pass its health check, which can take up to a minute.

## 🔗 Related Repositories

- **Frontend (Angular):** [MikolajMal/LudeLingo-Frontend](https://github.com/MikolajMal/LudeLingo-Frontend)
- **Backend (ASP.NET Core Web API):** [MikolajMal/LudeLingo-Api](https://github.com/MikolajMal/LudeLingo-Api)

# .NET, Docker & MySQL Cheatsheet

Quick reference for building a .NET Web API with Entity Framework Core and MySQL. Intended for **Software Development III** showcase projects.

**Prerequisites:** .NET SDK, Docker (optional), MySQL client, and EF Core tools (`dotnet tool install --global dotnet-ef`).

---

## Typical workflow

```mermaid
flowchart LR
  A[Create solution] --> B[Add projects]
  B --> C[Add references]
  C --> D[Add EF package]
  D --> E[Add migration]
  E --> F[Update database]
```

---

### .NET project & solution

**Create a new Web API (controller-based)**

```bash
dotnet new webapi --use-controllers -o MyWebApiProject
```

Creates a new ASP.NET Core Web API project using the controller-based style (not minimal APIs), with output in the folder `MyWebApiProject`.

**Create a new class library**

```bash
dotnet new classlib -n MyLibrary
```

Creates a new class library project named `MyLibrary` with no web stack (e.g. for Domain or Application layers).

**Create a new solution**

```bash
dotnet new sln -n MySolution
```

Creates a new solution file; run this from your repo root before adding projects.

**Add a project to the solution**

```bash
dotnet sln add Path/To/YourProject/YourProject.csproj
```

Adds the given `.csproj` to the solution. Run from the directory that contains the `.sln` file.

---

### .NET build & run

**Build**

```bash
dotnet build
```

Builds the project or solution in the current directory and restores NuGet packages if needed.

**Run**

```bash
dotnet run
```

Builds (if necessary) and runs the project—e.g. starts the Web API.

**Restore packages only**

```bash
dotnet restore
```

Restores NuGet packages for the project or solution without building.

**Run with hot reload (watch)**

```bash
dotnet watch run
```

Runs the project and automatically rebuilds and restarts when you change code—useful during development.

**Clean build outputs**

```bash
dotnet clean
```

Removes build outputs (e.g. `bin` and `obj`). Use before a fresh `dotnet build` when things get out of sync.

---

### .NET references & packages

**Add a project reference (generic)**

```bash
dotnet add <PROJECT> reference <PROJECT_REFERENCES>
```

Adds one or more project references to the specified project. Replace `<PROJECT>` with the `.csproj` that should depend on the others, and `<PROJECT_REFERENCES>` with the referenced `.csproj` path(s).

**Add a project reference (example)**

```bash
dotnet add .\Books.Application\Books.Application.csproj reference .\Books.Domain\Books.Domain.csproj
```

Makes `Books.Application` depend on `Books.Domain` so it can use its types.

**Add a NuGet package**

```bash
dotnet add package Pomelo.EntityFrameworkCore.MySql --version 9.0.0
```

Adds the Pomelo MySQL provider for Entity Framework Core at version 9.0.0 to the project in the current directory. Omit `--version` to get the latest.

**List installed packages**

```bash
dotnet list package
```

Shows NuGet packages installed in the current project. Add `--outdated` to see which have newer versions.

---

### Entity Framework Core

Install the EF Core CLI once (if not already installed):

```bash
dotnet tool install --global dotnet-ef
```

**Add a migration**

```bash
dotnet ef migrations add Initial --project {csproject file}
```

Creates a new migration named "Initial". Use `--project` to point to the project that contains your `DbContext` (often the API or startup project). Replace `{csproject file}` with the path to that `.csproj`.

**Apply migrations to the database**

```bash
dotnet ef database update --project {cs project file}
```

Applies all pending migrations to the database. Use the same `--project` path as for migrations.

**Remove the last migration**

```bash
dotnet ef migrations remove --project {csproject file}
```

Removes the most recently added migration. Only safe if that migration has not yet been applied to the database.

---

### Docker

**List running containers**

```bash
docker ps
```

Lists running containers so you can get the container ID or name for `docker exec`.

**Open a shell inside a container**

```bash
docker exec -it {container} bash
```

Opens an interactive bash shell inside the running container. Replace `{container}` with the container ID or name from `docker ps`. Use `sh` instead of `bash` if the image does not include bash.

**Build an image**

```bash
docker build -t myapi:latest .
```

Builds a Docker image from the Dockerfile in the current directory and tags it as `myapi:latest`.

**Run a container (e.g. MySQL)**

```bash
docker run -d --name mysql-dev -e MYSQL_ROOT_PASSWORD=yourpassword -p 3306:3306 mysql:8
```

Runs MySQL 8 in the background (`-d`), names the container `mysql-dev`, sets the root password, and maps port 3306 so your app can connect to `localhost:3306`.

---

### MySQL

**Connect to MySQL (local / default host)**

```bash
mysql -u root -p
```

Connects to the MySQL server as user `root`. The `-p` option prompts for the password. Use from the host machine or from inside a container after `docker exec`.

**Connect to MySQL (remote or specific host)**

```bash
mysql -u root -p -h hostname
```

Same as above but connects to the server at `hostname` (e.g. `localhost`, an IP, or a Docker service name).

**Quick SQL commands (inside `mysql`)**

| Command | Description |
|--------|-------------|
| `SHOW DATABASES;` | List all databases. |
| `USE your_database;` | Switch to a database (e.g. the one your app uses). |
| `SHOW TABLES;` | List tables in the current database. |
| `DESCRIBE table_name;` | Show columns and types for a table. |
| `EXIT` or `QUIT` | Leave the MySQL shell. |

---

### .NET testing

**Create a test project (xUnit)**

```bash
dotnet new xunit -n MyProject.Tests
```

Creates an xUnit test project. Add a reference to the project under test (e.g. `dotnet add reference ../MyWebApiProject/MyWebApiProject.csproj`).

**Run tests**

```bash
dotnet test
```

Builds and runs all tests in the solution or in the current project. Use `--filter "FullyQualifiedName~TestName"` to run a single test.

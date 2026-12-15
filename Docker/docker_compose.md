Let's learn Docker Compose from the fundamentals, using your Marketplace application as our practical example.

Your goal is to manage Redis, PostgreSQL and their GUI tools entirely through a `docker-compose.yml` file.

You should only need to:

1. Open Docker Desktop to start the Docker Engine.
2. Open Terminal.
3. Run one command: `docker compose up -d`.

Docker Compose will handle pulling images, creating containers, assigning names, mapping ports, creating volumes and starting services.

# **1. What exactly is docker-compose.yml?**

A `docker-compose.yml` file is a configuration file in which you describe the containers you want Docker to run.

Think of it as a set of instructions to Docker.

For example, instead of manually running:

```
docker run -d \
  --name marketplace-redis \
  -p 6379:6379 \
  -v marketplace_redis_data:/data \
  redis:7-alpine
```

You describe the same configuration in YAML:

```
services:
  redis:
    image: redis:7-alpine
    container_name: marketplace-redis
    ports:
      - "6379:6379"
    volumes:
      - marketplace_redis_data:/data

volumes:
  marketplace_redis_data:
```

Docker Compose reads this file and creates the container for you.

# **2. Understand the important YAML properties**

Let's understand each property individually.

## **A. services**

```
services:
```

This is the root section where you define the applications or services Docker should run.

For example:

```
services:
  redis:
  postgres:
  pgadmin:
```

Each service generally represents one container (though Compose can run multiple replicas in other configurations).

## **B. image**

```
image: redis:7-alpine
```

This tells Docker which image to use.

The format is:

```
image: IMAGE_NAME:TAG
```

Examples:

| Image                       | Purpose               |
| --------------------------- | --------------------- |
| `redis:7-alpine`            | Redis version 7       |
| `postgres:17-alpine`        | PostgreSQL version 17 |
| `dpage/pgadmin4:latest`     | pgAdmin               |
| `redis/redisinsight:latest` | RedisInsight          |

**What happens if the image isn't available locally?**

Docker Compose pulls it from the configured container registry, usually Docker Hub.

You don't need to manually execute `docker pull`.

## **C. container_name**

```
container_name: marketplace-redis
```

This defines the actual name of the Docker container.

Without this property, Docker Compose generates a name based on your project and service.

I recommend explicit names for your local development infrastructure.

## **D. ports**

```
ports:
  - "6379:6379"
```

This is one of the most important concepts.

The format is:

```
HOST_PORT:CONTAINER_PORT
```

## **Port mapping example**

**Your MacBook**

# **6379**

Host port

**Redis container**

# **6379**

Container port

This means:

- Your Spring Boot application on your Mac connects to `localhost:6379`.
- Docker forwards that connection to port `6379` inside the Redis container.

You can also change the host port:

```
ports:
  - "6380:6379"
```

Now your Mac connects through `localhost:6380`, but Redis still listens on port `6379` inside its container.

## **E. volumes**

This is critical for database persistence.

```
volumes:
  - marketplace_redis_data:/data
```

Redis stores its data inside `/data` in the container.

We attach that directory to a Docker named volume called `marketplace_redis_data`.

## **How volume persistence works**

**Redis container**

/data

**marketplace_redis_data**

Docker-managed persistent storage

Even if you delete the container, the named volume remains.

When you create a new container and attach the same volume, Redis can access the previous data.

**Important distinction:**

- Container = Running application.
- Image = Template used to create the container.
- Volume = Persistent data storage.

## **F. Top-level volumes**

You might have noticed that we declared the volume twice:

```
services:
  redis:
    volumes:
      - marketplace_redis_data:/data

volumes:
  marketplace_redis_data:
```

Why twice?

**Inside the service:**

```
volumes:
  - marketplace_redis_data:/data
```

This says: attach the named volume to the container's `/data` directory.

**At the root level:**

```
volumes:
  marketplace_redis_data:
```

This tells Docker Compose to create and manage that named volume if it doesn't already exist.

One useful detail: Compose normally prefixes volume names with the project name. If you want to use an exact volume name, specify it explicitly:

```
volumes:
  marketplace_redis_data:
    name: marketplace_redis_data
```

This is especially useful because your Redis volume was previously created manually using `docker run`.

## **G. environment**

```
environment:
  POSTGRES_DB: marketplace
  POSTGRES_USER: marketplace
  POSTGRES_PASSWORD: marketplace_dev_password
```

This passes environment variables to the container.

PostgreSQL's official image uses these variables when initializing a new database directory.

- `POSTGRES_DB`: Database to create.
- `POSTGRES_USER`: Initial database user.
- `POSTGRES_PASSWORD`: Password for that user.

Important: these initialization variables do not reset an existing database when its data volume is already initialized.

## **H. command**

```
command: redis-server --appendonly yes --appendfsync everysec
```

This overrides the default command used to start the container.

Here, we tell Redis to:

- Enable AOF persistence.
- Synchronize AOF changes approximately every second.

This works together with the Docker volume to preserve Redis data.

## **I. restart**

```
restart: unless-stopped
```

This tells Docker to restart the container automatically when Docker Engine restarts, unless you explicitly stopped the container.

Useful for local development.

## **J. depends_on**

```
depends_on:
  - postgres
```

This tells Compose that pgAdmin depends on the PostgreSQL service and should be started after it.

By default, this controls startup order, not database readiness. For readiness, you can use a health check:

```
depends_on:
  postgres:
    condition: service_healthy
```

## **K. healthcheck**

```
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U marketplace -d marketplace"]
  interval: 5s
  timeout: 5s
  retries: 5
```

Docker periodically executes this command to check whether PostgreSQL is accepting connections.

This is useful when another service depends on PostgreSQL being ready.

# **3. Your complete Marketplace docker-compose.yml**

Now let's combine everything.

Create this file in your Marketplace project root:

```

services:

  # -----------------------------------
  # 1. REDIS DATABASE
  # -----------------------------------
  redis:
    image: redis:7-alpine
    container_name: marketplace-redis
    restart: unless-stopped

    ports:
      - "6379:6379"

    # Enable Redis AOF persistence.
    command: redis-server --appendonly yes --appendfsync everysec

    volumes:
      # Mount persistent Docker volume at Redis data directory.
      - marketplace_redis_data:/data


  # -----------------------------------
  # 2. REDISINSIGHT GUI
  # -----------------------------------
  redisinsight:
    image: redis/redisinsight:latest
    container_name: marketplace-redisinsight
    restart: unless-stopped

    ports:
      - "5540:5540"

    volumes:
      - redisinsight_data:/data

    depends_on:
      - redis


  # -----------------------------------
  # 3. POSTGRESQL DATABASE
  # -----------------------------------
  postgres:
    image: postgres:17-alpine
    container_name: marketplace-postgres
    restart: unless-stopped

    environment:
      POSTGRES_DB: marketplace
      POSTGRES_USER: marketplace
      POSTGRES_PASSWORD: marketplace_dev_password

    ports:
      - "5432:5432"

    volumes:
      - marketplace_postgres_data:/var/lib/postgresql/data

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U marketplace -d marketplace"]
      interval: 5s
      timeout: 5s
      retries: 5


  # -----------------------------------
  # 4. PGADMIN GUI
  # -----------------------------------
  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: marketplace-pgadmin
    restart: unless-stopped

    environment:
      PGADMIN_DEFAULT_EMAIL: admin@marketplace.com
      PGADMIN_DEFAULT_PASSWORD: pgadmin_dev_password

    ports:
      - "5050:80"

    volumes:
      - pgadmin_data:/var/lib/pgadmin

    depends_on:
      postgres:
        condition: service_healthy


# -----------------------------------
# DOCKER NAMED VOLUMES
# -----------------------------------
volumes:

  marketplace_redis_data:
    name: marketplace_redis_data

  redisinsight_data:
    name: marketplace_redisinsight_data

  marketplace_postgres_data:
    name: marketplace_postgres_data

  pgadmin_data:
    name: marketplace_pgadmin_data

```

**Note about your existing Redis:** You previously created `marketplace-redis` manually with `docker run` and created the volume `marketplace_redis_data`. The Compose file above deliberately reuses that exact volume. Before starting Compose, remove the old container (not its volume) if it still exists:

```
docker rm -f marketplace-redis
```

This removes the old container, not the data volume. Also remove or rename any manually created RedisInsight container if it conflicts with the Compose container name. Do not run `docker compose down -v`.

# **4. How to execute this file**

Navigate to the folder containing `docker-compose.yml`.

### **Command 1: Validate the YAML file**

```
docker compose config
```

This checks whether your Compose configuration is valid.

### **Command 2: Pull images**

```
docker compose pull
```

Downloads images that aren't already available locally.

You don't have to run this separately every time. `docker compose up` also pulls missing images.

### **Command 3: Create and start everything**

```
docker compose up -d
```

What happens internally:

1. Docker reads `docker-compose.yml`.
2. Downloads missing images from Docker Hub.
3. Creates the named volumes if they don't exist.
4. Creates containers with your specified names.
5. Maps host ports to container ports.
6. Starts the containers in the background.

### **Command 4: Verify**

```
docker compose ps
```

### **Command 5: View logs**

```
docker compose logs -f
```

Press `Ctrl + C` to stop viewing logs. This does not stop your containers.

# **5. Access your database GUIs**

**RedisInsight**

GUI

# **localhost:5540**

Redis connection: redis:6379 from inside Docker, or localhost:6379 from your Mac.

Open RedisInsight&#x20;

**pgAdmin**

GUI

# **localhost:5050**

PostgreSQL connection hostname: postgres, port: 5432.

Open pgAdmin&#x20;

# **6. Important Docker Compose commands to remember**

| Command                        | Purpose                       |
| ------------------------------ | ----------------------------- |
| `docker compose up -d`         | Create/start services         |
| `docker compose down`          | Remove containers and network |
| `docker compose stop`          | Stop containers               |
| `docker compose start`         | Start existing containers     |
| `docker compose restart`       | Restart services              |
| `docker compose ps`            | List services                 |
| `docker compose logs -f redis` | View Redis logs               |
| `docker compose pull`          | Download updated images       |
| `docker compose down -v`       | Remove containers AND volumes |

**Be careful with&#x20;**`down -v`**:** It deletes the persistent volumes, including your database data.

# **7. Test your understanding**

Let's check whether you've understood the important Docker Compose concepts.

**Docker Compose mini quiz**

0/4 answered

**1. Which property tells Docker which image to download?**

container_name

image

ports

volumes

**2. What does 5433:5432 mean?**

Host port 5432, container port 5433

Host port 5433, container port 5432

Both ports are 5433

Both ports are 5432

**3. What keeps PostgreSQL data when its container is deleted?**

container_name

restart

Named volume

image

**4. Which command starts all services in the background?**

docker compose pull

docker compose down

docker compose up -d

docker compose config

Check answers

**The key takeaway:** Docker Desktop is just the graphical application that runs Docker Engine on your Mac. You don't need to use its UI to create images, containers, ports or volumes. Docker Compose lets you manage all of those from Terminal using one configuration file.
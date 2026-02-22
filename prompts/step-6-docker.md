# Step 6: Docker Compose & Configuration

Create all Docker-related files. Execute ALL phases sequentially.

## Phase 1: docker-compose.yml

Create `docker-compose.yml` in solution root:

```yaml
services:
  api:
    build:
      context: .
      dockerfile: src/API/Dockerfile
    ports:
      - "5000:8080"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
    environment:
      - ConnectionStrings__Default=Host=postgres;Database=bist_analyzer;Username=bist;Password=bist123
      - ConnectionStrings__Redis=redis:6379
      - ExternalApis__TcmbEvdsApiKey=${TCMB_EVDS_API_KEY}
      - Hangfire__DashboardEnabled=true
      - Serilog__SeqUrl=http://seq:80
    networks:
      - bist-network
    restart: unless-stopped

  web:
    build:
      context: .
      dockerfile: src/Web/Dockerfile
    ports:
      - "5001:8080"
    depends_on:
      - api
    environment:
      - ApiBaseUrl=http://api:8080
    networks:
      - bist-network
    restart: unless-stopped

  postgres:
    image: postgres:16-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: bist_analyzer
      POSTGRES_USER: bist
      POSTGRES_PASSWORD: bist123
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bist -d bist_analyzer"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - bist-network
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      - bist-network
    restart: unless-stopped

  seq:
    image: datalust/seq:latest
    ports:
      - "5341:80"
    environment:
      ACCEPT_EULA: "Y"
    volumes:
      - seq_data:/data
    networks:
      - bist-network
    restart: unless-stopped

networks:
  bist-network:
    driver: bridge

volumes:
  postgres_data:
  redis_data:
  seq_data:
```

## Phase 2: docker-compose.override.yml

Create `docker-compose.override.yml` for local development:

```yaml
services:
  api:
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - Serilog__MinimumLevel=Debug
    volumes:
      - ./src/API/appsettings.Development.json:/app/appsettings.Development.json:ro

  web:
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
```

## Phase 3: .env.example

Create `.env.example` in solution root:

```
TCMB_EVDS_API_KEY=your_tcmb_evds_api_key_here
```

## Phase 4: Verify

```bash
docker compose config
```

Configuration must be valid. Fix anything that fails.

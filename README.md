# YapBay & LocalSolana Pricing Server

A lightweight Express.js server that provides cryptocurrency price feeds with support for multiple fiat currencies. The server caches prices using Redis and updates them periodically via the Coinranking API.

The primary repo for this project is at: [https://github.com/Panmoni/yapbay](https://github.com/Panmoni/yapbay).

## Features

- Real-time USDC pricing in multiple currencies (USD, EUR, COP, NGN, VES)
- Redis caching for improved performance
- 15-minute automatic price updates
- Custom handling for VES (Venezuelan Bolivar) using hardcoded rates
- RESTful API endpoint for price queries

## Prerequisites

- Node.js
- Redis server
- Coinranking API key

## Setup

1. Clone the repository
2. Install dependencies:
```bash
npm install
```
3. Create a `.env` file with the following variables:
```env
PORT=4000
REDIS_URL=redis://localhost:6379
COINRANKING_API_KEY=your_api_key_here
HARDCODED_VES_USD=103.99
CR_USDC_UUID=aKzUVe4Hh_CON
CR_COP_UUID=Y7N-jnLhqYiW
CR_NGN_UUID=znnRJjGM4nVb
```

## Usage

1. Start the Redis server
2. Run the application:
```bash
npm start
```

## Deployment

This service is deployed using [Podman Quadlets](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html), which provides systemd integration for containerized services.

### Architecture

The deployment uses a Pod structure where the pricing server and Redis share a network namespace:
- **Pod**: `pricing` - Provides shared network and port exposure
- **Redis Container**: Cache service accessible at `localhost:6379` within the pod
- **Pricing Server Container**: Main application service

### Quadlet Files

The deployment consists of three Quadlet files located in the `deploy/` directory of this repository:

1. **`pricing.pod`** - Pod definition with exposed ports (4000 for API, 6379 for Redis)
2. **`redis.container`** - Redis cache service
3. **`pricing-server.container`** - Pricing server application

See [`deploy/README.md`](deploy/README.md) for installation instructions.

### Managing Services

```bash
# Check service status
systemctl --user status pricing-server.service
systemctl --user status redis.service

# View logs
journalctl --user -u pricing-server.service -f
journalctl --user -u redis.service -f

# Restart services
systemctl --user restart pricing-server.service
systemctl --user restart redis.service

# Enable auto-start on boot
systemctl --user enable pricing-server.service redis.service

# Stop services
systemctl --user stop pricing-server.service redis.service
```

### Container Management

```bash
# View running containers
podman ps

# View pod structure
podman pod ps

# View container logs directly
podman logs pricing-server
podman logs redis
```

The services are configured with `Restart=always`, so they will automatically restart on failure.

## API Endpoints

GET `/health`

Returns 200 when redis answers a PING within 1 second, and 503 when it does not.
If redis is down when the server starts, the server exits, so the connection is refused.
It never calls Coinranking, so it is safe to poll.

```
curl -i http://localhost:4000/health
```

GET `/price`

Query Parameters:
- `token`: Cryptocurrency token (e.g., USDC)
- `fiat`: Fiat currency (USD, EUR, COP, NGN, VES)

Example:
```
GET /price?token=USDC&fiat=USD
```

Response:
```json
{
  "status": "success",
  "data": {
    "price": "1.00",
    "timestamp": 1679890000
  }
}
```

curl http://localhost:4000/api-usage
curl http://localhost:4000/price\?token\=USDC\&fiat\=NGN\&source\=binance\&type\=BUY
curl http://localhost:4000/price\?token\=USDC\&fiat\=VES

x
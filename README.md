# KREKI Emergency Core

**Geo-Dispatch Engine for Emergency Response Coordination**

---

## Overview

KREKI Emergency Core is the heart of the HELP 119 platform - a sophisticated geo-dispatch engine that matches emergency incidents with nearby trained volunteers in real-time. It leverages geographic information systems (GIS), skill-based routing, and intelligent dispatch algorithms to minimize response times.

## License

**Proprietary - Source Available**

This is KREKI proprietary software. The source code is viewable for learning purposes, but commercial use or deployment requires a license agreement.

## License Terms

- **Free Use**: Non-profit healthcare organizations in Indonesia (with agreement)
- **Commercial License**: Required for for-profit entities
- **Source Viewable**: Anyone can view the code
- **Modifications**: Must be contributed back to KREKI

For licensing inquiries, contact: licensing@kreki.or.id

## Core Capabilities

### Geo-Dispatch Algorithm

**Intelligent Volunteer Matching**:
- Real-time GPS location tracking
- PostGIS-powered geospatial queries
- Skill-based matching (BHD, ACLS, PPGD)
- Availability filtering (online, offline, busy)
- Distance-based ranking
- ETA calculation using traffic data

**Dispatch Optimization**:
- Multi-volunteer dispatch for critical cases
- Load balancing across volunteers
- Predictive positioning based on historical data
- Automatic re-dispatch on no-response

### Emergency Management

**Lifecycle Management**:
- Emergency creation and validation
- Status tracking (active, responded, completed, cancelled)
- Real-time location updates
- Volunteer assignment tracking
- Resolution documentation

**Triage Support**:
- Severity assessment (critical, serious, moderate)
- Priority scoring
- Resource requirement estimation
- Hospital recommendation

### Real-Time Coordination

**WebSocket Events**:
- Emergency alerts to nearby volunteers
- Location updates tracking
- Status change notifications
- Chat between victim and volunteers
- Admin dashboard updates

## Technology Stack

### Backend

- **Language**: Go 1.21+ (performance-critical paths), Node.js 20.x (business logic)
- **Framework**: Gin (Go), Express.js (Node)
- **Database**: PostgreSQL 15+ with PostGIS extension
- **Cache**: Redis 7+ (real-time state)
- **Message Queue**: RabbitMQ / NATS (async events)

### Geospatial

- **GIS Engine**: PostGIS 3.3+
- **Coordinate System**: WGS 84 (EPSG:4326)
- **Distance Calculation**: Haversine formula
- **Map Matching**: OpenStreetMap / Google Maps

### Infrastructure

- **Container**: Docker 24+
- **Orchestration**: Kubernetes
- **Monitoring**: Prometheus, Grafana
- **Tracing**: OpenTelemetry

## Architecture

### System Design

```
┌─────────────────────────────────────────────────────────────────┐
│                         API Gateway                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   REST API   │  │  WebSocket   │  │  Admin API   │
│  (Node.js)   │  │   Service    │  │   (Node.js)  │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                  │                  │
       └──────────────────┼──────────────────┘
                          │
       ┌──────────────────┼──────────────────┐
       │                  │                  │
       ▼                  ▼                  ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   Dispatch   │  │   Matching   │  │  Tracking    │
│   Service    │  │   Engine     │  │   Service    │
│   (Go)       │  │   (Go)       │  │   (Go)       │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                  │                  │
       └──────────────────┼──────────────────┘
                          │
       ┌──────────────────┼──────────────────┐
       │                  │                  │
       ▼                  ▼                  ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ PostgreSQL   │  │    Redis     │  │   Message    │
│ + PostGIS    │  │   (State)    │  │    Queue     │
└──────────────┘  └──────────────┘  └──────────────┘
```

## Getting Started

### Prerequisites

```bash
# Required software
Go >= 1.21
Node.js >= 20.0.0
PostgreSQL >= 15 with PostGIS
Redis >= 7.0.0
Docker >= 24.0.0
```

### Local Development Setup

```bash
# Clone repository
git clone https://github.com/kreki-indonesia/kreki-emergency-core.git
cd kreki-emergency-core

# Install Node dependencies
npm install

# Install Go dependencies
go mod download

# Start PostgreSQL with PostGIS (Docker)
docker run -d \
  --name postgres-postgis \
  -e POSTGRES_DB=kreki_emergency \
  -e POSTGRES_USER=kreki \
  -e POSTGRES_PASSWORD=kreki \
  -p 5432:5432 \
  postgis/postgis:15-3.3

# Start Redis (Docker)
docker run -d -p 6379:6379 redis:7-alpine

# Setup database
npm run db:migrate
npm run db:seed

# Start development server
npm run dev
```

### Environment Configuration

```env
# Database
DATABASE_URL=postgresql://kreki:kreki@localhost:5432/kreki_emergency
REDIS_URL=redis://localhost:6379

# API Configuration
API_PORT=3003
API_HOST=0.0.0.0
NODE_ENV=development

# Go Dispatch Service
GO_DISPATCH_PORT=3004
GO_DISPATCH_HOST=localhost

# Geospatial
DEFAULT_SEARCH_RADIUS=1000
MAX_SEARCH_RADIUS=5000
MIN_VOLUNTEERS=3
MAX_VOLUNTEERS=20

# Map Provider
MAP_PROVIDER=google
GOOGLE_MAPS_API_KEY=your-google-maps-key

# Message Queue
RABBITMQ_URL=amqp://localhost:5672

# Monitoring
SENTRY_DSN=your-sentry-dsn
OPENTELEMETRY_ENDPOINT=http://localhost:4318
```

## API Documentation

### Emergency Endpoints

#### Create Emergency

```
POST /api/v1/emergencies
```

**Request Body**:
```json
{
  "type": "cardiac_arrest",
  "severity": "critical",
  "location": {
    "latitude": -6.2088,
    "longitude": 106.8456,
    "address": "Jl. Merdeka No. 1, Jakarta Pusat"
  },
  "victim": {
    "age": 45,
    "gender": "male",
    "conscious": false,
    "breathing": false
  },
  "reporter": {
    "name": "John Doe",
    "phone": "+6281234567890"
  }
}
```

**Response**:
```json
{
  "id": "emergency-123",
  "status": "active",
  "created_at": "2025-01-09T10:30:00Z",
  "volunteers_notified": 5,
  "estimated_response_time": 240
}
```

#### Get Emergency Details

```
GET /api/v1/emergencies/{id}
```

**Response**:
```json
{
  "id": "emergency-123",
  "status": "responded",
  "type": "cardiac_arrest",
  "severity": "critical",
  "location": {
    "latitude": -6.2088,
    "longitude": 106.8456
  },
  "volunteers": [
    {
      "id": "volunteer-456",
      "name": "Dr. Sarah",
      "skills": ["BHD", "ACLS"],
      "status": "en_route",
      "eta": 180,
      "distance": 850
    }
  ],
  "timeline": [
    {
      "timestamp": "2025-01-09T10:30:00Z",
      "event": "created"
    },
    {
      "timestamp": "2025-01-09T10:30:15Z",
      "event": "volunteers_notified",
      "count": 5
    },
    {
      "timestamp": "2025-01-09T10:31:30Z",
      "event": "volunteer_responded",
      "volunteer_id": "volunteer-456"
    }
  ]
}
```

### Volunteer Endpoints

#### Find Nearby Volunteers

```
POST /api/v1/volunteers/nearby
```

**Request Body**:
```json
{
  "location": {
    "latitude": -6.2088,
    "longitude": 106.8456
  },
  "radius": 1000,
  "skills": ["BHD", "AED"],
  "limit": 20
}
```

**Response**:
```json
{
  "volunteers": [
    {
      "id": "volunteer-456",
      "name": "Dr. Sarah",
      "location": {
        "latitude": -6.2095,
        "longitude": 106.8462
      },
      "distance": 95,
      "skills": ["BHD", "AED", "ACLS"],
      "status": "available",
      "eta": 60
    }
  ],
  "total": 12,
  "has_more": false
}
```

## Geo-Dispatch Algorithm

### Core Algorithm (Go)

```go
package dispatch

import (
    "context"
    "math"
)

// GeoDispatch performs intelligent volunteer matching
func GeoDispatch(ctx context.Context, req DispatchRequest) ([]VolunteerMatch, error) {
    // 1. Get candidate volunteers within radius
    candidates, err := q.FindVolunteersInRadius(ctx, req.Location, req.MaxRadius)
    if err != nil {
        return nil, err
    }

    // 2. Filter by availability
    candidates = FilterByAvailability(candidates, "available")

    // 3. Filter by required skills
    candidates = FilterBySkills(candidates, req.RequiredSkills)

    // 4. Calculate distance and ETA for each candidate
    matches := make([]VolunteerMatch, 0, len(candidates))
    for _, v := range candidates {
        distance := Haversine(
            req.Location.Latitude,
            req.Location.Longitude,
            v.Location.Latitude,
            v.Location.Longitude,
        )

        eta := CalculateETA(distance, v.TransportMode)

        matches = append(matches, VolunteerMatch{
            Volunteer:    v,
            Distance:     distance,
            ETA:          eta,
            MatchScore:   calculateMatchScore(v, req),
        })
    }

    // 5. Sort by match score (distance + skills + availability)
    sortMatches(matches)

    // 6. Return top N matches
    if len(matches) > req.MaxVolunteers {
        matches = matches[:req.MaxVolunteers]
    }

    return matches, nil
}

// Haversine formula for great-circle distance
func Haversine(lat1, lon1, lat2, lon2 float64) float64 {
    const R = 6371000 // Earth radius in meters

    dLat := toRad(lat2 - lat1)
    dLon := toRad(lon2 - lon1)

    a := math.Sin(dLat/2)*math.Sin(dLat/2) +
        math.Cos(toRad(lat1))*math.Cos(toRad(lat2))*
        math.Sin(dLon/2)*math.Sin(dLon/2)

    c := 2 * math.Atan2(math.Sqrt(a), math.Sqrt(1-a))

    return R * c // Distance in meters
}
```

### PostGIS Query

```sql
-- Find nearest available volunteers with required skills
WITH candidate_volunteers AS (
  SELECT
    v.id,
    v.name,
    v.location,
    v.skills,
    v.transport_mode,
    ST_Distance(
      v.location::geography,
      ST_SetSRID(ST_MakePoint($1, $2), 4326)::geography
    ) AS distance
  FROM volunteers v
  WHERE v.status = 'available'
    AND v.skills @> $3  -- Has required skills (array overlap)
    AND ST_DWithin(
      v.location::geography,
      ST_SetSRID(ST_MakePoint($1, $2), 4326)::geography,
      $4  -- Search radius in meters
    )
)
SELECT
  *,
  calculate_eta(distance, transport_mode) AS eta
FROM candidate_volunteers
ORDER BY distance
LIMIT $5;
```

## Real-Time Events

### WebSocket Connection

```javascript
const ws = new WebSocket('wss://api.kreki.id/ws/emergencies');

// Authenticate
ws.send(JSON.stringify({
  type: 'auth',
  token: accessToken
}));

// Subscribe to nearby emergencies
ws.send(JSON.stringify({
  type: 'subscribe',
  channel: 'emergencies:nearby',
  location: {
    latitude: -6.2088,
    longitude: 106.8456
  },
  radius: 5000
}));

// Handle incoming events
ws.onmessage = (event) => {
  const data = JSON.parse(event.data);

  switch (data.type) {
    case 'emergency.created':
      // Show emergency alert
      showEmergencyAlert(data.emergency);
      break;

    case 'emergency.volunteer_assigned':
      // Update assignment status
      updateVolunteerStatus(data.assignment);
      break;

    case 'emergency.status_changed':
      // Update emergency status
      updateEmergencyStatus(data.emergency);
      break;
  }
};
```

### Event Types

| Event Type | Description | Payload |
|------------|-------------|---------|
| `emergency.created` | New emergency reported | Emergency object |
| `emergency.volunteer_notified` | Volunteers alerted | Volunteer IDs |
| `emergency.volunteer_responded` | Volunteer accepted | Assignment object |
| `emergency.status_changed` | Status updated | New status |
| `emergency.location_updated` | Location changed | New coordinates |

## Performance Optimization

### Caching Strategy

- Volunteer locations: Redis (5-second TTL)
- Emergency status: Redis (real-time)
- Dispatch calculations: Cached for 30 seconds

### Database Indexes

```sql
-- Geospatial index for location queries
CREATE INDEX idx_volunteers_location_gist
ON volunteers USING GIST(location);

-- Partial index for available volunteers
CREATE INDEX idx_volunteers_available
ON volunteers(id, location, skills)
WHERE status = 'available';

-- Composite index for skill filtering
CREATE INDEX idx_volunteers_skills
ON volunteers USING GIN(skills);
```

### Query Optimization

- Use PostGIS `ST_DWithin` for distance filtering
- Pre-calculate volunteer availability status
- Batch notification dispatch
- Use connection pooling

## Deployment

### Docker Deployment

```bash
# Build Go service
cd go/dispatch && go build -o dispatch-server ./cmd/server

# Build Node.js API
npm run build

# Build Docker image
docker build -t kreki-emergency-core:latest .

# Run container
docker run -d \
  --name kreki-emergency-core \
  -p 3003:3003 \
  --env-file .env.production \
  kreki-emergency-core:latest
```

### Kubernetes Deployment

```bash
# Deploy to Kubernetes
kubectl apply -f k8s/

# Check deployment
kubectl get pods -l app=kreki-emergency-core

# Port forward for testing
kubectl port-forward svc/kreki-emergency-core 3003:3003
```

## Monitoring

### Performance Metrics

**Key Metrics**:
- `dispatch_requests_total`: Total dispatch requests
- `dispatch_duration_seconds`: Dispatch algorithm execution time
- `volunteer_match_count`: Number of matched volunteers
- `emergency_response_time_seconds`: Time from report to first response
- `volunteer_notification_latency`: Notification delivery time

### Health Checks

```bash
# Service health
curl http://localhost:3003/health

# Database health
curl http://localhost:3003/health/database

# Redis health
curl http://localhost:3003/health/redis

# PostGIS health
curl http://localhost:3003/health/postgis
```

## Development Guidelines

### Code Style

- **Go**: Effective Go, gofmt
- **Node.js**: Airbnb TypeScript Style Guide
- **Linting**: golangci-lint, ESLint
- **Testing**: Go testing, Jest

### Git Workflow

1. Create feature branch from `develop`
2. Make changes with clear commit messages
3. Create Pull Request
4. Code review required
5. Merge after approval

## Testing

### Unit Tests

```bash
# Go tests
go test ./...

# Node.js tests
npm run test
```

### Integration Tests

```bash
npm run test:integration
```

### Load Testing

```bash
# Simulate 1000 concurrent emergencies
k6 run loadtests/emergency-dispatch.js
```

## Support

### For Developers
- **GitHub Issues**: https://github.com/kreki-indonesia/kreki-emergency-core/issues
- **GitHub Discussions**: https://github.com/kreki-indonesia/kreki-emergency-core/discussions
- **Email**: dev-support@kreki.or.id

### For Operations
- **Status Page**: https://status.kreki.id
- **Incident Response**: incidents@kreki.or.id

## Contributing

We welcome contributions!

1. Fork this repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a Pull Request

## Citation

If you use KREKI Emergency Core in your research or publication, please cite:

```bibtex
@misc{kreki-emergency-core-2025,
  title={KREKI Emergency Core: Geo-Dispatch Engine for Emergency Response},
  author={{KREKI Development Team}},
  year={2025},
  publisher={Komunitas Relawan Emergensi Kesehatan Indonesia},
  url={https://github.com/kreki-indonesia/kreki-emergency-core}
}
```

## License

```
KREKI Source Available License (KSAL)

Copyright (c) 2025 Komunitas Relawan Emergensi Kesehatan Indonesia (KREKI)

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of KREKI nor the names of its contributors may be used
   to endorse or promote products derived from this software without specific
   prior written permission.

4. Commercial use or deployment requires a license agreement from KREKI.
   Contact: licensing@kreki.or.id

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED
AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

**Official Website**: https://kreki.or.id

**Emergency Service**: https://api.kreki.id

**Repository**: https://github.com/kreki-indonesia/kreki-emergency-core

**License**: https://kreki.or.id/license

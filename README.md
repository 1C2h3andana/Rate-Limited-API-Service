# Rate-Limited-API-Service
Rate-Limited API Service - Next.js

Project Structure

rate-limited-api/
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── request/
│   │   │   │   └── route.ts
│   │   │   └── stats/
│   │   │       └── route.ts
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── lib/
│   │   ├── rateLimiter.ts
│   │   └── types.ts
│   └── middleware.ts
├── package.json
├── tsconfig.json
├── next.config.js
└── README.md


Code Implementation

1. package.json

{
  "name": "rate-limited-api",
  "version": "1.0.0",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "next": "^14.1.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@types/node": "^20.11.0",
    "@types/react": "^18.2.0",
    "typescript": "^5.3.0"
  }
}


2. tsconfig.json

{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}


3. src/lib/types.ts

export interface RequestPayload {
  user_id: string;
  payload: any;
}

export interface UserStats {
  user_id: string;
  total_requests: number;
  successful_requests: number;
  rate_limited_requests: number;
  last_request_time: number;
}

export interface RateLimitResult {
  allowed: boolean;
  remaining: number;
  resetTime: number;
}


4. src/lib/rateLimiter.ts

import { RateLimitResult, UserStats } from './types';

class RateLimiter {
  private requestTimestamps: Map<string, number[]> = new Map();
  private userStats: Map<string, UserStats> = new Map();
  private locks: Map<string, Promise<void>> = new Map();
  
  private readonly MAX_REQUESTS = 5;
  private readonly WINDOW_MS = 60 * 1000; // 1 minute

  /**
   * Acquire a lock for a specific user to ensure thread-safe operations
   */
  private async acquireLock(userId: string): Promise<() => void> {
    while (this.locks.has(userId)) {
      await this.locks.get(userId);
    }

    let releaseLock: () => void;
    const lockPromise = new Promise<void>((resolve) => {
      releaseLock = resolve;
    });

    this.locks.set(userId, lockPromise);

    return () => {
      this.locks.delete(userId);
      releaseLock!();
    };
  }

  /**
   * Check if a request is allowed and update timestamps atomically
   */
  async checkRateLimit(userId: string): Promise<RateLimitResult> {
    const release = await this.acquireLock(userId);

    try {
      const now = Date.now();
      const timestamps = this.requestTimestamps.get(userId) || [];

      // Remove timestamps outside the current window (sliding window algorithm)
      const validTimestamps = timestamps.filter(
        (timestamp) => now - timestamp < this.WINDOW_MS
      );

      const allowed = validTimestamps.length < this.MAX_REQUESTS;

      if (allowed) {
        validTimestamps.push(now);
        this.requestTimestamps.set(userId, validTimestamps);
        this.updateStats(userId, true);
      } else {
        this.updateStats(userId, false);
      }

      // Calculate reset time (when the oldest request expires)
      const resetTime = validTimestamps.length > 0
        ? validTimestamps[0] + this.WINDOW_MS
        : now + this.WINDOW_MS;

      return {
        allowed,
        remaining: Math.max(0, this.MAX_REQUESTS - validTimestamps.length),
        resetTime,
      };
    } finally {
      release();
    }
  }

  /**
   * Update user statistics
   */
  private updateStats(userId: string, allowed: boolean): void {
    const stats = this.userStats.get(userId) || {
      user_id: userId,
      total_requests: 0,
      successful_requests: 0,
      rate_limited_requests: 0,
      last_request_time: 0,
    };

    stats.total_requests++;
    stats.last_request_time = Date.now();

    if (allowed) {
      stats.successful_requests++;
    } else {
      stats.rate_limited_requests++;
    }

    this.userStats.set(userId, stats);
  }

  /**
   * Get statistics for a specific user
   */
  getUserStats(userId: string): UserStats | null {
    return this.userStats.get(userId) || null;
  }

  /**
   * Get statistics for all users
   */
  getAllStats(): UserStats[] {
    return Array.from(this.userStats.values());
  }

  /**
   * Clear old data (for memory management in production)
   */
  cleanup(): void {
    const now = Date.now();
    const inactiveThreshold = 60 * 60 * 1000; // 1 hour

    for (const [userId, stats] of this.userStats.entries()) {
      if (now - stats.last_request_time > inactiveThreshold) {
        this.userStats.delete(userId);
        this.requestTimestamps.delete(userId);
      }
    }
  }
}

// Singleton instance
export const rateLimiter = new RateLimiter();

// Cleanup every 10 minutes
if (typeof setInterval !== 'undefined') {
  setInterval(() => rateLimiter.cleanup(), 10 * 60 * 1000);
}


5. src/app/api/request/route.ts

import { NextRequest, NextResponse } from 'next/server';
import { rateLimiter } from '@/lib/rateLimiter';
import { RequestPayload } from '@/lib/types';

export async function POST(request: NextRequest) {
  try {
    const body: RequestPayload = await request.json();

    // Validate request
    if (!body.user_id) {
      return NextResponse.json(
        { error: 'user_id is required' },
        { status: 400 }
      );
    }

    // Check rate limit
    const rateLimitResult = await rateLimiter.checkRateLimit(body.user_id);

    if (!rateLimitResult.allowed) {
      const resetDate = new Date(rateLimitResult.resetTime);
      
      return NextResponse.json(
        {
          error: 'Rate limit exceeded',
          message: 'Too many requests. Please try again later.',
          retry_after: Math.ceil((rateLimitResult.resetTime - Date.now()) / 1000),
          reset_time: resetDate.toISOString(),
        },
        {
          status: 429,
          headers: {
            'X-RateLimit-Limit': '5',
            'X-RateLimit-Remaining': '0',
            'X-RateLimit-Reset': rateLimitResult.resetTime.toString(),
            'Retry-After': Math.ceil((rateLimitResult.resetTime - Date.now()) / 1000).toString(),
          },
        }
      );
    }

    // Process the request (simulate some work)
    const response = {
      success: true,
      message: 'Request processed successfully',
      user_id: body.user_id,
      payload: body.payload,
      timestamp: new Date().toISOString(),
    };

    return NextResponse.json(response, {
      status: 200,
      headers: {
        'X-RateLimit-Limit': '5',
        'X-RateLimit-Remaining': rateLimitResult.remaining.toString(),
        'X-RateLimit-Reset': rateLimitResult.resetTime.toString(),
      },
    });
  } catch (error) {
    console.error('Error processing request:', error);
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    );
  }
}


6. src/app/api/stats/route.ts

import { NextRequest, NextResponse } from 'next/server';
import { rateLimiter } from '@/lib/rateLimiter';

export async function GET(request: NextRequest) {
  try {
    const { searchParams } = new URL(request.url);
    const userId = searchParams.get('user_id');

    if (userId) {
      // Get stats for specific user
      const stats = rateLimiter.getUserStats(userId);
      
      if (!stats) {
        return NextResponse.json(
          { error: 'No stats found for this user' },
          { status: 404 }
        );
      }

      return NextResponse.json(stats);
    } else {
      // Get stats for all users
      const allStats = rateLimiter.getAllStats();
      
      return NextResponse.json({
        total_users: allStats.length,
        users: allStats,
      });
    }
  } catch (error) {
    console.error('Error fetching stats:', error);
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    );
  }
}


7. src/app/layout.tsx

import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Rate Limited API',
  description: 'API with rate limiting',
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}


8. src/app/page.tsx

export default function Home() {
  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>Rate Limited API Service</h1>
      <p>API is running. Available endpoints:</p>
      <ul>
        <li><code>POST /api/request</code> - Submit a request</li>
        <li><code>GET /api/stats</code> - View statistics</li>
      </ul>
      
      <h2>Example Usage:</h2>
      <pre style={{ background: '#f4f4f4', padding: '1rem', borderRadius: '4px' }}>
{`# Submit a request
curl -X POST http://localhost:3000/api/request \\
  -H "Content-Type: application/json" \\
  -d '{"user_id": "user123", "payload": {"data": "test"}}'

# Get stats for all users
curl http://localhost:3000/api/stats

# Get stats for specific user
curl http://localhost:3000/api/stats?user_id=user123`}
      </pre>
    </main>
  );
}


9. next.config.js

/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
};

module.exports = nextConfig;




README.md

Rate-Limited API Service

A production-ready rate-limited API service built with Next.js 14, featuring concurrent request handling and in-memory storage.

Features

✅ Rate limiting: 5 requests per user per minute

✅ Thread-safe concurrent request handling

✅ Sliding window algorithm for accurate rate limiting

✅ Per-user statistics tracking

✅ RESTful API design

✅ Proper HTTP status codes and headers

✅ Memory management with automatic cleanup

Prerequisites

Node.js 18+

npm or yarn

Installation & Setup

# Clone the repository
git clone <your-repo-url>
cd rate-limited-api

# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start


The API will be available at http://localhost:3000

API Endpoints

POST /api/request

Submit a request with rate limiting.

Request:

{
  "user_id": "user123",
  "payload": {
    "data": "your data here"
  }
}


Success Response (200):

{
  "success": true,
  "message": "Request processed successfully",
  "user_id": "user123",
  "payload": { "data": "your data here" },
  "timestamp": "2026-04-22T10:30:00.000Z"
}


Rate Limited Response (429):

{
  "error": "Rate limit exceeded",
  "message": "Too many requests. Please try again later.",
  "retry_after": 45,
  "reset_time": "2026-04-22T10:31:00.000Z"
}


GET /api/stats

Get request statistics.

Get all users:

GET /api/stats


Get specific user:

GET /api/stats?user_id=user123


Response:

{
  "user_id": "user123",
  "total_requests": 10,
  "successful_requests": 8,
  "rate_limited_requests": 2,
  "last_request_time": 1713783000000
}


Testing Concurrent Requests

# Test with multiple parallel requests
for i in {1..10}; do
  curl -X POST http://localhost:3000/api/request \
    -H "Content-Type: application/json" \
    -d '{"user_id": "user123", "payload": {"test": '$i'}}' &
done
wait


Design Decisions

1. Sliding Window Algorithm

Chose sliding window over fixed window for more accurate rate limiting

Prevents burst traffic at window boundaries

Provides smoother rate limiting experience

2. Lock-Based Concurrency Control
   
Implemented per-user locks to handle concurrent requests safely

Prevents race conditions when multiple requests arrive simultaneously

Uses Promise-based locking mechanism suitable for Node.js single-threaded model

3. In-Memory Storage

Used Map data structures for O(1) lookup performance

Separate maps for timestamps and statistics

Automatic cleanup of inactive users to prevent memory leaks

4. Singleton Pattern

Single RateLimiter instance shared across all API routes

Ensures consistent state across the application

Simplifies testing and debugging

5. HTTP Headers

Included standard rate limit headers (X-RateLimit-*)

Added Retry-After header for 429 responses

Follows REST API best practices

Limitations & Considerations

Current Limitations:

Memory Storage

Data lost on server restart

Not suitable for multi-instance deployments

Memory usage grows with user count

Single Instance

Cannot scale horizontally without shared storage

No distributed rate limiting

Cleanup Strategy

Periodic cleanup may cause brief performance impact

Inactive threshold is fixed (1 hour)

Lock Contention

High-frequency requests from same user may queue

Could impact latency under extreme load

Production Considerations:

Monitor memory usage in production

Set up alerts for high request rates

Consider implementing request queuing

Add logging and monitoring (e.g., DataDog, New Relic)

Implement health check endpoints

What I Would Improve With More Time

1. Redis Integration

// Use Redis for distributed rate limiting
import Redis from 'ioredis';

class RedisRateLimiter {
  private redis: Redis;
  
  async checkRateLimit(userId: string): Promise<RateLimitResult> {
    const key = `ratelimit:${userId}`;
    const now = Date.now();
    
    // Use Redis sorted sets for sliding window
    await this.redis.zremrangebyscore(key, 0, now - WINDOW_MS);
    const count = await this.redis.zcard(key);
    
    if (count < MAX_REQUESTS) {
      await this.redis.zadd(key, now, `${now}-${Math.random()}`);
      await this.redis.expire(key, 60);
      return { allowed: true, remaining: MAX_REQUESTS - count - 1 };
    }
    
    return { allowed: false, remaining: 0 };
  }
}


2. Request Queueing

Implement Bull or BullMQ for job queuing

Add retry logic with exponential backoff

Priority queuing for different user tiers

3. Database Integration

// PostgreSQL for persistent stats
import { Pool } from 'pg';

interface StatsRepository {
  saveStats(stats: UserStats): Promise<void>;
  getStats(userId: string): Promise<UserStats>;
}


4. Advanced Features

Multiple rate limit tiers (free, premium, enterprise)

IP-based rate limiting as fallback

Configurable rate limits per endpoint

Rate limit bypass for admin users

Webhook notifications for rate limit violations

5. Monitoring & Observability

// Add OpenTelemetry or Prometheus metrics
import { Counter, Histogram } from 'prom-client';

const requestCounter = new Counter({
  name: 'api_requests_total',
  help: 'Total API requests',
  labelNames: ['user_id', 'status']
});

const rateLimitCounter = new Counter({
  name: 'rate_limit_exceeded_total',
  help: 'Total rate limit violations'
});


6. Azure Deployment

Deploy to Azure App Service or Container Apps

Use Azure Redis Cache for distributed rate limiting

Azure Application Insights for monitoring

Azure Front Door for CDN and DDoS protection

GitHub Actions for CI/CD

7. Testing

Unit tests with Jest

Integration tests for concurrent scenarios

Load testing with k6 or Artillery

Chaos engineering tests

8. Security Enhancements

API key authentication

JWT token validation

Request signing

DDoS protection

Input sanitization and validation

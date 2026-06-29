# Thunder: In-Network Post Store

Thunder is a high-performance, in-memory post storage and retrieval service that powers the in-network component of the For You feed. It provides sub-millisecond lookups for posts from accounts a user follows by maintaining a real-time, in-memory representation of recent posts.

## Overview

Thunder solves a critical problem in recommendation systems: **how to quickly retrieve recent posts from accounts a user follows without hitting a database on every request**. It does this by:

1. **Consuming Kafka events** in real-time as posts are created/deleted
2. **Storing posts in memory** organized by author ID
3. **Serving post lookups** via gRPC with sub-millisecond latency
4. **Automatically trimming old posts** to maintain a rolling window

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              THUNDER SERVICE                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                        KAFKA CONSUMER                              │ │
│  │  ┌──────────────────┐      ┌──────────────────┐                   │ │
│  │  │  Tweet Events    │      │  Delete Events   │                   │ │
│  │  │  Listener        │      │  Listener        │                   │ │
│  │  └────────┬─────────┘      └────────┬─────────┘                   │ │
│  └───────────┼────────────────────────┼──────────────────────────────┘ │
│              │                        │                                 │
│              └────────────┬───────────┘                                 │
│                           │                                             │
│                           ▼                                             │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                         POST STORE                                 │ │
│  │                    (In-Memory Storage)                             │ │
│  │                                                                    │ │
│  │  ┌──────────────────────────────────────────────────────────────┐ │ │
│  │  │          Per-Author Post Queues (HashMap)                    │ │ │
│  │  │                                                              │ │ │
│  │  │   Author 123 → [post_456, post_457, post_458, ...]          │ │ │
│  │  │   Author 789 → [post_101, post_102, post_103, ...]          │ │ │
│  │  │   Author 456 → [post_222, post_223, post_224, ...]          │ │ │
│  │  │                                                              │ │ │
│  │  │   Each queue is sorted by timestamp (newest first)          │ │ │
│  │  └──────────────────────────────────────────────────────────────┘ │ │
│  │                                                                    │ │
│  │  Features:                                                         │ │
│  │  • Separate stores for original posts, replies/reposts, videos    │ │
│  │  • Automatic trimming of posts older than retention period        │ │
│  │  • Concurrent read/write with fine-grained locking                │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                           │                                             │
│                           ▼                                             │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                    THUNDER gRPC SERVICE                            │ │
│  │                                                                    │ │
│  │   GetInNetworkPosts(user_id, following_list)                      │ │
│  │       ↓                                                            │ │
│  │   Returns: Posts from followed accounts, sorted by time           │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

## Key Components

### PostStore

The core in-memory data structure that stores posts organized by author:

- **Three separate stores:**
  - `original_posts`: Regular tweets from authors
  - `reply_and_repost_posts`: Replies and reposts
  - `video_posts`: Posts containing video content

- **Storage structure:**
  - `HashMap<AuthorId, VecDeque<LightPost>>`
  - Each author's posts are kept in a double-ended queue, sorted by creation time
  - Posts older than the retention period are automatically trimmed

- **Performance:**
  - Sub-millisecond lookups
  - Lock-free reads for most operations
  - Concurrent writes via fine-grained locking per author

### Kafka Consumers

Thunder consumes two types of events:

1. **Tweet Events** (`TweetEventsListener`):
   - Post create events
   - Adds new posts to the appropriate store(s)
   - Runs multiple consumer threads in parallel

2. **Delete Events**:
   - Post deletion notifications
   - Removes posts from all stores

### ThunderService

The gRPC service that serves in-network post requests:

**RPC:** `GetInNetworkPosts(request) → response`

**Request:**
- `user_id`: The requesting user
- `following_ids`: Optional list of accounts the user follows
- `excluded_post_ids`: Posts to exclude from results
- `max_results`: Maximum number of posts to return

**Response:**
- `posts`: List of posts from followed accounts
- `following_size`: Number of accounts checked

**Process:**
1. If `following_ids` not provided, fetch from Strato
2. For each followed author, retrieve recent posts from the store
3. Merge and sort all posts by creation time
4. Return top K most recent posts

## Configuration

Key parameters:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `post_retention_seconds` | 7 days | How long to keep posts in memory |
| `max_concurrent_requests` | 1000 | Request concurrency limit |
| `kafka_num_threads` | 4 | Number of Kafka consumer threads |
| `request_timeout_ms` | 15 | Timeout for post lookups |
| `grpc_port` | 50051 | gRPC server port |
| `http_port` | 8080 | HTTP metrics/health port |

## Data Flow

### Write Path (Kafka → PostStore)

```
Tweet Created
    ↓
Kafka Event
    ↓
TweetEventsListener consumes event
    ↓
Deserialize to LightPost
    ↓
PostStore.add_post(author_id, post)
    ↓
Append to author's VecDeque
    ↓
Post available for reads
```

### Read Path (gRPC Request → Response)

```
GetInNetworkPosts(user_id)
    ↓
Fetch following_list (from request or Strato)
    ↓
For each followed author:
    ├─ Lookup author in PostStore
    ├─ Retrieve recent posts
    └─ Filter excluded posts
    ↓
Merge all posts
    ↓
Sort by creation time (newest first)
    ↓
Take top K posts
    ↓
Return response
```

## Memory Management

Thunder uses a **rolling window** strategy:

1. **Retention Window**: Configurable (default 7 days)
2. **Auto-Trim Task**: Runs every 2 minutes
3. **Per-Author Trimming**: Removes posts older than the retention window from each author's queue
4. **Lazy Cleanup**: Posts are also checked and filtered during read operations

**Memory Usage Estimate:**
- ~200 bytes per post (averaged)
- 7-day retention with 500M posts/day → ~700M posts → ~140 GB

## Monitoring

Thunder exports metrics for:

- **Request metrics:**
  - Request count and latency
  - In-flight request count
  - Rejected requests (rate limiting)

- **Post statistics:**
  - Posts found per request
  - Unique authors per request
  - Freshness of returned posts
  - Time range of results

- **Store statistics:**
  - Total posts in memory
  - Unique authors tracked
  - Memory usage
  - Trim operations

## Performance Characteristics

| Operation | Latency |
|-----------|---------|
| Single author lookup | < 10 μs |
| 1000 author lookups | < 10 ms |
| Kafka ingestion | ~1000 posts/sec per thread |
| Auto-trim | ~5 sec for 100M posts |

## Running Thunder

```bash
# Start Thunder service
cargo run --release --bin thunder -- \
  --grpc-port 50051 \
  --http-port 8080 \
  --post-retention-seconds 604800 \
  --kafka-num-threads 4 \
  --max-concurrent-requests 1000 \
  --is-serving
```

## Design Trade-offs

### Why In-Memory?

**Pros:**
- Sub-millisecond latency
- No database load
- Simple architecture

**Cons:**
- Memory intensive
- Requires Kafka replay on restart
- Limited retention window

### Why Not Cache Database Results?

Thunder doesn't cache database results—it builds the index directly from Kafka events. This ensures:

1. **Consistency**: Events are the source of truth
2. **Real-time**: New posts appear immediately
3. **Simplicity**: No cache invalidation logic

### Alternative Approaches Considered

1. **Database with indexes**: Too slow for thousands of authors per request
2. **Distributed cache (Redis/Memcached)**: Network latency adds up with 1000+ lookups
3. **Pre-computed per-user feeds**: Memory explosion with billions of users

Thunder's approach works because:
- The retention window is small (7 days)
- Most users follow a reasonable number of accounts (< 5000)
- In-network posts are a bounded set per user

## Future Improvements

Potential optimizations:

1. **Sharding**: Distribute authors across multiple Thunder instances
2. **Compression**: Use compact binary representation for posts
3. **Tiered Storage**: Hot (1 day) in memory, warm (6 days) on SSD
4. **Delta Updates**: Stream only changed posts to reduce memory
5. **Sampling**: For users following 10K+ accounts, sample authors

## See Also

- [Main README](../README.md) - Overall system architecture
- [Phoenix README](../phoenix/README.md) - Out-of-network retrieval and ranking
- [Home Mixer README](../home-mixer/README.md) - Feed assembly and orchestration

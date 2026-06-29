# Home Mixer: Feed Orchestration Layer

Home Mixer is the orchestration service that assembles the "For You" feed by coordinating candidate retrieval, hydration, filtering, scoring, and selection. It's the central hub that brings together all components of the recommendation system.

## Overview

Home Mixer's job is to:

1. **Retrieve candidates** from multiple sources (Thunder, Phoenix, Ads)
2. **Hydrate** candidates with additional data (metadata, author info, etc.)
3. **Filter** ineligible posts (blocked users, muted keywords, etc.)
4. **Score** candidates using ML models
5. **Select** top candidates for the feed
6. **Apply post-selection filtering** for final validation
7. **Track side effects** (impressions, served history)

It does all of this in **< 100ms** to deliver a responsive user experience.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           HOME MIXER SERVICE                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                    SCORED POSTS SERVER (gRPC)                          │ │
│  │                                                                        │ │
│  │   GetScoredPosts(user_id, num_results, ...) → ranked_posts            │ │
│  └────────────────────────────┬───────────────────────────────────────────┘ │
│                               │                                             │
│                               ▼                                             │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                    FOR YOU CANDIDATE PIPELINE                          │ │
│  │                     (CandidatePipeline framework)                      │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  STAGE 1: QUERY HYDRATION                                              │ │
│  │  ├─ UserActionSeqQueryHydrator (engagement history)                    │ │
│  │  ├─ BlockedUserIdsQueryHydrator (blocked accounts)                     │ │
│  │  ├─ MutedUserIdsQueryHydrator (muted accounts)                         │ │
│  │  ├─ MutualFollowQueryHydrator (mutual follow graph)                    │ │
│  │  ├─ FollowedGrokTopicsQueryHydrator (followed topics)                  │ │
│  │  ├─ ImpressedPostsQueryHydrator (recently viewed posts)                │ │
│  │  └─ ImpressionBloomFilterQueryHydrator (impression dedup)              │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                               │                                             │
│                               ▼                                             │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  STAGE 2: CANDIDATE SOURCING (Parallel)                                │ │
│  │                                                                        │ │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐    │ │
│  │  │  Thunder Source  │  │  Phoenix Source  │  │   Ads Source     │    │ │
│  │  │                  │  │                  │  │                  │    │ │
│  │  │  In-network      │  │  Out-of-network  │  │  Promoted posts  │    │ │
│  │  │  posts from      │  │  posts via ML    │  │  from ad server  │    │ │
│  │  │  followed        │  │  retrieval       │  │                  │    │ │
│  │  │  accounts        │  │                  │  │                  │    │ │
│  │  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘    │ │
│  │           │                     │                     │              │ │
│  │           └─────────────────────┴─────────────────────┘              │ │
│  │                               │                                      │ │
│  │                         ~1000 candidates                             │ │
│  └────────────────────────────────┼──────────────────────────────────────┘ │
│                                   │                                        │
│                                   ▼                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  STAGE 3: CANDIDATE HYDRATION (Parallel)                               │ │
│  │  ├─ CoreDataCandidateHydrator (post metadata)                          │ │
│  │  ├─ GizmoduckHydrator (author profiles)                                │ │
│  │  ├─ VideoDurationCandidateHydrator (video metadata)                    │ │
│  │  ├─ EngagementCountsHydrator (likes, replies, reposts)                 │ │
│  │  ├─ LanguageCodeHydrator (post language)                               │ │
│  │  ├─ HasMediaHydrator (media detection)                                 │ │
│  │  ├─ QuoteHydrator (quoted post data)                                   │ │
│  │  ├─ InNetworkCandidateHydrator (in-network signals)                    │ │
│  │  ├─ SubscriptionHydrator (subscription status)                         │ │
│  │  ├─ MutualFollowJaccardHydrator (mutual follow similarity)             │ │
│  │  ├─ FilteredTopicsHydrator (topic filtering)                           │ │
│  │  ├─ FollowingRepliedUsersHydrator (following graph)                    │ │
│  │  ├─ BlockedByHydrator (blocked relationships)                          │ │
│  │  ├─ AdsBrandSafetyHydrator (brand safety signals)                      │ │
│  │  ├─ AdsBrandSafetyVFHydrator (VF brand safety)                         │ │
│  │  ├─ VFCandidateHydrator (visibility filtering)                         │ │
│  │  └─ TweetTypeMetricsHydrator (post type metrics)                       │ │
│  └────────────────────────────────┬───────────────────────────────────────┘ │
│                                   │                                        │
│                                   ▼                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  STAGE 4: PRE-SCORING FILTERS (Sequential)                             │ │
│  │  ├─ CoreDataHydrationFilter (hydration failures)                       │ │
│  │  ├─ AgeFilter (posts older than threshold)                             │ │
│  │  ├─ AuthorSocialgraphFilter (blocked/muted authors)                    │ │
│  │  └─ More filters...                                                    │ │
│  └────────────────────────────────┬───────────────────────────────────────┘ │
│                                   │                                        │
│                            ~800 candidates                                 │
│                                   │                                        │
│                                   ▼                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  STAGE 5: SCORING (Sequential)                                         │ │
│  │  ├─ PhoenixScorer (ML predictions: P(like), P(reply), ...)             │ │
│  │  ├─ WeightedScorer (combine predictions with weights)                  │ │
│  │  ├─ AuthorDiversityScorer (attenuate repeated authors)                 │ │
│  │  └─ OONScorer (adjust out-of-network scores)                           │ │
│  └────────────────────────────────┬───────────────────────────────────────┘ │
│                                   │                                        │
│                                   ▼                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  STAGE 6: SELECTION                                                    │ │
│  │  ├─ Sort by final score                                                │ │
│  │  ├─ Select top K (default: 50)                                         │ │
│  │  └─ Optional: Blend with ads                                           │ │
│  └────────────────────────────────┬───────────────────────────────────────┘ │
│                                   │                                        │
│                              ~50 candidates                                │
│                                   │                                        │
│                                   ▼                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  STAGE 7: POST-SELECTION FILTERS                                       │ │
│  │  ├─ AncillaryVFFilter (visibility filtering)                           │ │
│  │  └─ DedupConversationFilter (conversation dedup)                       │ │
│  └────────────────────────────────┬───────────────────────────────────────┘ │
│                                   │                                        │
│                                   ▼                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  STAGE 8: SIDE EFFECTS (Async)                                         │ │
│  │  ├─ UpdateServedHistorySideEffect (track served posts)                 │ │
│  │  ├─ UpdatePastRequestTimestampsSideEffect (request timestamps)         │ │
│  │  ├─ TruncateServedHistorySideEffect (cleanup old history)              │ │
│  │  ├─ RerankingKafkaSideEffect (log reranking events)                    │ │
│  │  └─ ScoredStatsSideEffect (stats logging)                              │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                   │                                        │
│                                   ▼                                        │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                    RETURN RANKED FEED                                  │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Key Components

### 1. Scored Posts Server

The main gRPC service that serves feed requests.

**RPC:** `GetScoredPosts(request) → response`

**Request:**
```proto
message GetScoredPostsRequest {
  int64 user_id = 1;
  int32 num_results = 2;
  int32 max_in_network = 3;
  int32 max_out_of_network = 4;
  bool enable_ads = 5;
  // ... additional options
}
```

**Response:**
```proto
message GetScoredPostsResponse {
  repeated ScoredPost posts = 1;
  repeated Impression impressions = 2;
  DebugInfo debug_info = 3;
}
```

### 2. For You Candidate Pipeline

The pipeline that orchestrates all stages of feed assembly. Built using the `CandidatePipeline` framework from the `candidate-pipeline` crate.

**Configuration:**
- Query hydrators (10+)
- Sources (3+)
- Hydrators (15+)
- Filters (10+)
- Scorers (4+)
- Selector (1)
- Post-selection filters (2+)
- Side effects (5+)

### 3. Query Hydrators

Fetch user-level context before candidate retrieval:

| Hydrator | Data Fetched |
|----------|-------------|
| `UserActionSeqQueryHydrator` | Recent engagement history (likes, replies, etc.) |
| `BlockedUserIdsQueryHydrator` | List of blocked accounts |
| `MutedUserIdsQueryHydrator` | List of muted accounts |
| `MutualFollowQueryHydrator` | Mutual follow graph |
| `FollowedGrokTopicsQueryHydrator` | Topics user follows |
| `ImpressedPostsQueryHydrator` | Recently viewed posts |
| `ImpressionBloomFilterQueryHydrator` | Bloom filter for impression dedup |

### 4. Candidate Sources

Retrieve candidates from different systems:

| Source | Description | Typical Count |
|--------|-------------|---------------|
| `ThunderSource` | In-network posts from followed accounts | ~500 |
| `PhoenixSource` | Out-of-network posts via ML retrieval | ~300 |
| `PhoenixMoeSource` | Mixture-of-experts Phoenix retrieval | ~200 |
| `PhoenixTopicsSource` | Topic-based retrieval | ~100 |
| `AdsSource` | Promoted posts from ad server | ~10 |
| `PushToHomeSource` | High-priority push notifications | ~5 |
| `TweetMixerSource` | Fallback/blended source | ~200 |

### 5. Candidate Hydrators

Enrich candidates with additional data (parallel execution):

**Core data:**
- `CoreDataCandidateHydrator`: Post metadata, text, media URLs
- `GizmoduckHydrator`: Author profiles (username, verified status)
- `VideoDurationCandidateHydrator`: Video metadata

**Engagement metrics:**
- `EngagementCountsHydrator`: Like/reply/repost counts
- `TweetTypeMetricsHydrator`: Performance metrics by post type

**Relationships:**
- `InNetworkCandidateHydrator`: In-network signals
- `MutualFollowJaccardHydrator`: Mutual follow similarity
- `FollowingRepliedUsersHydrator`: Following graph expansion
- `BlockedByHydrator`: Check if user is blocked by author

**Content features:**
- `LanguageCodeHydrator`: Detect post language
- `HasMediaHydrator`: Media detection
- `QuoteHydrator`: Quoted post expansion
- `FilteredTopicsHydrator`: Topic filtering

**Safety & quality:**
- `AdsBrandSafetyHydrator`: Brand safety signals
- `AdsBrandSafetyVFHydrator`: VF brand safety
- `VFCandidateHydrator`: Visibility filtering pre-check
- `SubscriptionHydrator`: Subscription/paywall status

### 6. Filters

Remove ineligible candidates:

**Pre-scoring filters:**
- `CoreDataHydrationFilter`: Failed hydration
- `AgeFilter`: Posts older than threshold (e.g., 7 days)
- `AuthorSocialgraphFilter`: Blocked/muted authors
- `RepostDeduplicationFilter`: Duplicate reposts
- `PreviouslySeenPostsFilter`: Already viewed posts
- `PreviouslyServedPostsFilter`: Already served in session
- `MutedKeywordFilter`: Muted keywords
- `IneligibleSubscriptionFilter`: Paywall violations

**Post-selection filters:**
- `AncillaryVFFilter`: Final visibility check (spam, deleted, etc.)
- `DedupConversationFilter`: Deduplicate conversation branches

### 7. Scorers

Assign scores to candidates (sequential execution):

| Scorer | Purpose |
|--------|---------|
| `PhoenixScorer` | ML predictions from Phoenix model |
| `WeightedScorer` | Weighted combination of predictions |
| `AuthorDiversityScorer` | Penalize repeated authors for diversity |
| `OONScorer` | Adjust out-of-network scores |

**Scoring Formula:**

```
final_score = Σ (weight_i × P(action_i))

Where:
  P(action_i) = Phoenix model prediction for action i
  weight_i = configured weight for action i

Positive weights:
  - favorite: 1.0
  - repost: 0.8
  - reply: 0.6
  - click: 0.3
  - share: 1.2

Negative weights:
  - not_interested: -5.0
  - block_author: -10.0
  - mute_author: -8.0
  - report: -15.0
```

### 8. Selector

Sorts candidates by final score and selects top K.

**BlenderSelector:**
- Sorts by score (descending)
- Optionally blends ads at safe positions
- Respects min/max counts per source
- Ensures diversity

### 9. Side Effects

Async operations that run after the response is sent:

- `UpdateServedHistorySideEffect`: Track served posts for deduplication
- `UpdatePastRequestTimestampsSideEffect`: Record request timestamps
- `TruncateServedHistorySideEffect`: Clean up old served history
- `RerankingKafkaSideEffect`: Log reranking events to Kafka
- `ScoredStatsSideEffect`: Export stats for monitoring

## Performance Characteristics

| Metric | Target | Typical |
|--------|--------|---------|
| End-to-end latency | < 100ms | 60-80ms |
| Query hydration | < 10ms | 5ms |
| Candidate retrieval | < 30ms | 20ms |
| Candidate hydration | < 20ms | 15ms |
| Scoring | < 30ms | 25ms |
| Selection | < 5ms | 2ms |

**Breakdown:**
- Thunder RPC: ~5ms
- Phoenix RPC: ~15ms
- Phoenix scorer RPC: ~20ms
- Hydrators (parallel): ~15ms
- Filters + selection: ~5ms
- Overhead: ~10ms

## Configuration

### Feature Switches

Home Mixer uses feature switches for A/B testing and gradual rollouts:

```rust
// Check if a feature is enabled for this request
if query.params().get_bool("enable_new_scoring") {
    // Use new scoring logic
} else {
    // Use old scoring logic
}
```

### Decider

Dynamic configuration loaded from config files:

```yaml
# Scoring weights
phoenix_scorer:
  favorite_weight: 1.0
  repost_weight: 0.8
  reply_weight: 0.6
  
# Filtering thresholds
age_filter:
  max_age_seconds: 604800  # 7 days
  
# Source limits
thunder_source:
  max_candidates: 500
  
phoenix_source:
  max_candidates: 300
```

## Monitoring

### Metrics

Key metrics exported:

**Request metrics:**
- `home_mixer_requests_total` - Total requests
- `home_mixer_request_duration_seconds` - Request latency
- `home_mixer_request_size` - Number of posts returned

**Stage metrics:**
- `home_mixer_query_hydration_duration_seconds`
- `home_mixer_candidate_retrieval_duration_seconds`
- `home_mixer_hydration_duration_seconds`
- `home_mixer_filtering_duration_seconds`
- `home_mixer_scoring_duration_seconds`
- `home_mixer_selection_duration_seconds`

**Candidate metrics:**
- `home_mixer_candidates_sourced` - Candidates per source
- `home_mixer_candidates_filtered` - Filtered candidates
- `home_mixer_candidates_selected` - Selected candidates

**Error metrics:**
- `home_mixer_hydration_failures` - Hydration errors
- `home_mixer_source_failures` - Source errors
- `home_mixer_scorer_failures` - Scoring errors

### Logging

Structured logs with trace IDs:

```rust
info!(
    trace_id = %trace_id,
    user_id = %user_id,
    candidates_sourced = candidates.len(),
    candidates_selected = selected.len(),
    duration_ms = duration.as_millis(),
    "Feed request completed"
);
```

## Running Home Mixer

```bash
# Start Home Mixer service
cargo run --release --bin home-mixer -- \
  --grpc-port 50051 \
  --metrics-port 9090 \
  --datacenter atla \
  --shard-coordinate 0 \
  --shard-total-size 500

# With feature switches
cargo run --release --bin home-mixer -- \
  --grpc-port 50051 \
  --fs-path /config/featureswitches.yaml

# With TLS
export TLS_CERT_PATH=/certs/server.crt
export TLS_KEY_PATH=/certs/server.key
cargo run --release --bin home-mixer -- \
  --grpc-port 50051
```

## Debugging

### Debug Info

Responses include debug information:

```proto
message DebugInfo {
  map<string, int32> candidates_by_source = 1;
  map<string, int32> filtered_by_filter = 2;
  repeated string applied_scorers = 3;
  int64 total_duration_ms = 4;
  map<string, int64> stage_durations_ms = 5;
}
```

### Trace Logging

Enable verbose tracing:

```bash
export RUST_LOG=home_mixer=debug,candidate_pipeline=trace
cargo run --release --bin home-mixer
```

## Design Decisions

### Why CandidatePipeline Framework?

- **Separation of concerns**: Each stage is independent
- **Parallel execution**: Sources and hydrators run concurrently
- **Easy to extend**: Add new sources/hydrators/filters without changing core logic
- **Testable**: Each component can be tested in isolation

### Why Multiple Sources?

Different sources provide different types of candidates:
- **Thunder**: Fresh in-network content
- **Phoenix**: Personalized out-of-network content
- **Ads**: Monetization
- **Topics**: Interest-based discovery

### Why Sequential Scoring?

Scorers run sequentially because:
- Each scorer may depend on previous scores
- Author diversity scorer needs all base scores
- Allows for score debugging and inspection

### Why Post-Selection Filters?

Some checks are too expensive to run on all candidates:
- VF (visibility filtering) requires external RPC
- Conversation dedup needs the final selected set

## Future Improvements

1. **Caching**: Cache Phoenix scores for recently-scored posts
2. **Pre-computation**: Pre-compute candidate embeddings offline
3. **Batching**: Batch hydrator requests more aggressively
4. **Streaming**: Stream candidates as they're ready
5. **Predictive prefetch**: Start fetching next page before user scrolls

## See Also

- [Main README](../README.md) - Overall system architecture
- [Candidate Pipeline README](../candidate-pipeline/README.md) - Framework details
- [Phoenix README](../phoenix/README.md) - ML ranking and retrieval
- [Thunder README](../thunder/README.md) - In-network post store
- [Grox README](../grox/README.md) - Content understanding

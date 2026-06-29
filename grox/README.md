# Grox: Content Understanding Pipeline

Grox is a task execution engine for content understanding workloads. It provides classifiers, embedders, and policy enforcement for posts, powering safety, quality, and recommendation systems.

## Overview

Grox processes posts through configurable task pipelines that can:

- **Classify content**: Spam detection, topic classification, PTOS policy violations
- **Generate embeddings**: Multi-modal post embeddings for similarity search
- **Extract features**: Author metrics, engagement patterns, content signals
- **Enforce policies**: Brand safety, sensitive content filtering

The system is designed for:
- **High throughput**: Process millions of posts per day
- **Low latency**: Real-time inference for live posts
- **Extensibility**: Easy to add new classifiers and tasks
- **Reliability**: Graceful degradation and error handling

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              GROX SYSTEM                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         DISPATCHER                                     │ │
│  │  (Receives requests, queues tasks, returns results)                   │ │
│  │                                                                        │ │
│  │  ┌──────────────────┐                    ┌──────────────────┐         │ │
│  │  │  gRPC Requests   │───────────────────▶│   Task Queue     │         │ │
│  │  │                  │                    │                  │         │ │
│  │  │  • Post          │                    │  [task, task,    │         │ │
│  │  │  • UserContext   │                    │   task, ...]     │         │ │
│  │  │  • Plan name     │                    │                  │         │ │
│  │  └──────────────────┘                    └────────┬─────────┘         │ │
│  │                                                   │                   │ │
│  │                          ┌────────────────────────┘                   │ │
│  │                          │                                            │ │
│  │                          ▼                                            │ │
│  │              ┌───────────────────────┐                                │ │
│  │              │   Response Queue      │                                │ │
│  │              │  (Results ready)      │                                │ │
│  │              └───────────┬───────────┘                                │ │
│  │                          │                                            │ │
│  │                          ▼                                            │ │
│  │              ┌───────────────────────┐                                │ │
│  │              │  Return to caller     │                                │ │
│  │              └───────────────────────┘                                │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│                                  │                                          │
│                                  ▼                                          │
│                                                                             │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                            ENGINE                                      │ │
│  │  (Processes tasks from queue using multi-process workers)             │ │
│  │                                                                        │ │
│  │     ┌────────────┐       ┌────────────┐       ┌────────────┐          │ │
│  │     │  Worker 1  │       │  Worker 2  │       │  Worker N  │          │ │
│  │     │            │       │            │       │            │          │ │
│  │     │  Executes  │       │  Executes  │       │  Executes  │          │ │
│  │     │  Plan      │       │  Plan      │       │  Plan      │          │ │
│  │     │            │       │            │       │            │          │ │
│  │     └─────┬──────┘       └─────┬──────┘       └─────┬──────┘          │ │
│  │           │                    │                    │                 │ │
│  │           └────────────────────┼────────────────────┘                 │ │
│  │                                │                                      │ │
│  │                                ▼                                      │ │
│  │                    ┌───────────────────────┐                          │ │
│  │                    │    PLAN MASTER        │                          │ │
│  │                    │  (Routes to plans)    │                          │ │
│  │                    └───────────┬───────────┘                          │ │
│  │                                │                                      │ │
│  │                                ▼                                      │ │
│  │         ┌──────────────────────────────────────────────┐              │ │
│  │         │              PLANS                           │              │ │
│  │         │  (Task-specific pipelines)                   │              │ │
│  │         │                                              │              │ │
│  │         │  • plan_post_embedding_v5                   │              │ │
│  │         │  • plan_post_safety                         │              │ │
│  │         │  • plan_spam_comment                        │              │ │
│  │         │  • plan_initial_banger                      │              │ │
│  │         │  • plan_safety_ptos                         │              │ │
│  │         │  • plan_reply_ranking                       │              │ │
│  │         │                                              │              │ │
│  │         └────────────────┬─────────────────────────────┘              │ │
│  │                          │                                            │ │
│  │                          ▼                                            │ │
│  │         ┌────────────────────────────────────┐                        │ │
│  │         │      TASK EXECUTION                │                        │ │
│  │         │  (Classifiers, embedders, etc.)    │                        │ │
│  │         │                                    │                        │ │
│  │         │  ┌──────────────────────────────┐  │                        │ │
│  │         │  │  Classifiers                 │  │                        │ │
│  │         │  │  • Spam detection            │  │                        │ │
│  │         │  │  • Topic classification      │  │                        │ │
│  │         │  │  • Safety classifiers        │  │                        │ │
│  │         │  └──────────────────────────────┘  │                        │ │
│  │         │                                    │                        │ │
│  │         │  ┌──────────────────────────────┐  │                        │ │
│  │         │  │  Embedders                   │  │                        │ │
│  │         │  │  • Multimodal embeddings     │  │                        │ │
│  │         │  │  • Text embeddings           │  │                        │ │
│  │         │  │  • Image embeddings          │  │                        │ │
│  │         │  └──────────────────────────────┘  │                        │ │
│  │         │                                    │                        │ │
│  │         │  ┌──────────────────────────────┐  │                        │ │
│  │         │  │  Summarizers                 │  │                        │ │
│  │         │  │  • Post summarization        │  │                        │ │
│  │         │  │  • Thread summarization      │  │                        │ │
│  │         │  └──────────────────────────────┘  │                        │ │
│  │         └────────────────────────────────────┘                        │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Key Components

### 1. Dispatcher

The `Dispatcher` is the gRPC frontend that:
- Receives requests from clients
- Validates and queues tasks
- Monitors task completion
- Returns results to callers

**Key responsibilities:**
- Request validation and rate limiting
- Task queue management
- Timeout handling
- Result caching (optional)

### 2. Engine

The `Engine` runs worker processes that:
- Pull tasks from the queue
- Execute plans via `PlanMaster`
- Handle errors and retries
- Report metrics

**Architecture:**
- Multi-process design for CPU isolation
- Each worker runs independently
- Shared queue for load balancing
- Graceful shutdown on SIGTERM

### 3. Plans

Plans are task-specific pipelines that define what processing to apply. Each plan is a directed graph of tasks.

#### Available Plans

| Plan | Purpose |
|------|---------|
| `plan_post_embedding_v5` | Generate v5 embeddings for posts |
| `plan_post_embedding_v5_for_reply` | Generate embeddings optimized for reply ranking |
| `plan_post_embedding_with_summary` | Generate embeddings with post summarization |
| `plan_post_safety` | Run safety classifiers on posts |
| `plan_safety_ptos` | PTOS (Platform Terms of Service) policy checks |
| `plan_spam_comment` | Detect spam in comments/replies |
| `plan_initial_banger` | Identify high-quality posts early |
| `plan_reply_ranking` | Score and rank replies to a post |
| `plan_master` | Routes to appropriate plan based on request |

#### Plan Structure

```python
class Plan:
    def __init__(self):
        self.tasks = []  # List of tasks to execute
        self.dependencies = {}  # Task dependency graph
    
    async def execute(self, payload: TaskPayload) -> TaskResult:
        """Execute the plan on the given payload"""
        # 1. Validate inputs
        # 2. Load data (post, user, context)
        # 3. Execute tasks in dependency order
        # 4. Aggregate results
        # 5. Return formatted output
```

### 4. Tasks

Tasks are the atomic units of work. Examples:

**Classifiers:**
- `SpamClassifier`: Detect spam posts
- `ToxicityClassifier`: Detect toxic content
- `SafetyClassifier`: Policy violation detection
- `TopicClassifier`: Assign topic labels

**Embedders:**
- `MultimodalPostEmbedderV5`: Latest multimodal embeddings
- `TextEmbedder`: Text-only embeddings
- `ImageEmbedder`: Image embeddings

**Summarizers:**
- `PostSummarizer`: Generate post summaries
- `ThreadSummarizer`: Summarize conversation threads

### 5. Data Loaders

Data loaders fetch required data for tasks:

- `StratoLoader`: Load data from Strato (user profiles, etc.)
- `MessageQueueLoader`: Stream data from Kafka/Pulsar
- `MediaProcessor`: Process images and videos
- `ASRProcessor`: Automatic speech recognition for videos

## Task Execution Flow

```
┌────────────────────────────────────────────────────────────────────────┐
│                        TASK LIFECYCLE                                  │
└────────────────────────────────────────────────────────────────────────┘

1. Request arrives via gRPC
   ↓
2. Dispatcher validates and creates TaskPayload
   ↓
3. TaskPayload queued to task_queue
   ↓
4. Engine worker picks up task
   ↓
5. PlanMaster routes to appropriate Plan
   ↓
6. Plan executes tasks in dependency order:
   ├─ Load post data
   ├─ Load media (if needed)
   ├─ Run classifiers in parallel
   ├─ Generate embeddings
   └─ Run summarizers
   ↓
7. Plan returns TaskResult
   ↓
8. Engine puts TaskResult in resp_queue
   ↓
9. Dispatcher returns result to caller
```

## Configuration

Key settings in `grox_config`:

```python
grox_config = {
    "engine": {
        "num_workers": 8,           # Number of worker processes
        "queue_size": 10000,        # Max tasks in queue
        "timeout_seconds": 30,      # Task timeout
    },
    "dispatcher": {
        "grpc_port": 50052,
        "max_concurrent": 1000,
    },
    "models": {
        "embedder_v5": {
            "model_path": "/models/embedder_v5.ckpt",
            "batch_size": 32,
        },
        "safety_classifier": {
            "model_path": "/models/safety.ckpt",
            "threshold": 0.85,
        },
    },
}
```

## Performance Characteristics

| Metric | Value |
|--------|-------|
| Throughput | ~5000 tasks/sec |
| P50 latency | 20 ms |
| P99 latency | 150 ms |
| Worker processes | 8-16 |
| Queue depth | < 100 (healthy) |

## Use Cases

### 1. Post Safety Classification

```python
# Request
task = TaskPayload(
    plan="plan_post_safety",
    post=Post(id=123, text="..."),
)

# Response
result = TaskResult(
    task=task,
    success=True,
    output={
        "spam_score": 0.02,
        "toxicity_score": 0.15,
        "ptos_violation": False,
        "safe_to_show": True,
    }
)
```

### 2. Generate Post Embeddings

```python
# Request
task = TaskPayload(
    plan="plan_post_embedding_v5",
    post=Post(id=456, text="...", media=[...]),
)

# Response
result = TaskResult(
    task=task,
    success=True,
    output={
        "embedding": [0.123, -0.456, ...],  # 256-dim vector
        "embedding_version": "v5",
    }
)
```

### 3. Reply Ranking

```python
# Request
task = TaskPayload(
    plan="plan_reply_ranking",
    post=Post(id=789),  # Parent post
    user_context=UserContext(user_id=123),
)

# Response
result = TaskResult(
    task=task,
    success=True,
    output={
        "replies": [
            {"reply_id": 101, "score": 0.95},
            {"reply_id": 102, "score": 0.87},
            {"reply_id": 103, "score": 0.76},
        ]
    }
)
```

## Monitoring and Observability

Grox exports metrics via Prometheus:

**Request metrics:**
- `grox_dispatcher_requests_total` - Total requests
- `grox_dispatcher_request_duration_seconds` - Request latency
- `grox_queue_depth` - Current queue size

**Task metrics:**
- `grox_engine_task_success_count` - Successful tasks
- `grox_engine_task_error_count` - Failed tasks
- `grox_engine_task_processing_time` - Task execution time

**Model metrics:**
- `grox_model_inference_time` - Model inference latency
- `grox_model_batch_size` - Batch size used
- `grox_model_errors` - Model errors

## Running Grox

```bash
# Start Grox server
python -m grox.main

# With custom config
GROX_CONFIG=/path/to/config.yaml python -m grox.main

# Environment variables
export GROX_NUM_WORKERS=16
export GROX_GRPC_PORT=50052
export GROX_QUEUE_SIZE=20000

python -m grox.main
```

## Adding a New Plan

To add a new plan:

1. **Create plan file** in `grox/plans/`:

```python
# grox/plans/plan_my_new_feature.py

from grox.plans.plan import Plan
from grox.schedules.types import TaskPayload, TaskResult

class PlanMyNewFeature(Plan):
    async def execute(self, payload: TaskPayload) -> TaskResult:
        # 1. Load required data
        post = payload.post
        
        # 2. Execute tasks
        result = await self.run_my_classifier(post)
        
        # 3. Return result
        return TaskResult(
            task=payload,
            success=True,
            output={"my_feature_score": result}
        )
```

2. **Register in PlanMaster**:

```python
# grox/plans/plan_master.py

class PlanMaster:
    PLANS = {
        "plan_my_new_feature": PlanMyNewFeature(),
        # ... existing plans
    }
```

3. **Test the plan**:

```python
# Test
task = TaskPayload(plan="plan_my_new_feature", post=test_post)
result = await PlanMaster.exec(task)
assert result.success
```

## Design Decisions

### Why Multi-Process?

- **CPU-bound workloads**: Model inference benefits from multiple processes
- **GIL avoidance**: Python's GIL limits multi-threading effectiveness
- **Isolation**: Process crashes don't bring down the entire system

### Why Shared Queue?

- **Load balancing**: Workers pull tasks as they become available
- **Simplicity**: No complex routing or coordination
- **Backpressure**: Queue depth provides natural rate limiting

### Error Handling Strategy

1. **Task-level errors**: Caught and returned as failed TaskResult
2. **Worker-level errors**: Worker restarts automatically
3. **Queue-level errors**: Graceful degradation with backpressure
4. **System-level errors**: Health checks and alerting

## Future Improvements

Potential enhancements:

1. **Priority queues**: Urgent tasks (e.g., new posts) processed first
2. **GPU pooling**: Share GPUs across workers
3. **Batching**: Automatic batching of similar tasks
4. **Caching**: Cache classifier results for duplicate posts
5. **Sharding**: Distribute work across multiple Grox instances

## See Also

- [Main README](../README.md) - Overall system architecture
- [Phoenix README](../phoenix/README.md) - Recommendation models
- [Home Mixer README](../home-mixer/README.md) - Feed orchestration

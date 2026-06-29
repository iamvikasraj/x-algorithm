# Candidate Pipeline: Reusable Recommendation Framework

The Candidate Pipeline is a composable framework for building recommendation systems in Rust. It provides traits and orchestration logic for the common stages of recommendation pipelines: query hydration, candidate sourcing, hydration, filtering, scoring, and selection.

## Overview

Most recommendation systems follow a similar pattern:

1. **Hydrate query** - Fetch user context and features
2. **Source candidates** - Retrieve candidate items from various sources
3. **Hydrate candidates** - Enrich candidates with additional data
4. **Filter** - Remove ineligible candidates
5. **Score** - Assign relevance scores
6. **Select** - Pick top-K candidates
7. **Side effects** - Log, cache, or trigger downstream actions

The Candidate Pipeline framework abstracts this pattern into reusable traits, allowing you to focus on **business logic** rather than **orchestration**.

## Why Use Candidate Pipeline?

### Problems It Solves

**Without framework:**
```rust
// Handwritten orchestration - error-prone and repetitive
async fn get_recommendations(user_id: i64) -> Vec<Item> {
    // Manual query hydration
    let user = fetch_user(user_id).await?;
    let history = fetch_history(user_id).await?;
    
    // Manual candidate sourcing with error handling
    let mut candidates = vec![];
    match fetch_source_1(&user).await {
        Ok(items) => candidates.extend(items),
        Err(e) => log::error!("Source 1 failed: {}", e),
    }
    match fetch_source_2(&user).await {
        Ok(items) => candidates.extend(items),
        Err(e) => log::error!("Source 2 failed: {}", e),
    }
    
    // Manual hydration with parallel execution
    let futures: Vec<_> = candidates.iter()
        .map(|c| hydrate_candidate(c))
        .collect();
    let hydrated = join_all(futures).await;
    
    // Manual filtering
    let filtered: Vec<_> = hydrated.into_iter()
        .filter(|c| !is_blocked(c))
        .filter(|c| c.age < MAX_AGE)
        .collect();
    
    // Manual scoring
    let mut scored = vec![];
    for candidate in filtered {
        let score = compute_score(&candidate).await?;
        scored.push((candidate, score));
    }
    
    // Manual selection
    scored.sort_by(|a, b| b.1.partial_cmp(&a.1).unwrap());
    scored.into_iter().take(50).map(|(c, _)| c).collect()
}
```

**With framework:**
```rust
// Clean, declarative pipeline definition
pub struct MyRecommendationPipeline {
    query_hydrators: Vec<Box<dyn QueryHydrator<Query>>>,
    sources: Vec<Box<dyn Source<Query, Candidate>>>,
    hydrators: Vec<Box<dyn Hydrator<Query, Candidate>>>,
    filters: Vec<Box<dyn Filter<Query, Candidate>>>,
    scorers: Vec<Box<dyn Scorer<Query, Candidate>>>,
    selector: Box<dyn Selector<Query, Candidate>>,
    side_effects: Arc<Vec<Box<dyn SideEffect<Query, Candidate>>>>,
}

impl CandidatePipeline<Query, Candidate> for MyRecommendationPipeline {
    // Just return your components - framework handles orchestration
    fn query_hydrators(&self) -> &[Box<dyn QueryHydrator<Query>>] { &self.query_hydrators }
    fn sources(&self) -> &[Box<dyn Source<Query, Candidate>>] { &self.sources }
    fn hydrators(&self) -> &[Box<dyn Hydrator<Query, Candidate>>] { &self.hydrators }
    fn filters(&self) -> &[Box<dyn Filter<Query, Candidate>>] { &self.filters }
    fn scorers(&self) -> &[Box<dyn Scorer<Query, Candidate>>] { &self.scorers }
    fn selector(&self) -> &dyn Selector<Query, Candidate> { &*self.selector }
    fn side_effects(&self) -> Arc<Vec<Box<dyn SideEffect<Query, Candidate>>>> {
        Arc::clone(&self.side_effects)
    }
    fn result_size(&self) -> usize { 50 }
}

// Execute with automatic orchestration, parallelization, and error handling
let result = pipeline.execute(query).await;
```

### Benefits

✅ **Automatic parallelization** - Sources and hydrators run concurrently  
✅ **Error handling** - Graceful degradation when components fail  
✅ **Metrics** - Built-in latency and success rate tracking  
✅ **Logging** - Structured logs with trace IDs  
✅ **Testability** - Mock individual components easily  
✅ **Composability** - Mix and match components across pipelines  
✅ **Type safety** - Rust's type system prevents many bugs  

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CANDIDATE PIPELINE FRAMEWORK                        │
└─────────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────┐
│  CandidatePipeline::execute(query)                                         │
└────────────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
     ┌─────────────────────────────────────────────────────────────┐
     │  STAGE 1: QUERY HYDRATION                                   │
     │  ┌────────────────┐   ┌────────────────┐   ┌─────────────┐ │
     │  │ QueryHydrator1 │   │ QueryHydrator2 │   │    ...      │ │
     │  └────────────────┘   └────────────────┘   └─────────────┘ │
     │           │                   │                    │        │
     │           └───────────────────┴────────────────────┘        │
     │                              │ (Sequential)                 │
     └──────────────────────────────┼──────────────────────────────┘
                                    │
                                    ▼ Hydrated Query
     ┌─────────────────────────────────────────────────────────────┐
     │  STAGE 2: CANDIDATE SOURCING                                │
     │  ┌────────────────┐   ┌────────────────┐   ┌─────────────┐ │
     │  │    Source1     │   │    Source2     │   │    ...      │ │
     │  └────────┬───────┘   └────────┬───────┘   └──────┬──────┘ │
     │           │                    │                   │        │
     │           └────────────────────┴───────────────────┘        │
     │                       │ (Parallel)                          │
     └───────────────────────┼─────────────────────────────────────┘
                             │
                             ▼ Vec<Candidate>
     ┌─────────────────────────────────────────────────────────────┐
     │  STAGE 3: CANDIDATE HYDRATION                               │
     │  ┌────────────────┐   ┌────────────────┐   ┌─────────────┐ │
     │  │   Hydrator1    │   │   Hydrator2    │   │    ...      │ │
     │  └────────┬───────┘   └────────┬───────┘   └──────┬──────┘ │
     │           │                    │                   │        │
     │           └────────────────────┴───────────────────┘        │
     │                       │ (Parallel)                          │
     └───────────────────────┼─────────────────────────────────────┘
                             │
                             ▼ Vec<Candidate> (hydrated)
     ┌─────────────────────────────────────────────────────────────┐
     │  STAGE 4: PRE-SCORING FILTERS                               │
     │  ┌────────────────┐   ┌────────────────┐   ┌─────────────┐ │
     │  │    Filter1     │   │    Filter2     │   │    ...      │ │
     │  └────────┬───────┘   └────────┬───────┘   └──────┬──────┘ │
     │           │                    │                   │        │
     │           └────────────────────┴───────────────────┘        │
     │                       │ (Sequential)                        │
     └───────────────────────┼─────────────────────────────────────┘
                             │
                             ▼ Vec<Candidate> (filtered)
     ┌─────────────────────────────────────────────────────────────┐
     │  STAGE 5: SCORING                                           │
     │  ┌────────────────┐   ┌────────────────┐   ┌─────────────┐ │
     │  │    Scorer1     │   │    Scorer2     │   │    ...      │ │
     │  └────────┬───────┘   └────────┬───────┘   └──────┬──────┘ │
     │           │                    │                   │        │
     │           └────────────────────┴───────────────────┘        │
     │                       │ (Sequential)                        │
     └───────────────────────┼─────────────────────────────────────┘
                             │
                             ▼ Vec<Candidate> (scored)
     ┌─────────────────────────────────────────────────────────────┐
     │  STAGE 6: SELECTION                                         │
     │  ┌────────────────────────────────────────────────────────┐ │
     │  │            Selector                                    │ │
     │  │  (Sort by score, select top K)                         │ │
     │  └────────────────────────────────────────────────────────┘ │
     └───────────────────────┼─────────────────────────────────────┘
                             │
                             ▼ Vec<Candidate> (selected)
     ┌─────────────────────────────────────────────────────────────┐
     │  STAGE 7: POST-SELECTION FILTERS                            │
     │  ┌────────────────┐   ┌────────────────┐                   │
     │  │PostSelFilter1  │   │PostSelFilter2  │                   │
     │  └────────┬───────┘   └────────┬───────┘                   │
     │           │                    │                            │
     │           └────────────────────┘                            │
     │                       │ (Sequential)                        │
     └───────────────────────┼─────────────────────────────────────┘
                             │
                             ▼ Vec<Candidate> (final)
     ┌─────────────────────────────────────────────────────────────┐
     │  STAGE 8: SIDE EFFECTS (Async, non-blocking)                │
     │  ┌────────────────┐   ┌────────────────┐   ┌─────────────┐ │
     │  │  SideEffect1   │   │  SideEffect2   │   │    ...      │ │
     │  └────────────────┘   └────────────────┘   └─────────────┘ │
     └─────────────────────────────────────────────────────────────┘
                             │
                             ▼
     ┌─────────────────────────────────────────────────────────────┐
     │  RETURN PipelineResult<Query, Candidate>                    │
     │  • retrieved_candidates                                     │
     │  • filtered_candidates                                      │
     │  • selected_candidates                                      │
     │  • query (Arc)                                              │
     └─────────────────────────────────────────────────────────────┘
```

## Core Traits

### PipelineQuery

Represents a user request with feature switches and configuration:

```rust
pub trait PipelineQuery: Clone + Send + Sync + 'static {
    fn params(&self) -> &xai_feature_switches::Params;
    fn decider(&self) -> Option<&xai_decider::Decider>;
}
```

**Example:**
```rust
#[derive(Clone)]
pub struct MyQuery {
    pub user_id: i64,
    pub num_results: usize,
    pub params: xai_feature_switches::Params,
}

impl PipelineQuery for MyQuery {
    fn params(&self) -> &xai_feature_switches::Params { &self.params }
    fn decider(&self) -> Option<&xai_decider::Decider> { None }
}
```

### PipelineCandidate

Represents a candidate item (post, product, video, etc.):

```rust
pub trait PipelineCandidate: Clone + Send + Sync + 'static {}
impl<T> PipelineCandidate for T where T: Clone + Send + Sync + 'static {}
```

**Example:**
```rust
#[derive(Clone)]
pub struct MyCandidate {
    pub id: i64,
    pub score: Option<f64>,
    pub metadata: HashMap<String, String>,
}

// Automatically implements PipelineCandidate
```

### QueryHydrator

Enriches the query with user context:

```rust
#[async_trait]
pub trait QueryHydrator<Q>: Send + Sync
where
    Q: PipelineQuery,
{
    fn name(&self) -> &str;
    async fn hydrate(&self, query: Arc<Q>) -> Result<Arc<Q>, Status>;
}
```

**Example:**
```rust
pub struct FetchUserHistoryHydrator;

#[async_trait]
impl QueryHydrator<MyQuery> for FetchUserHistoryHydrator {
    fn name(&self) -> &str { "FetchUserHistory" }
    
    async fn hydrate(&self, query: Arc<MyQuery>) -> Result<Arc<MyQuery>, Status> {
        let mut query = (*query).clone();
        query.user_history = fetch_history(query.user_id).await?;
        Ok(Arc::new(query))
    }
}
```

### Source

Retrieves candidates from a data source:

```rust
#[async_trait]
pub trait Source<Q, C>: Send + Sync
where
    Q: PipelineQuery,
    C: PipelineCandidate,
{
    fn name(&self) -> &str;
    async fn get(&self, query: Arc<Q>) -> Result<Vec<C>, Status>;
}
```

**Example:**
```rust
pub struct DatabaseSource {
    pool: DatabasePool,
}

#[async_trait]
impl Source<MyQuery, MyCandidate> for DatabaseSource {
    fn name(&self) -> &str { "Database" }
    
    async fn get(&self, query: Arc<MyQuery>) -> Result<Vec<MyCandidate>, Status> {
        let candidates = sqlx::query_as("SELECT * FROM items WHERE ...")
            .fetch_all(&self.pool)
            .await?;
        Ok(candidates)
    }
}
```

### Hydrator

Enriches candidates with additional data:

```rust
#[async_trait]
pub trait Hydrator<Q, C>: Send + Sync
where
    Q: PipelineQuery,
    C: PipelineCandidate,
{
    fn name(&self) -> &str;
    async fn hydrate(&self, query: Arc<Q>, candidates: Vec<C>) -> Vec<C>;
}
```

**Example:**
```rust
pub struct AuthorInfoHydrator {
    client: GrpcClient,
}

#[async_trait]
impl Hydrator<MyQuery, MyCandidate> for AuthorInfoHydrator {
    fn name(&self) -> &str { "AuthorInfo" }
    
    async fn hydrate(&self, _query: Arc<MyQuery>, candidates: Vec<MyCandidate>) -> Vec<MyCandidate> {
        // Fetch author info in parallel
        let futures = candidates.iter().map(|c| self.fetch_author(c.author_id));
        let authors = join_all(futures).await;
        
        // Enrich candidates
        candidates.into_iter()
            .zip(authors)
            .map(|(mut c, author)| {
                c.author_name = author.name;
                c
            })
            .collect()
    }
}
```

### Filter

Removes candidates that don't meet criteria:

```rust
#[async_trait]
pub trait Filter<Q, C>: Send + Sync
where
    Q: PipelineQuery,
    C: PipelineCandidate,
{
    fn name(&self) -> &str;
    async fn filter(&self, query: Arc<Q>, candidates: Vec<C>) -> Vec<C>;
}
```

**Example:**
```rust
pub struct AgeFilter {
    max_age_days: i64,
}

#[async_trait]
impl Filter<MyQuery, MyCandidate> for AgeFilter {
    fn name(&self) -> &str { "Age" }
    
    async fn filter(&self, _query: Arc<MyQuery>, candidates: Vec<MyCandidate>) -> Vec<MyCandidate> {
        let cutoff = Utc::now() - Duration::days(self.max_age_days);
        candidates.into_iter()
            .filter(|c| c.created_at > cutoff)
            .collect()
    }
}
```

### Scorer

Assigns scores to candidates:

```rust
#[async_trait]
pub trait Scorer<Q, C>: Send + Sync
where
    Q: PipelineQuery,
    C: PipelineCandidate,
{
    fn name(&self) -> &str;
    async fn score(&self, query: Arc<Q>, candidates: Vec<C>) -> Vec<C>;
}
```

**Example:**
```rust
pub struct MLScorer {
    model: Arc<Model>,
}

#[async_trait]
impl Scorer<MyQuery, MyCandidate> for MLScorer {
    fn name(&self) -> &str { "MLModel" }
    
    async fn score(&self, query: Arc<MyQuery>, mut candidates: Vec<MyCandidate>) -> Vec<MyCandidate> {
        // Batch inference
        let features = candidates.iter().map(|c| extract_features(c)).collect();
        let scores = self.model.predict(features).await;
        
        for (candidate, score) in candidates.iter_mut().zip(scores) {
            candidate.score = Some(score);
        }
        
        candidates
    }
}
```

### Selector

Selects top-K candidates:

```rust
#[async_trait]
pub trait Selector<Q, C>: Send + Sync
where
    Q: PipelineQuery,
    C: PipelineCandidate,
{
    fn name(&self) -> &str;
    async fn select(&self, query: Arc<Q>, candidates: Vec<C>) -> SelectResult<C>;
}

pub struct SelectResult<C> {
    pub selected: Vec<C>,
    pub remainder: Vec<C>,
}
```

**Example:**
```rust
pub struct TopKSelector;

#[async_trait]
impl Selector<MyQuery, MyCandidate> for TopKSelector {
    fn name(&self) -> &str { "TopK" }
    
    async fn select(&self, query: Arc<MyQuery>, mut candidates: Vec<MyCandidate>) -> SelectResult<MyCandidate> {
        // Sort by score descending
        candidates.sort_by(|a, b| {
            b.score.partial_cmp(&a.score).unwrap_or(std::cmp::Ordering::Equal)
        });
        
        let selected = candidates.iter().take(query.num_results).cloned().collect();
        let remainder = candidates.into_iter().skip(query.num_results).collect();
        
        SelectResult { selected, remainder }
    }
}
```

### SideEffect

Async post-processing (logging, caching, etc.):

```rust
#[async_trait]
pub trait SideEffect<Q, C>: Send + Sync
where
    Q: PipelineQuery,
    C: PipelineCandidate,
{
    fn name(&self) -> &str;
    async fn apply(&self, input: Arc<SideEffectInput<Q, C>>);
}

pub struct SideEffectInput<Q, C> {
    pub query: Arc<Q>,
    pub selected_candidates: Vec<C>,
    pub all_candidates: Vec<C>,
}
```

**Example:**
```rust
pub struct LoggingSideEffect;

#[async_trait]
impl SideEffect<MyQuery, MyCandidate> for LoggingSideEffect {
    fn name(&self) -> &str { "Logging" }
    
    async fn apply(&self, input: Arc<SideEffectInput<MyQuery, MyCandidate>>) {
        log::info!(
            "Request for user {} returned {} candidates",
            input.query.user_id,
            input.selected_candidates.len()
        );
    }
}
```

## Building a Pipeline

### Step 1: Define Query and Candidate Types

```rust
#[derive(Clone)]
pub struct MyQuery {
    pub user_id: i64,
    pub num_results: usize,
    pub params: xai_feature_switches::Params,
}

impl PipelineQuery for MyQuery {
    fn params(&self) -> &xai_feature_switches::Params { &self.params }
    fn decider(&self) -> Option<&xai_decider::Decider> { None }
}

#[derive(Clone)]
pub struct MyCandidate {
    pub id: i64,
    pub score: Option<f64>,
}
```

### Step 2: Implement Components

```rust
// Implement your hydrators, sources, filters, scorers, selector, side effects
// (See examples above)
```

### Step 3: Create Pipeline

```rust
pub struct MyPipeline {
    query_hydrators: Vec<Box<dyn QueryHydrator<MyQuery>>>,
    sources: Vec<Box<dyn Source<MyQuery, MyCandidate>>>,
    hydrators: Vec<Box<dyn Hydrator<MyQuery, MyCandidate>>>,
    filters: Vec<Box<dyn Filter<MyQuery, MyCandidate>>>,
    scorers: Vec<Box<dyn Scorer<MyQuery, MyCandidate>>>,
    selector: Box<dyn Selector<MyQuery, MyCandidate>>,
    side_effects: Arc<Vec<Box<dyn SideEffect<MyQuery, MyCandidate>>>>,
}

impl CandidatePipeline<MyQuery, MyCandidate> for MyPipeline {
    fn query_hydrators(&self) -> &[Box<dyn QueryHydrator<MyQuery>>] {
        &self.query_hydrators
    }
    fn sources(&self) -> &[Box<dyn Source<MyQuery, MyCandidate>>] {
        &self.sources
    }
    fn hydrators(&self) -> &[Box<dyn Hydrator<MyQuery, MyCandidate>>] {
        &self.hydrators
    }
    fn filters(&self) -> &[Box<dyn Filter<MyQuery, MyCandidate>>] {
        &self.filters
    }
    fn scorers(&self) -> &[Box<dyn Scorer<MyQuery, MyCandidate>>] {
        &self.scorers
    }
    fn selector(&self) -> &dyn Selector<MyQuery, MyCandidate> {
        &*self.selector
    }
    fn side_effects(&self) -> Arc<Vec<Box<dyn SideEffect<MyQuery, MyCandidate>>>> {
        Arc::clone(&self.side_effects)
    }
    fn result_size(&self) -> usize {
        50
    }
}
```

### Step 4: Execute

```rust
let pipeline = MyPipeline::new();
let query = MyQuery { user_id: 123, num_results: 50, params };
let result = pipeline.execute(query).await;

println!("Selected {} candidates", result.selected_candidates.len());
```

## Error Handling

The framework provides graceful degradation:

- **Source failures**: Log error, continue with other sources
- **Hydrator failures**: Log error, continue with partial hydration
- **Filter failures**: Log error, skip filter
- **Scorer failures**: Return error (scoring is critical)

```rust
// Sources run in parallel, failures are logged
let candidates = self.fetch_candidates(&query).await;
// Even if some sources fail, you get candidates from successful ones
```

## Performance Optimization

### Parallel Execution

- **Sources**: All sources run concurrently
- **Hydrators**: All hydrators run concurrently
- **Filters**: Run sequentially (usually fast)
- **Scorers**: Run sequentially (may depend on each other)

### Batching

Hydrators and scorers should batch operations:

```rust
async fn hydrate(&self, query: Arc<Q>, candidates: Vec<C>) -> Vec<C> {
    // Don't do this (N RPCs):
    // for candidate in candidates {
    //     fetch_data(candidate.id).await;
    // }
    
    // Do this (1 batched RPC):
    let ids: Vec<_> = candidates.iter().map(|c| c.id).collect();
    let data = fetch_batch(ids).await;
    // ...
}
```

## Testing

### Unit Testing Components

```rust
#[tokio::test]
async fn test_age_filter() {
    let filter = AgeFilter { max_age_days: 7 };
    let candidates = vec![
        MyCandidate { id: 1, created_at: Utc::now() - Duration::days(1) },
        MyCandidate { id: 2, created_at: Utc::now() - Duration::days(10) },
    ];
    
    let query = Arc::new(MyQuery { user_id: 123, num_results: 50, params });
    let filtered = filter.filter(query, candidates).await;
    
    assert_eq!(filtered.len(), 1);
    assert_eq!(filtered[0].id, 1);
}
```

### Integration Testing Pipeline

```rust
#[tokio::test]
async fn test_pipeline() {
    let pipeline = MyPipeline::new();
    let query = MyQuery { user_id: 123, num_results: 10, params };
    
    let result = pipeline.execute(query).await;
    
    assert!(!result.selected_candidates.is_empty());
    assert!(result.selected_candidates.len() <= 10);
}
```

## See Also

- [Main README](../README.md) - Overall system architecture
- [Home Mixer README](../home-mixer/README.md) - Example pipeline using this framework
- [Phoenix README](../phoenix/README.md) - ML scoring
- [Thunder README](../thunder/README.md) - Candidate source

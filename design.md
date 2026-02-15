# Design Document: Review Intelligence Platform

## Overview

The Review Intelligence Platform is a cloud-native, AI-powered system that transforms noisy user-generated content into trustworthy intelligence. The platform processes reviews, ratings, and product listings through multiple analysis pipelines to detect manipulation, identify duplicates, compute credibility-weighted ratings, and generate actionable summaries.

The system is especially relevant in markets like India, where digital reviews strongly influence both online and offline commerce through marketplaces and map-based platforms.

The system prioritizes transparency and avoids review censorship by re-weighting influence instead of deleting user opinions, ensuring all voices are heard while credible feedback receives appropriate emphasis. By transforming reviews into transparent, evidence-weighted signals, the platform redefines reviews from opinion noise into actionable digital infrastructure.

The system is designed to be explainable-by-default, exposing transparency signals rather than acting as a black-box scoring engine. This ensures users, sellers, and platforms can understand and trust the credibility assessments.

The system is designed as an integratable service exposing REST APIs for e-commerce marketplaces, location-based platforms, and media review sites. It leverages AWS serverless architecture for cost-effectiveness and scalability, using managed AI services for NLP and LLM capabilities. This system is designed to be deployed as a non-disruptive augmentation layer, not a replacement.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    Client[Client Applications]
    API[API Gateway]
    
    subgraph "Processing Layer"
        ReviewAnalysis[Review Analysis Lambda]
        DupeDetection[Dupe Detection Lambda]
        PriceComparison[Price Comparison Lambda]
        SummaryGen[Summary Generation Lambda]
    end
    
    subgraph "AI Services"
        Comprehend[Amazon Comprehend]
        Bedrock[Amazon Bedrock]
        Embeddings[AWS Embedding Service]
    end
    
    subgraph "Data Layer"
        DynamoDB[(DynamoDB)]
        S3[(S3 Storage)]
        VectorDB[(Vector Store)]
    end
    
    Client --> API
    API --> ReviewAnalysis
    API --> DupeDetection
    API --> PriceComparison
    API --> SummaryGen
    
    ReviewAnalysis --> Comprehend
    ReviewAnalysis --> DynamoDB
    
    DupeDetection --> Embeddings
    DupeDetection --> VectorDB
    DupeDetection --> DynamoDB
    
    PriceComparison --> DynamoDB
    
    SummaryGen --> Bedrock
    SummaryGen --> DynamoDB
    
    ReviewAnalysis --> S3
    DupeDetection --> S3
```

### Architecture Principles

1. **Serverless-First**: Use AWS Lambda for compute to minimize operational overhead and cost
2. **Managed AI Services**: Leverage Amazon Comprehend, and Bedrock instead of self-hosted models
3. **Event-Driven**: Process reviews asynchronously where real-time response is not required
4. **API-Centric**: Expose all functionality through well-defined REST APIs
5. **Stateless Functions**: Lambda functions maintain no state between invocations
6. **Data Separation**: Separate hot data (DynamoDB) from cold data (S3) based on access patterns

## Components and Interfaces

### 1. API Gateway Layer

**Responsibility**: Route HTTP requests to appropriate Lambda functions, handle authentication, rate limiting, and request validation.

**Endpoints**:
- `POST /api/v1/reviews/analyze` - Submit review for credibility analysis
- `GET /api/v1/products/{productId}/rating` - Get weighted rating
- `POST /api/v1/products/detect-dupes` - Detect duplicate listings
- `GET /api/v1/products/compare` - Price-quality comparison
- `POST /api/v1/reviews/summarize` - Generate AI summary

**Interface**:
```python
# Request/Response schemas
class AnalyzeReviewRequest:
    review_text: str
    rating: float
    product_id: str
    reviewer_metadata: dict  # Optional: account_age, review_count, etc.

class AnalyzeReviewResponse:
    credibility_score: float  # 0.0 to 1.0
    credibility_flags: list[str]
    manipulation_indicators: dict
    rating_text_mismatch: bool
    mismatch_severity: float
```

### 2. Review Analysis Component

**Responsibility**: Analyze review text for credibility signals, detect manipulation patterns, and identify rating-text mismatches.

**Key Functions**:

```python
def analyze_review_credibility(review_text: str, rating: float, metadata: dict) -> CredibilityResult:
    """
    Analyzes a review and returns credibility assessment.
    
    Steps:
    1. Extract textual features using NLP
    2. Detect manipulation patterns
    3. Compute sentiment and compare with rating
    4. Calculate credibility score
    5. Generate explainable flags
    """
    pass

def detect_manipulation_patterns(review_text: str) -> ManipulationIndicators:
    """
    Identifies manipulation signals in review text.
    
    Patterns detected:
    - Excessive superlatives
    - Generic/template language
    - Incentivized review markers
    - Unnatural language patterns
    """
    pass

def detect_rating_text_mismatch(review_text: str, rating: float) -> MismatchResult:
    """
    Compares sentiment polarity with numerical rating.
    
    Returns:
    - mismatch_detected: bool
    - severity: float (0.0 to 1.0)
    - explanation: str
    """
    pass
```

**Integration with AWS Services**:
- Uses Amazon Comprehend for sentiment analysis, entity extraction, and key phrase detection
- Stores analysis results in DynamoDB with review_id as partition key
- Caches feature vectors in S3 for batch processing

### 3. Credibility Scoring Component

**Responsibility**: Compute credibility weights for reviews and calculate weighted ratings for products.

**Credibility Scoring Algorithm**:

```python
def compute_credibility_score(
    text_features: TextFeatures,
    behavioral_features: BehavioralFeatures,
    mismatch_result: MismatchResult
) -> float:
    """
    Computes credibility score as weighted combination of signals.
    
    Factors:
    - Evidence quality (0.4 weight): Specificity, detail level, verifiable claims
    - Behavioral credibility (0.3 weight): Account age, review diversity, frequency
    - Consistency (0.3 weight): Rating-text alignment, internal coherence
    
    Returns: Score between 0.0 (low credibility) and 1.0 (high credibility)
    """
    evidence_score = calculate_evidence_quality(text_features)
    behavioral_score = calculate_behavioral_credibility(behavioral_features)
    consistency_score = 1.0 - mismatch_result.severity
    
    credibility = (
        0.4 * evidence_score +
        0.3 * behavioral_score +
        0.3 * consistency_score
    )
    
    return max(0.0, min(1.0, credibility))

def calculate_weighted_rating(reviews: list[Review]) -> WeightedRating:
    """
    Computes weighted average rating where each review's influence
    is proportional to its credibility score.
    
    Formula: Σ(rating_i * credibility_i) / Σ(credibility_i)
    """
    if not reviews:
        return None
    
    weighted_sum = sum(r.rating * r.credibility_score for r in reviews)
    weight_sum = sum(r.credibility_score for r in reviews)
    
    weighted_avg = weighted_sum / weight_sum if weight_sum > 0 else 0.0
    raw_avg = sum(r.rating for r in reviews) / len(reviews)
    
    return WeightedRating(
        weighted_rating=weighted_avg,
        raw_rating=raw_avg,
        review_count=len(reviews),
        high_credibility_count=sum(1 for r in reviews if r.credibility_score >= 0.7)
    )
```

### 4. Duplicate Detection Component

**Responsibility**: Identify duplicate or counterfeit product listings using semantic similarity.

**Key Functions**:

```python
def generate_product_embedding(product: Product) -> np.ndarray:
    """
    Generates semantic embedding from product attributes.
    
    Combines:
    - Product title
    - Description
    - Category
    - Key attributes (brand, model, specifications)
    
    Uses: AWS-managed embedding service (e.g., Amazon Bedrock Titan Embeddings)
    """
    pass

def detect_duplicates(product_id: str, threshold: float = 0.85) -> list[DuplicateMatch]:
    """
    Finds potential duplicate listings for a given product.
    
    Steps:
    1. Generate embedding for target product
    2. Query vector store for similar embeddings
    3. Filter by similarity threshold
    4. Rank by confidence score
    
    Returns: List of potential duplicates with similarity scores
    """
    pass

def cluster_duplicate_products(product_ids: list[str]) -> list[DuplicateCluster]:
    """
    Groups products into duplicate clusters using hierarchical clustering.
    
    Returns: Clusters where each cluster contains products that are
    likely duplicates of each other
    """
    pass
```

**Vector Storage**:
- For MVP: Store embeddings in DynamoDB and compute cosine similarity in application layer
- Future optimization: Amazon OpenSearch Service with k-NN plugin for large-scale approximate nearest neighbor (ANN) search
- Stores embeddings with product_id as key
- Supports efficient similarity search for duplicate detection
- This is sufficient for hackathon-scale data volumes.

### 5. Price Comparison Component

**Responsibility**: Compare price and quality across similar products to identify best value options.

**Key Functions**:

```python
def find_similar_products(product_id: str, category: str) -> list[Product]:
    """
    Identifies products similar to the target product within the same category.
    
    Uses:
    - Category classification
    - Semantic similarity (from duplicate detection embeddings)
    - Attribute matching
    """
    pass

def normalize_price(price: float, unit: str, quantity: float) -> float:
    """
    Normalizes prices to a common unit for fair comparison.
    
    Examples:
    - $10 for 500ml → $20 per liter
    - $50 for pack of 5 → $10 per unit
    """
    pass

def compute_value_score(product: Product, weighted_rating: float) -> float:
    """
    Computes price-to-quality ratio.
    
    Formula: (weighted_rating / max_rating) / (normalized_price / max_price_in_category)
    
    Higher score = better value
    """
    pass

def compare_products(product_ids: list[str]) -> ComparisonResult:
    """
    Generates price-quality comparison across products.
    
    Returns:
    - Products ranked by value score
    - Price distribution statistics
    - Quality distribution statistics
    - Best value recommendations
    """
    pass
```

### 6. Summary Generation Component

**Responsibility**: Generate AI-powered summaries of credible reviews using LLMs.

**Key Functions**:

```python
def generate_review_summary(
    product_id: str,
    credibility_threshold: float = 0.6,
    max_reviews: int = 50
) -> SummaryResult:
    """
    Generates natural language summary of high-credibility reviews.
    
    Steps:
    1. Retrieve reviews above credibility threshold
    2. Extract key themes and sentiment patterns
    3. Construct prompt for LLM
    4. Generate summary using Amazon Bedrock
    5. Validate summary is grounded in source reviews
    
    Returns: Summary text with metadata
    """
    pass

def extract_review_themes(reviews: list[Review]) -> dict[str, list[str]]:
    """
    Extracts common themes from reviews.
    
    Categories:
    - Praise points (positive aspects frequently mentioned)
    - Complaints (negative aspects frequently mentioned)
    - Product characteristics (neutral descriptive themes)
    
    Uses: Amazon Comprehend for key phrase extraction and clustering
    """
    pass

def construct_summary_prompt(themes: dict, reviews: list[Review]) -> str:
    """
    Constructs prompt for LLM to generate summary.
    
    Prompt structure:
    - Context: Product and review count
    - Themes: Key praise, complaints, characteristics
    - Instructions: Generate factual, balanced summary
    - Constraints: Stay grounded in provided themes
    """
    pass
```

**LLM Integration**:
- Uses Amazon Bedrock with Claude or Titan models
- Implements prompt engineering for factual, grounded summaries
- Includes validation to prevent hallucination

## Data Models

### Review Model

```python
class Review:
    review_id: str  # UUID
    product_id: str
    reviewer_id: str
    rating: float  # 1.0 to 5.0
    review_text: str
    timestamp: datetime
    
    # Computed fields
    credibility_score: float
    credibility_flags: list[str]
    manipulation_indicators: dict
    sentiment_score: float
    rating_text_mismatch: bool
    mismatch_severity: float
    
    # Metadata
    reviewer_account_age_days: int
    reviewer_total_reviews: int
    verified_purchase: bool
```

### Product Model

```python
class Product:
    product_id: str
    title: str
    description: str
    category: str
    brand: str
    price: float
    price_unit: str
    quantity: float
    
    # Computed fields
    embedding: np.ndarray  # Semantic embedding
    weighted_rating: float
    raw_rating: float
    review_count: int
    high_credibility_review_count: int
    
    # Duplicate detection
    duplicate_cluster_id: str | None
    duplicate_confidence: float
```

### Duplicate Cluster Model

```python
class DuplicateCluster:
    cluster_id: str
    product_ids: list[str]
    representative_product_id: str  # Primary listing
    similarity_scores: dict[str, float]  # product_id -> similarity to representative
    aggregated_review_count: int
    aggregated_weighted_rating: float
```

### Credibility Result Model

```python
class CredibilityResult:
    review_id: str
    credibility_score: float
    evidence_quality_score: float
    behavioral_credibility_score: float
    consistency_score: float
    
    flags: list[str]  # e.g., ["low_detail", "generic_language"]
    manipulation_indicators: dict  # e.g., {"excessive_superlatives": 0.8}
    
    rating_text_mismatch: bool
    mismatch_severity: float
    mismatch_explanation: str
```

### Database Schema (DynamoDB)

**Reviews Table**:
- Partition Key: `review_id`
- GSI 1: `product_id` (partition), `timestamp` (sort) - for product review queries
- GSI 2: `reviewer_id` (partition), `timestamp` (sort) - for reviewer history

**Products Table**:
- Partition Key: `product_id`
- GSI 1: `category` (partition), `weighted_rating` (sort) - for category browsing
- GSI 2: `duplicate_cluster_id` (partition) - for duplicate grouping

**Embeddings Storage (S3)**:
- Path: `s3://bucket/embeddings/{product_id}.npy`
- Format: NumPy array serialized


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, I identified several areas of redundancy:

- **Requirements 1.4 and 2.1** both test that evidence-rich reviews receive higher credibility weights - these can be combined into a single comprehensive property
- **Requirements 2.2, 2.4, and 2.5** all relate to weighted rating calculation - these can be tested together as properties of the weighted rating function
- **Requirements 3.1 and 3.2** both relate to sentiment extraction and mismatch detection - these are sequential steps that can be tested as a pipeline
- **Requirements 7.1-7.5** are all about API endpoint existence - these are better tested as examples rather than separate properties
- **Requirements 8.1-8.5** are all about dashboard data APIs - these can be consolidated into properties about data format and completeness

### Core Properties

**Property 1: Feature Extraction Completeness**

*For any* review text submitted to the Review_Analyzer, the extracted features SHALL include sentiment score, specificity metrics, and evidence markers, with all values within valid ranges.

**Validates: Requirements 1.1, 3.1**

**Property 2: Manipulation Pattern Detection**

*For any* review text containing known manipulation patterns (excessive superlatives, generic template language, incentivized review markers), the Review_Analyzer SHALL detect and flag at least one manipulation indicator.

**Validates: Requirements 1.2**

**Property 3: Behavioral Credibility Scoring**

*For any* reviewer with behavioral metadata (account age, review count, review diversity), the Credibility_Scorer SHALL produce a behavioral credibility score between 0.0 and 1.0.

**Validates: Requirements 1.3**

**Property 4: Evidence Quality Correlation**

*For any* pair of reviews where one contains specific product details, usage context, and verifiable claims while the other contains only generic statements, the detailed review SHALL receive a higher credibility score.

**Validates: Requirements 1.4, 2.1**

**Property 5: Explainable Credibility Flags**

*For any* completed credibility analysis, the result SHALL include at least one credibility flag explaining the score, and all flags SHALL reference specific aspects of the review or reviewer behavior.

**Validates: Requirements 1.5**

**Property 6: Weighted Rating Formula Correctness**

*For any* set of reviews with credibility scores, the weighted rating SHALL equal Σ(rating_i × credibility_i) / Σ(credibility_i), and SHALL be mathematically bounded between the minimum and maximum rating values in the set.

**Validates: Requirements 2.2, 2.4**

**Property 7: Rating Response Completeness**

*For any* product with reviews, the rating API response SHALL contain both weighted_rating and raw_rating fields, with both values between the system's minimum and maximum rating bounds.

**Validates: Requirements 2.3**

**Property 8: Weighted Rating Recalculation**

*For any* product with reviews, if a review's credibility score changes, the recalculated weighted rating SHALL differ from the previous weighted rating (unless the changed review had zero weight in both calculations).

**Validates: Requirements 2.5**

**Property 9: Rating-Text Mismatch Detection**

*For any* review where the sentiment polarity (positive/negative) contradicts the rating value (high/low), the System SHALL flag a rating-text mismatch with severity score greater than 0.0.

**Validates: Requirements 3.2, 3.3**

**Property 10: Mismatch Explanation Presence**

*For any* review flagged with a rating-text mismatch, the API response SHALL include a non-empty explanation field describing the inconsistency.

**Validates: Requirements 3.4**

**Property 11: Mismatch Credibility Penalty**

*For any* pair of otherwise similar reviews where one has a significant rating-text mismatch (severity > 0.5) and the other does not, the mismatched review SHALL receive a lower credibility score.

**Validates: Requirements 3.5**

**Property 12: Embedding Generation**

*For any* product with title, description, and attributes, the Dupe_Detector SHALL generate a semantic embedding vector with consistent dimensionality matching the embedding model's output size.

**Validates: Requirements 4.1**

**Property 13: Similarity Score Bounds**

*For any* pair of products, the computed similarity score SHALL be between 0.0 (completely dissimilar) and 1.0 (identical), and identical input vectors SHALL yield similarity score of 1.0.

**Validates: Requirements 4.2**

**Property 14: Duplicate Threshold Logic**

*For any* pair of products with similarity score above the threshold, both products SHALL be flagged as potential duplicates; for any pair below the threshold, neither SHALL be flagged as duplicates of each other.

**Validates: Requirements 4.3**

**Property 15: Review Aggregation Consistency**

*For any* duplicate cluster, the aggregated review count SHALL equal the sum of review counts across all products in the cluster.

**Validates: Requirements 4.4**

**Property 16: Duplicate Confidence Reporting**

*For any* product flagged as a potential duplicate, the API response SHALL include a confidence score between 0.0 and 1.0 indicating the similarity to the representative product.

**Validates: Requirements 4.5**

**Property 17: Category Consistency in Comparison**

*For any* product, when finding similar products for comparison, all returned products SHALL belong to the same category as the target product.

**Validates: Requirements 5.1**

**Property 18: Price Normalization Correctness**

*For any* two products with the same base price but different units or quantities, the normalized prices SHALL correctly reflect the per-unit cost, enabling fair comparison.

**Validates: Requirements 5.2**

**Property 19: Value Score Computation**

*For any* product with price and weighted rating, the value score SHALL be computed as (weighted_rating / max_rating) / (normalized_price / max_price_in_category), producing a dimensionless ratio.

**Validates: Requirements 5.3**

**Property 20: Value-Based Ranking Order**

*For any* set of products in a comparison, the products SHALL be ranked in descending order by value score, with higher value scores appearing first.

**Validates: Requirements 5.4**

**Property 21: Comparison Update Propagation**

*For any* product in a comparison set, if its price or weighted rating changes, the updated comparison rankings SHALL reflect the new value score.

**Validates: Requirements 5.5**

**Property 22: High-Credibility Review Prioritization**

*For any* product with reviews spanning a range of credibility scores, when generating a summary with a credibility threshold, the average credibility score of selected reviews SHALL be higher than the average credibility score of all reviews.

**Validates: Requirements 6.1**

**Property 23: Theme Grounding in Source Reviews**

*For any* extracted theme (praise point, complaint, or characteristic), at least one source review SHALL contain text semantically related to that theme.

**Validates: Requirements 6.2**

**Property 24: Summary Metadata Completeness**

*For any* generated summary, the API response SHALL include the number of reviews analyzed and the credibility threshold applied, both as non-negative numbers.

**Validates: Requirements 6.4**

**Property 25: Summary Factual Grounding**

*For any* generated summary containing specific product claims or characteristics, those claims SHALL be verifiable in the source reviews used for summary generation.

**Validates: Requirements 6.5**

**Property 26: JSON Response Format**

*For any* successful API request, the response SHALL be valid JSON parseable by standard JSON parsers, and SHALL include an appropriate HTTP status code (200-299 range).

**Validates: Requirements 7.6**

**Property 27: Error Response Structure**

*For any* API request that results in an error, the response SHALL include a descriptive error message and an error code, both as non-empty strings, with HTTP status code in the 400-599 range.

**Validates: Requirements 7.7**

**Property 28: Dashboard Metrics Completeness**

*For any* dashboard aggregate metrics request, the response SHALL include percentage of high-credibility reviews and a list of common manipulation patterns, with the percentage between 0.0 and 100.0.

**Validates: Requirements 8.1**

**Property 29: Credibility Distribution Data**

*For any* product with reviews, the dashboard credibility distribution SHALL include counts or percentages for each credibility tier, and the sum of all counts SHALL equal the total review count.

**Validates: Requirements 8.2**

**Property 30: Time-Series Data Format**

*For any* time-series query for rating or credibility trends, the response SHALL include data points with timestamps in chronological order and corresponding metric values.

**Validates: Requirements 8.3**

**Property 31: Cluster Data Completeness**

*For any* duplicate cluster, the dashboard response SHALL include all product IDs in the cluster, similarity scores for each product, and aggregated review statistics.

**Validates: Requirements 8.4**

**Property 32: Comparison Data Format**

*For any* price-quality comparison request, the response SHALL include arrays of price values and quality values with matching indices, enabling chart rendering.

**Validates: Requirements 8.5**

**Property 33: Data Persistence Round-Trip**

*For any* review submitted to the system, storing the review and then retrieving it by review_id SHALL return a review object with matching review text, rating, and metadata.

**Validates: Requirements 9.1**

**Property 34: Timeout and Retry Behavior**

*For any* Lambda function processing request, if the operation exceeds the configured timeout, the function SHALL terminate gracefully and return an appropriate error response; if retry is configured, the operation SHALL be attempted up to the maximum retry count.

**Validates: Requirements 10.7**


## Error Handling

### Error Categories

**1. Input Validation Errors**
- Invalid review text (empty, too long, invalid characters)
- Invalid rating values (out of bounds)
- Missing required fields
- Malformed JSON in API requests

**Response**: HTTP 400 Bad Request with descriptive error message

**2. Resource Not Found Errors**
- Product ID does not exist
- Review ID does not exist
- Category not found

**Response**: HTTP 404 Not Found with resource identifier

**3. External Service Errors**
- Amazon Comprehend API failures
- Amazon Bedrock throttling or errors
- AWS embedding service unavailable
- DynamoDB throttling

**Response**: HTTP 503 Service Unavailable with retry-after header

**4. Processing Errors**
- Embedding generation failures
- Summary generation failures
- Credibility scoring errors

**Response**: HTTP 500 Internal Server Error with error tracking ID

**5. Rate Limiting**
- Too many requests from client
- API Gateway throttling

**Response**: HTTP 429 Too Many Requests with retry-after header

### Error Handling Patterns

```python
class APIError(Exception):
    def __init__(self, status_code: int, error_code: str, message: str):
        self.status_code = status_code
        self.error_code = error_code
        self.message = message

def handle_lambda_errors(func):
    """Decorator for Lambda function error handling"""
    def wrapper(event, context):
        try:
            return func(event, context)
        except ValidationError as e:
            return {
                'statusCode': 400,
                'body': json.dumps({
                    'error_code': 'VALIDATION_ERROR',
                    'message': str(e)
                })
            }
        except ResourceNotFoundError as e:
            return {
                'statusCode': 404,
                'body': json.dumps({
                    'error_code': 'RESOURCE_NOT_FOUND',
                    'message': str(e)
                })
            }
        except ExternalServiceError as e:
            return {
                'statusCode': 503,
                'body': json.dumps({
                    'error_code': 'SERVICE_UNAVAILABLE',
                    'message': 'External service temporarily unavailable',
                    'retry_after': 60
                })
            }
        except Exception as e:
            # Log error for debugging
            logger.error(f"Unexpected error: {str(e)}", exc_info=True)
            return {
                'statusCode': 500,
                'body': json.dumps({
                    'error_code': 'INTERNAL_ERROR',
                    'message': 'An unexpected error occurred',
                    'tracking_id': context.request_id
                })
            }
    return wrapper
```

### Retry and Timeout Configuration

**Lambda Function Timeouts**:
- Review analysis: 30 seconds
- Duplicate detection: 60 seconds (embedding generation can be slow)
- Summary generation: 90 seconds (LLM calls can be slow)
- Price comparison: 15 seconds

**Retry Configuration**:
- DynamoDB operations: 3 retries with exponential backoff
- AWS AI service calls: 2 retries with exponential backoff
- Lambda async invocations: 2 retries

**Circuit Breaker Pattern**:
- Implement circuit breaker for external AI services
- Open circuit after 5 consecutive failures
- Half-open state after 60 seconds
- Close circuit after 2 successful requests

## Testing Strategy

### Dual Testing Approach

The platform requires both unit tests and property-based tests for comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property-based tests**: Verify universal properties across all inputs

Unit tests are helpful for specific scenarios and integration points, but we should avoid writing too many - property-based tests handle covering lots of inputs. Unit tests should focus on:
- Specific examples demonstrating correct behavior
- Integration between components
- Edge cases and error conditions

Property tests should focus on:
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization

### Property-Based Testing Configuration

**Framework**: Use `hypothesis` for Python property-based testing

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `# Feature: review-intelligence-platform, Property {number}: {property_text}`

**Example Property Test**:

```python
from hypothesis import given, strategies as st
import pytest

# Feature: review-intelligence-platform, Property 4: Evidence Quality Correlation
@given(
    detailed_review=st.text(min_size=100, alphabet=st.characters(blacklist_categories=('Cs',))),
    generic_review=st.text(min_size=20, max_size=50, alphabet=st.characters(blacklist_categories=('Cs',)))
)
@pytest.mark.property_test
def test_evidence_quality_correlation(detailed_review, generic_review):
    """
    Property 4: For any pair of reviews where one contains specific details
    and the other contains only generic statements, the detailed review
    SHALL receive a higher credibility score.
    """
    # Add specific product details to detailed review
    detailed_with_evidence = f"{detailed_review} The product dimensions are 10x5x3 inches. I used it for 3 months."
    
    detailed_score = compute_credibility_score(detailed_with_evidence, {}, MismatchResult(False, 0.0))
    generic_score = compute_credibility_score(generic_review, {}, MismatchResult(False, 0.0))
    
    assert detailed_score > generic_score, \
        f"Detailed review score {detailed_score} should be higher than generic score {generic_score}"
```

### Unit Testing Strategy

**Test Coverage Areas**:

1. **Review Analysis Component**
   - Test sentiment extraction with known positive/negative reviews
   - Test manipulation pattern detection with synthetic fake reviews
   - Test edge cases: empty reviews, very long reviews, special characters

2. **Credibility Scoring Component**
   - Test weighted rating formula with known inputs
   - Test boundary conditions (all reviews have 0 credibility, all have 1.0)
   - Test recalculation logic

3. **Duplicate Detection Component**
   - Test embedding generation with sample products
   - Test similarity computation with identical and completely different products
   - Test clustering with known duplicate sets

4. **Price Comparison Component**
   - Test price normalization with various units
   - Test value score computation with known inputs
   - Test ranking logic

5. **Summary Generation Component**
   - Test theme extraction with sample reviews
   - Test prompt construction
   - Mock LLM responses to test summary validation

6. **API Integration**
   - Test all endpoints with valid requests
   - Test error handling with invalid requests
   - Test authentication and rate limiting

### Integration Testing

**Test Scenarios**:

1. **End-to-End Review Processing**
   - Submit review → Analyze credibility → Store in database → Retrieve weighted rating
   - Verify all components work together correctly

2. **Duplicate Detection Pipeline**
   - Add product → Generate embedding → Find duplicates → Aggregate reviews
   - Verify clustering and aggregation logic

3. **Summary Generation Pipeline**
   - Retrieve reviews → Filter by credibility → Extract themes → Generate summary
   - Verify LLM integration and response formatting

**Mocking Strategy**:
- Mock AWS AI services (Comprehend, Bedrock, embedding services) in unit tests
- Use LocalStack for integration tests with AWS services
- Use test DynamoDB tables for data persistence tests

### Performance Testing

**Load Testing**:
- Test API endpoints with concurrent requests (100 requests/second)
- Measure Lambda cold start times and warm execution times
- Test DynamoDB throughput with batch operations

**Benchmarks**:
- Review analysis: < 2 seconds per review
- Duplicate detection: < 5 seconds for 1000 products
- Summary generation: < 10 seconds for 50 reviews
- Weighted rating calculation: < 100ms for 1000 reviews

### Test Data Generation

**Synthetic Review Generation**:
- Use GPT-based generation for realistic review text
- Create reviews with varying credibility levels
- Generate reviews with known manipulation patterns
- Create rating-text mismatch examples

**Product Data**:
- Generate product listings with varying similarity levels
- Create duplicate product sets with known similarity scores
- Generate price data with different units and quantities

### Continuous Testing

**CI/CD Pipeline**:
1. Run unit tests on every commit
2. Run property-based tests on every pull request
3. Run integration tests before deployment
4. Run performance tests weekly

**Test Metrics**:
- Code coverage target: > 80%
- Property test iterations: 100 per test
- Integration test success rate: 100%
- Performance benchmark compliance: 95%


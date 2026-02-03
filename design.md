# Design Document: Tark Socratic Mentor

## Overview

Tark is an enterprise-grade AI-powered educational platform that implements the Socratic method for programming education. Unlike traditional coding assistants that provide direct solutions, Tark guides students through learning by asking strategic questions and refusing to give direct answers. The system is designed as a mobile-first, serverless application optimized for the Indian education ecosystem, with cultural context awareness and vernacular language support.

The platform employs a "Logic Generator" approach rather than a "Code Generator" approach, optimizing for learning retention and genuine skill development rather than completion speed. This anti-copilot philosophy ensures students build robust mental models and problem-solving capabilities.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[React.js Web App]
        B[React Native Mobile App]
        C[AWS Amplify Hosting]
    end
    
    subgraph "API Gateway"
        D[AWS API Gateway]
    end
    
    subgraph "Compute Layer"
        E[AWS Lambda Functions]
        F[FastAPI + Mangum]
    end
    
    subgraph "AI Services"
        G[Amazon Bedrock]
        H[Claude 3.5 Sonnet]
    end
    
    subgraph "Data Layer"
        I[Amazon DynamoDB]
        J[AWS Cognito]
    end
    
    subgraph "Monitoring"
        K[CloudWatch]
        L[X-Ray Tracing]
    end
    
    A --> C
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    F --> I
    F --> J
    E --> K
    E --> L
```

### Serverless Architecture Benefits

The serverless architecture provides several key advantages for the Indian education market:

1. **Cost Efficiency**: Pay-per-use model scales from 0 to 10,000+ concurrent users without fixed infrastructure costs
2. **Auto-scaling**: Handles traffic spikes during exam periods and study sessions automatically  
3. **Low Latency**: Edge locations reduce response times for both web and mobile users across India
4. **Maintenance-Free**: No server management overhead, allowing focus on educational features
5. **Cross-Platform Support**: Single backend API serves both web and mobile applications efficiently

## Components and Interfaces

### Core Components

#### 1. Socratic Debugger Engine

The heart of the system that analyzes student code and generates guiding questions.

**Key Responsibilities:**
- Parse and analyze student code submissions
- Identify logical errors, syntax issues, and conceptual gaps
- Generate contextually appropriate Socratic questions
- Maintain conversation flow and learning progression
- Integrate with AI model for natural language generation

**Interface:**
```python
class SocraticDebugger:
    async def analyze_code(self, code: str, language: str, context: StudentContext) -> AnalysisResult
    async def generate_question(self, analysis: AnalysisResult, conversation_history: List[Message]) -> SocraticQuestion
    async def evaluate_response(self, student_response: str, expected_concepts: List[str]) -> EvaluationResult
    async def determine_next_step(self, evaluation: EvaluationResult) -> NextAction
```

#### 2. Guru Persona Manager

Manages the AI personality and cultural context adaptation.

**Key Responsibilities:**
- Maintain consistent supportive and patient AI personality
- Adapt language style based on user preferences (Hinglish/English)
- Generate culturally relevant analogies and examples
- Ensure appropriate tone and encouragement levels

**Interface:**
```python
class GuruPersona:
    async def adapt_response(self, base_response: str, student_profile: StudentProfile) -> str
    async def generate_analogy(self, concept: str, cultural_context: str) -> Analogy
    async def adjust_tone(self, message: str, student_emotion: EmotionState) -> str
```

#### 3. Active Recall Engine

Tracks learning patterns and adapts questioning strategies.

**Key Responsibilities:**
- Monitor student learning progress and weak spots
- Identify recurring conceptual difficulties
- Adapt questioning strategies based on learning patterns
- Generate personalized review sessions

**Interface:**
```python
class ActiveRecallEngine:
    async def track_concept_mastery(self, student_id: str, concept: str, performance: float) -> None
    async def identify_weak_spots(self, student_id: str) -> List[WeakSpot]
    async def generate_review_questions(self, weak_spots: List[WeakSpot]) -> List[ReviewQuestion]
    async def adapt_difficulty(self, student_performance: PerformanceMetrics) -> DifficultyLevel
```

#### 4. Study Session Manager

Handles session lifecycle and data persistence.

**Key Responsibilities:**
- Create and manage study sessions
- Save conversation history and progress
- Generate exportable study materials
- Handle session recovery and synchronization

**Interface:**
```python
class StudySessionManager:
    async def create_session(self, student_id: str, topic: str) -> StudySession
    async def save_interaction(self, session_id: str, interaction: Interaction) -> None
    async def export_session(self, session_id: str, format: ExportFormat) -> ExportResult
    async def get_session_history(self, student_id: str) -> List[StudySession]
```

### API Design

#### RESTful Endpoints

**Authentication Endpoints:**
```
POST /auth/register - Register new student
POST /auth/login - Student login
POST /auth/refresh - Refresh authentication token
DELETE /auth/logout - Logout student
```

**Study Session Endpoints:**
```
POST /sessions - Create new study session
GET /sessions/{session_id} - Get session details
PUT /sessions/{session_id} - Update session
DELETE /sessions/{session_id} - Delete session
GET /students/{student_id}/sessions - Get student's sessions
```

**Socratic Interaction Endpoints:**
```
POST /sessions/{session_id}/submit-code - Submit code for analysis
POST /sessions/{session_id}/respond - Submit response to Socratic question
GET /sessions/{session_id}/conversation - Get conversation history
POST /sessions/{session_id}/hint - Request minimal hint
```

**Profile and Analytics Endpoints:**
```
GET /students/{student_id}/profile - Get student profile
PUT /students/{student_id}/profile - Update profile
GET /students/{student_id}/analytics - Get learning analytics
POST /sessions/{session_id}/export - Export session as PDF
```

**Enterprise Endpoints:**
```
GET /admin/analytics - Get institutional analytics
GET /admin/students - Get student list for institution
POST /admin/bulk-import - Bulk import students
```

#### Request/Response Formats

**Code Submission Request:**
```json
{
  "code": "def fibonacci(n):\n    if n <= 1:\n        return n\n    return fibonacci(n-1) + fibonacci(n-2)",
  "language": "python",
  "problem_context": "Implement fibonacci sequence",
  "student_question": "Why is this so slow?"
}
```

**Socratic Response:**
```json
{
  "question": "आपको क्या लगता है, यह function कितनी बार same values को calculate कर रहा है? (What do you think, how many times is this function calculating the same values?)",
  "question_type": "leading",
  "concepts_targeted": ["recursion", "memoization", "time_complexity"],
  "cultural_context": "hinglish",
  "analogy": {
    "concept": "recursive_calls",
    "indian_analogy": "यह ऐसे है जैसे आप हर बार चाय बनाने के लिए पानी उबालते हैं, बजाय एक बार उबाल कर रखने के"
  }
}
```

## Data Models

### Core Data Structures

#### Student Profile
```python
@dataclass
class StudentProfile:
    student_id: str
    email: str
    name: str
    institution_id: Optional[str]
    language_preference: LanguagePreference
    learning_style: LearningStyle
    concept_mastery: Dict[str, float]  # concept -> mastery_level (0-1)
    weak_spots: List[WeakSpot]
    created_at: datetime
    last_active: datetime
```

#### Study Session
```python
@dataclass
class StudySession:
    session_id: str
    student_id: str
    topic: str
    status: SessionStatus
    conversation_history: List[Interaction]
    concepts_covered: List[str]
    learning_objectives: List[str]
    session_summary: Optional[str]
    created_at: datetime
    updated_at: datetime
    duration_minutes: int
```

#### Socratic Interaction
```python
@dataclass
class Interaction:
    interaction_id: str
    session_id: str
    timestamp: datetime
    interaction_type: InteractionType  # CODE_SUBMISSION, QUESTION, RESPONSE, HINT
    student_input: str
    ai_response: SocraticResponse
    concepts_addressed: List[str]
    student_understanding_level: float
```

#### Socratic Response
```python
@dataclass
class SocraticResponse:
    question: str
    question_type: QuestionType  # LEADING, CLARIFYING, ASSUMPTION_CHALLENGING
    language: LanguagePreference
    cultural_analogy: Optional[Analogy]
    concepts_targeted: List[str]
    difficulty_level: DifficultyLevel
    expected_insights: List[str]
```

### Database Schema (DynamoDB)

**Table: Students**
- Partition Key: student_id
- Attributes: profile data, preferences, learning analytics

**Table: StudySessions**  
- Partition Key: student_id
- Sort Key: session_id
- GSI: session_id (for direct session access)
- Attributes: session metadata, conversation history

**Table: ConceptMastery**
- Partition Key: student_id
- Sort Key: concept_name
- Attributes: mastery_level, last_practiced, practice_count

**Table: InstitutionData**
- Partition Key: institution_id
- Attributes: institution details, admin users, analytics aggregates

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis, I've identified several redundant properties that can be consolidated:

**Property Reflection:**
- Properties 1.1 and 1.2 both test the core "no direct answers" behavior and can be combined
- Properties 2.1, 2.3, and 2.5 all test language consistency and can be consolidated  
- Properties 5.1 and 5.5 both test data persistence and can be combined
- Properties 8.1 and 8.3 both test AI integration consistency and can be merged
- Properties 10.1 and 10.2 both test API consistency and can be combined

### Core Socratic Behavior Properties

**Property 1: Anti-Copilot Response Pattern**
*For any* student query requesting direct solutions or code fixes, the Socratic_Debugger should refuse direct answers and respond with guiding questions that lead toward the solution
**Validates: Requirements 1.1, 1.2**

**Property 2: Conversation Flow Progression**  
*For any* partial student response to guiding questions, the Socratic_Debugger should build upon the response with appropriate follow-up questions that advance learning
**Validates: Requirements 1.3, 1.4**

**Property 3: Adaptive Hint Provision**
*For any* student who appears stuck after multiple question cycles, the system should provide minimal hints while maintaining the Socratic questioning approach
**Validates: Requirements 1.5**

### Cultural and Language Properties

**Property 4: Language Consistency and Adaptation**
*For any* study session with language preferences set, all system responses should maintain consistent linguistic style (Hinglish/English) and appropriately mirror student language usage
**Validates: Requirements 2.1, 2.3, 2.5**

**Property 5: Cultural Context Integration**
*For any* technical concept explanation or example generation, the system should incorporate Indian cultural references, names, and scenarios rather than Western references
**Validates: Requirements 2.2, 2.4**

### Learning Analytics Properties

**Property 6: Adaptive Learning Pattern Recognition**
*For any* student with repeated struggles on the same concept, the Active_Recall_Engine should identify the pattern and adjust questioning strategies accordingly
**Validates: Requirements 3.1, 3.5**

**Property 7: Learning Progress Tracking**
*For any* learning progress made during sessions, the system should update concept mastery levels in the Student_Profile and incorporate weak spots into future sessions
**Validates: Requirements 3.2, 3.3, 3.4**

### Performance and Reliability Properties

**Property 8: UI Responsiveness**
*For any* user interface interaction on web or mobile platforms, the system should provide feedback within 500ms and format content appropriately for the respective platform (mobile screens or desktop browsers)
**Validates: Requirements 4.2, 4.3**

**Property 9: Network Resilience**
*For any* network connectivity issues, the system should gracefully handle connection problems and provide appropriate offline capabilities
**Validates: Requirements 4.4**

### Data Management Properties

**Property 10: Session Data Persistence**
*For any* study session in progress, the system should automatically save conversation data and maintain data integrity without loss of learning progress
**Validates: Requirements 5.1, 5.5**

**Property 11: Export Completeness**
*For any* session export request, the generated PDF should contain the complete learning dialogue with key concepts, questions, and insights in organized format
**Validates: Requirements 5.2, 5.3**

**Property 12: Session History Management**
*For any* student accessing previous sessions, the system should display chronologically ordered, searchable session history
**Validates: Requirements 5.4**

### Authentication and Security Properties

**Property 13: Secure Profile Management**
*For any* user registration or profile update, the system should create secure profiles with encrypted sensitive data and apply changes across all active sessions
**Validates: Requirements 6.1, 6.3, 6.4**

**Property 14: Cross-Device Synchronization**
*For any* user logging in from different devices, the system should synchronize learning progress and session history consistently
**Validates: Requirements 6.2**

**Property 15: Authentication Error Handling**
*For any* authentication failure, the system should provide clear error messages and appropriate recovery options
**Validates: Requirements 6.5**

### Enterprise and Scalability Properties

**Property 16: Enterprise Dashboard Functionality**
*For any* administrator accessing the Enterprise_Dashboard, the system should display aggregated learning analytics and support bulk user management operations
**Validates: Requirements 7.2, 7.4**

**Property 17: Analytics Export Capability**
*For any* analytics report generation request, the Enterprise_Dashboard should export learning data in standard formats suitable for institutional review
**Validates: Requirements 7.5**

### AI Integration Properties

**Property 18: AI Service Integration and Consistency**
*For any* student query processed through Amazon Bedrock, the system should maintain consistent Socratic persona and questioning style while implementing proper error handling
**Validates: Requirements 8.1, 8.2, 8.3**

**Property 19: AI Response Quality Control**
*For any* AI-generated response, the system should validate response quality and appropriateness before delivery, and implement rate limiting when approaching API limits
**Validates: Requirements 8.4, 8.5**

### Database and API Properties

**Property 20: Data Storage Consistency**
*For any* data write operation to DynamoDB, the system should ensure consistency and durability across all database operations
**Validates: Requirements 9.1, 9.3**

**Property 21: Backup and Recovery Reliability**
*For any* data backup requirement, the system should provide automated backup mechanisms and reliable recovery capabilities
**Validates: Requirements 9.5**

**Property 22: API Consistency and Validation**
*For any* API endpoint call, the system should provide RESTful interfaces with consistent response formats, proper input validation, and appropriate HTTP status codes
**Validates: Requirements 10.1, 10.2**

**Property 23: Error Response Structure**
*For any* error condition, the system should return structured error responses with helpful debugging information
**Validates: Requirements 10.4**

## Error Handling

### Error Categories and Strategies

#### 1. AI Service Errors
- **Bedrock API Failures**: Implement exponential backoff with circuit breaker pattern
- **Rate Limiting**: Queue requests and implement graceful degradation
- **Response Quality Issues**: Validate AI responses and provide fallback questions

#### 2. Network and Connectivity Errors  
- **Mobile Network Issues**: Implement offline-first architecture with local caching
- **API Gateway Timeouts**: Set appropriate timeout values and retry logic
- **Cross-Device Sync Failures**: Implement conflict resolution and eventual consistency

#### 3. Data Persistence Errors
- **DynamoDB Failures**: Implement retry logic with exponential backoff
- **Data Corruption**: Validate data integrity on read/write operations
- **Session Loss**: Auto-save conversation state every 30 seconds

#### 4. Authentication and Authorization Errors
- **Cognito Service Issues**: Provide clear error messages and recovery paths
- **Token Expiration**: Implement automatic token refresh
- **Permission Denied**: Graceful degradation with appropriate user messaging

#### 5. Cultural and Language Processing Errors
- **Language Detection Failures**: Default to English with option to manually switch
- **Analogy Generation Issues**: Fallback to generic examples when cultural context fails
- **Translation Errors**: Maintain original text with error indicators

### Error Recovery Patterns

```python
class ErrorRecoveryManager:
    async def handle_ai_service_error(self, error: AIServiceError) -> RecoveryAction:
        if error.type == "rate_limit":
            return await self.queue_request_with_backoff(error.request)
        elif error.type == "service_unavailable":
            return await self.use_fallback_questions(error.context)
        else:
            return await self.log_and_notify_admin(error)
    
    async def handle_data_error(self, error: DataError) -> RecoveryAction:
        if error.type == "write_failure":
            return await self.retry_with_exponential_backoff(error.operation)
        elif error.type == "corruption":
            return await self.restore_from_backup(error.data_id)
        else:
            return await self.escalate_to_admin(error)
```

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Authentication flows with valid/invalid credentials
- Cultural analogy generation for specific concepts
- Error handling for specific failure scenarios
- Mobile UI rendering on different screen sizes

**Property Tests**: Verify universal properties across all inputs using property-based testing
- Minimum 100 iterations per property test to ensure statistical confidence
- Each property test references its corresponding design document property
- Comprehensive input coverage through randomization

### Property-Based Testing Configuration

**Testing Library**: Use `hypothesis` for Python property-based testing
**Test Configuration**: 
- Minimum 100 iterations per property test
- Custom generators for educational content, code samples, and student profiles
- Shrinking enabled to find minimal failing examples

**Test Tagging Format**:
```python
@given(student_query=student_queries(), session_context=session_contexts())
def test_anti_copilot_response_pattern(student_query, session_context):
    """
    Feature: tark-socratic-mentor, Property 1: Anti-Copilot Response Pattern
    For any student query requesting direct solutions, system should respond with questions
    """
    response = socratic_debugger.process_query(student_query, session_context)
    assert not contains_direct_solution(response)
    assert contains_guiding_questions(response)
    assert maintains_socratic_approach(response)
```

### Test Categories

#### 1. Socratic Behavior Tests
- **Property Tests**: Verify anti-copilot behavior across all query types
- **Unit Tests**: Test specific conversation flows and edge cases

#### 2. Cultural Context Tests  
- **Property Tests**: Verify consistent cultural adaptation across all content
- **Unit Tests**: Test specific analogies and language patterns

#### 3. Performance Tests
- **Unit Tests**: Verify response times for specific operations on both web and mobile platforms
- **Load Tests**: Validate scalability under concurrent user loads across platforms

#### 4. Integration Tests
- **Unit Tests**: Test AWS service integrations (Bedrock, DynamoDB, Cognito)
- **End-to-End Tests**: Verify complete user journeys

#### 5. Security Tests
- **Unit Tests**: Test authentication, authorization, and data encryption
- **Property Tests**: Verify data privacy across all user operations

### Testing Infrastructure

```python
# Custom generators for property-based testing
@composite
def student_profiles(draw):
    return StudentProfile(
        student_id=draw(text(min_size=1)),
        language_preference=draw(sampled_from(LanguagePreference)),
        concept_mastery=draw(dictionaries(
            keys=sampled_from(PROGRAMMING_CONCEPTS),
            values=floats(min_value=0.0, max_value=1.0)
        ))
    )

@composite  
def code_submissions(draw):
    return CodeSubmission(
        code=draw(text(min_size=10)),
        language=draw(sampled_from(['python', 'javascript', 'java'])),
        has_errors=draw(booleans()),
        error_types=draw(lists(sampled_from(ERROR_TYPES)))
    )
```

This comprehensive testing strategy ensures that the Tark platform maintains its core educational philosophy while providing reliable, scalable service to students across India.
# Design Document: IRA - Pan-India Multimodal Vernacular Oral-Tutor

## Overview

IRA (Intelligent Rural Assistant) is a serverless, event-driven AI tutoring system built entirely on AWS infrastructure. The architecture follows a microservices pattern with Lambda functions orchestrating interactions between Amazon Bedrock (multimodal AI), Amazon Transcribe (speech-to-text), Amazon Polly (text-to-speech), and Amazon Bedrock Knowledge Bases (curriculum grounding). The system integrates with WhatsApp Business API as the primary user interface, ensuring zero-friction access for rural students.

The design prioritizes:
- **Voice-first interaction**: Minimal text input requirements
- **Curriculum fidelity**: RAG-based grounding prevents hallucination
- **Cultural adaptation**: Hyper-local analogies and vernacular support
- **Cost efficiency**: Serverless architecture with zero idle costs
- **Low-latency**: Sub-3 second response times on 3G networks
- **Privacy compliance**: DPDP Act adherence with India-region data residency

## Architecture

### High-Level Architecture Diagram

```mermaid
graph TB
    subgraph "User Layer"
        WA[WhatsApp Client]
    end
    
    subgraph "Edge Layer - Meta Cloud"
        WAPI[WhatsApp Business API]
    end
    
    subgraph "AWS India Region - Orchestration"
        APIGW[API Gateway]
        WHL[Webhook Lambda]
        SQS[SQS Queue]
        OL[Orchestrator Lambda]
        SM[Step Functions]
    end
    
    subgraph "AWS - AI Services"
        BR[Amazon Bedrock<br/>Claude 3.5 Sonnet]
        KB[Bedrock Knowledge Base<br/>Vector OpenSearch]
        TR[Amazon Transcribe<br/>Multi-language ASR]
        PL[Amazon Polly<br/>Neural TTS]
    end
    
    subgraph "AWS - Storage"
        S3[S3 Bucket<br/>Images & Audio]
        DDB[DynamoDB<br/>Student Profiles]
        CACHE[ElastiCache Redis<br/>Response Cache]
    end
    
    subgraph "AWS - Monitoring"
        CW[CloudWatch Logs]
        XR[X-Ray Tracing]
    end
    
    WA -->|Voice/Image| WAPI
    WAPI -->|Webhook| APIGW
    APIGW --> WHL
    WHL --> SQS
    SQS --> OL
    OL --> SM
    
    SM -->|Transcribe Audio| TR
    SM -->|Analyze Image| BR
    SM -->|Query Curriculum| KB
    SM -->|Generate Response| BR
    SM -->|Synthesize Speech| PL
    
    SM -->|Store/Retrieve| S3
    SM -->|Profile Data| DDB
    SM -->|Check Cache| CACHE
    
    SM --> CW
    SM --> XR
    
    SM -->|Send Response| WAPI
    WAPI -->|Deliver| WA
```

### Event Flow Architecture

The system operates as an event-driven pipeline:

1. **Ingestion**: WhatsApp webhook triggers API Gateway → Webhook Lambda
2. **Queueing**: Message placed in SQS for decoupling and retry resilience
3. **Orchestration**: Orchestrator Lambda invokes Step Functions state machine
4. **Processing**: State machine coordinates AI service calls based on message type
5. **Response**: Synthesized audio/text sent back via WhatsApp API

### Deployment Architecture

- **Primary Region**: AWS ap-south-1 (Mumbai)
- **Secondary Region**: AWS ap-south-2 (Hyderabad) for failover
- **Multi-AZ**: Lambda functions and DynamoDB replicated across availability zones
- **Edge Caching**: CloudFront for static assets (future web dashboard)

## Components and Interfaces

### 1. WhatsApp Integration Layer

**Component**: `WhatsAppWebhookHandler`

**Responsibilities**:
- Receive incoming messages from WhatsApp Business API
- Validate webhook signatures for security
- Parse message types (text, voice, image)
- Acknowledge receipt to WhatsApp within 20 seconds
- Send responses back to WhatsApp

**Interface**:
```python
class WhatsAppWebhookHandler:
    def handle_webhook(event: APIGatewayEvent) -> Response:
        """
        Process incoming WhatsApp webhook
        Returns: 200 OK acknowledgment
        """
        
    def validate_signature(payload: str, signature: str) -> bool:
        """
        Verify webhook authenticity using Meta's signature
        """
        
    def parse_message(webhook_payload: dict) -> Message:
        """
        Extract message content, type, sender info
        Returns: Message object with type, content, metadata
        """
        
    def send_message(phone_number: str, content: str, message_type: str) -> bool:
        """
        Send text or audio response via WhatsApp API
        """
```

**AWS Services Used**:
- API Gateway (REST API with webhook endpoint)
- Lambda (Python 3.11 runtime)
- Secrets Manager (WhatsApp API credentials)

### 2. Message Orchestrator

**Component**: `MessageOrchestrator`

**Responsibilities**:
- Route messages to appropriate processing pipeline
- Manage conversation state and context
- Coordinate between AI services
- Implement retry logic and error handling
- Track processing latency

**Interface**:
```python
class MessageOrchestrator:
    def orchestrate(message: Message, student_id: str) -> Response:
        """
        Main orchestration logic
        Returns: Processed response ready for delivery
        """
        
    def get_conversation_context(student_id: str) -> ConversationContext:
        """
        Retrieve recent conversation history from DynamoDB
        """
        
    def update_context(student_id: str, message: Message, response: Response):
        """
        Store conversation turn in DynamoDB
        """
        
    def route_message(message: Message) -> ProcessingPipeline:
        """
        Determine processing path based on message type
        Returns: IMAGE_ANALYSIS | VOICE_QUERY | TEXT_QUERY
        """
```

**State Machine Design** (AWS Step Functions):
```json
{
  "StartAt": "CheckMessageType",
  "States": {
    "CheckMessageType": {
      "Type": "Choice",
      "Choices": [
        {"Variable": "$.messageType", "StringEquals": "voice", "Next": "TranscribeAudio"},
        {"Variable": "$.messageType", "StringEquals": "image", "Next": "AnalyzeImage"},
        {"Variable": "$.messageType", "StringEquals": "text", "Next": "DetectLanguage"}
      ]
    },
    "TranscribeAudio": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:TranscribeFunction",
      "Next": "DetectLanguage"
    },
    "AnalyzeImage": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ImageAnalysisFunction",
      "Next": "StoreTextbookContent"
    },
    "DetectLanguage": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:LanguageDetectionFunction",
      "Next": "QueryKnowledgeBase"
    },
    "QueryKnowledgeBase": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:RAGQueryFunction",
      "Next": "GenerateSocraticResponse"
    },
    "GenerateSocraticResponse": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ResponseGenerationFunction",
      "Next": "SynthesizeSpeech"
    },
    "SynthesizeSpeech": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:TTSFunction",
      "Next": "SendResponse"
    },
    "SendResponse": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:WhatsAppSenderFunction",
      "End": true
    }
  }
}
```

### 3. Multimodal Textbook Analyzer

**Component**: `TextbookAnalyzer`

**Responsibilities**:
- Process textbook page images using Amazon Bedrock
- Extract text, diagrams, equations, tables
- Generate structured representation of page content
- Store analyzed content in S3 with metadata

**Interface**:
```python
class TextbookAnalyzer:
    def analyze_page(image_bytes: bytes, student_id: str) -> TextbookPage:
        """
        Analyze textbook page using Claude 3.5 Sonnet vision
        Returns: Structured page content with text, diagrams, equations
        """
        
    def extract_text(image_bytes: bytes) -> str:
        """
        OCR text extraction with high accuracy
        """
        
    def identify_diagrams(image_bytes: bytes) -> List[Diagram]:
        """
        Detect and describe visual elements
        """
        
    def parse_equations(image_bytes: bytes) -> List[Equation]:
        """
        Extract mathematical notation in LaTeX format
        """
        
    def store_analysis(page: TextbookPage, student_id: str) -> str:
        """
        Save to S3 and return reference ID
        """
```

**Bedrock Prompt Template**:
```
You are analyzing a textbook page for an Indian student. Extract:
1. All text content (preserve formatting)
2. Diagrams and visual elements (describe in detail)
3. Mathematical equations (convert to LaTeX)
4. Tables and structured data (preserve relationships)
5. Subject and topic identification

Image: {base64_image}

Return structured JSON with sections: text, diagrams, equations, tables, metadata.
```

### 4. Vernacular Language Engine

**Component**: `VernacularEngine`

**Responsibilities**:
- Detect spoken language from audio transcription
- Maintain language consistency within sessions
- Adapt to regional dialects
- Translate technical terms appropriately

**Interface**:
```python
class VernacularEngine:
    def detect_language(text: str, audio_metadata: dict) -> Language:
        """
        Identify language from transcribed text and audio features
        Returns: Language code (hi-IN, bn-IN, te-IN, etc.)
        """
        
    def adapt_to_dialect(text: str, language: Language) -> Dialect:
        """
        Detect regional variations (Bhojpuri, Hinglish, etc.)
        """
        
    def get_voice_model(language: Language, dialect: Dialect) -> str:
        """
        Select appropriate Polly voice (Aditi for Hindi, Kajal for Bengali, etc.)
        """
        
    def translate_technical_term(term: str, source_lang: str, target_lang: str) -> str:
        """
        Translate curriculum-specific terminology
        """
```

**Language Support Matrix**:
| Language | Transcribe Support | Polly Voice | Dialect Variants |
|----------|-------------------|-------------|------------------|
| Hindi | ✓ | Aditi (Neural) | Bhojpuri, Hinglish |
| Bengali | ✓ | Kajal (Neural) | Sylheti |
| Telugu | ✓ | Standard | Coastal, Rayalaseema |
| Tamil | ✓ | Standard | - |
| Marathi | ✓ | Standard | - |
| Gujarati | ✓ | Standard | - |
| Kannada | ✓ | Standard | - |
| Malayalam | ✓ | Standard | - |
| Punjabi | ✓ | Standard | - |
| Odia | ✓ | Standard | - |
| Assamese | ✓ | Standard | - |
| Urdu | ✓ | Standard | - |

*Note: For languages without native Polly support, we use Bedrock to generate phonetic transcriptions for closest available voice.*

### 5. Socratic Response Generator

**Component**: `SocraticTutor`

**Responsibilities**:
- Generate leading questions instead of direct answers
- Create hyper-local analogies based on rural context
- Maintain encouraging "big brother/sister" tone
- Build concept maps for complex topics
- Ensure curriculum alignment via RAG

**Interface**:
```python
class SocraticTutor:
    def generate_response(
        query: str,
        curriculum_context: List[str],
        conversation_history: List[Turn],
        language: Language
    ) -> TutorResponse:
        """
        Generate Socratic response with leading questions
        """
        
    def create_analogy(concept: str, language: Language) -> Analogy:
        """
        Generate hyper-local village analogy
        Example: Centrifugal force → Dahi churner
        """
        
    def build_concept_map(topic: str, curriculum_refs: List[str]) -> ConceptMap:
        """
        Create visual representation of related concepts
        """
        
    def assess_understanding(student_response: str, expected_concept: str) -> float:
        """
        Evaluate student comprehension (0.0 to 1.0)
        """
```

**Bedrock Prompt Template for Socratic Response**:
```
You are IRA, a caring older sibling helping a rural Indian student learn. 

Context:
- Student question: {query}
- Language: {language}
- Curriculum reference: {curriculum_context}
- Previous conversation: {history}

Guidelines:
1. NEVER give direct answers
2. Ask leading questions that guide thinking
3. Use village/family analogies (Dahi churner, bicycle, farming, etc.)
4. Be warm and encouraging like a big brother/sister
5. Use culturally appropriate encouragement ({language_specific_phrases})
6. If student is stuck, break down into smaller questions
7. Celebrate progress with enthusiasm

Generate response in {language}.
```

### 6. Knowledge Base and RAG System

**Component**: `CurriculumRAG`

**Responsibilities**:
- Query Amazon Bedrock Knowledge Base for curriculum content
- Implement semantic search over NCERT/State Board textbooks
- Retrieve relevant passages with citations
- Prevent hallucination by grounding responses

**Interface**:
```python
class CurriculumRAG:
    def query_curriculum(
        query: str,
        subject: str,
        grade_level: int,
        language: str
    ) -> List[CurriculumChunk]:
        """
        Semantic search over curriculum knowledge base
        Returns: Top-k relevant passages with metadata
        """
        
    def get_textbook_reference(chunk_id: str) -> TextbookReference:
        """
        Retrieve citation (book, chapter, page number)
        """
        
    def verify_factual_accuracy(response: str, sources: List[CurriculumChunk]) -> bool:
        """
        Check if response is grounded in retrieved sources
        """
```

**Knowledge Base Structure**:
- **Data Source**: NCERT textbooks (PDF) for classes 6-12, all subjects
- **Chunking Strategy**: Semantic chunking by topic/section (avg 500 tokens)
- **Embedding Model**: Amazon Titan Embeddings G1 - Text
- **Vector Store**: Amazon OpenSearch Serverless
- **Metadata**: Subject, grade, chapter, page, language, topic tags

**Ingestion Pipeline**:
1. PDF → Text extraction (Textract)
2. Text → Semantic chunking (LangChain)
3. Chunks → Embeddings (Titan)
4. Embeddings → OpenSearch indexing
5. Metadata → DynamoDB for fast lookup

### 7. Voice Processing Pipeline

**Component**: `VoiceProcessor`

**Responsibilities**:
- Transcribe incoming voice messages (Transcribe)
- Synthesize response audio (Polly)
- Handle audio format conversion
- Implement adaptive bitrate encoding
- Compress audio for low-bandwidth delivery

**Interface**:
```python
class VoiceProcessor:
    def transcribe_audio(
        audio_bytes: bytes,
        language_hint: str
    ) -> TranscriptionResult:
        """
        Convert speech to text using Amazon Transcribe
        Returns: Text with confidence scores and language detection
        """
        
    def synthesize_speech(
        text: str,
        language: Language,
        voice_id: str
    ) -> bytes:
        """
        Generate audio using Amazon Polly Neural voices
        Returns: Audio bytes in OPUS format
        """
        
    def compress_audio(audio_bytes: bytes, target_bitrate: int) -> bytes:
        """
        Compress audio for network efficiency
        """
        
    def convert_format(audio_bytes: bytes, source_format: str, target_format: str) -> bytes:
        """
        Convert between audio formats (OGG, MP3, M4A)
        """
```

**Audio Processing Flow**:
```
WhatsApp Voice Note (.ogg) 
  → Download from WhatsApp CDN
  → Store in S3 (encrypted)
  → Transcribe (streaming for >30s messages)
  → Process query
  → Generate response text
  → Synthesize speech (Polly Neural)
  → Compress (OPUS codec, adaptive bitrate)
  → Upload to S3
  → Send WhatsApp audio message with S3 URL
```

### 8. Student Profile Manager

**Component**: `StudentProfileManager`

**Responsibilities**:
- Create and manage student profiles
- Track learning progress and topics covered
- Store conversation history (30-day retention)
- Identify knowledge gaps
- Manage language preferences

**Interface**:
```python
class StudentProfileManager:
    def create_profile(phone_number: str) -> StudentProfile:
        """
        Initialize new student profile on first interaction
        """
        
    def get_profile(student_id: str) -> StudentProfile:
        """
        Retrieve student profile from DynamoDB
        """
        
    def update_progress(
        student_id: str,
        topics: List[str],
        comprehension_score: float
    ):
        """
        Update learning journey after each session
        """
        
    def get_conversation_history(
        student_id: str,
        days: int = 7
    ) -> List[ConversationTurn]:
        """
        Retrieve recent conversation history
        """
        
    def identify_knowledge_gaps(student_id: str) -> List[Topic]:
        """
        Analyze repeated queries to find struggling areas
        """
```

**DynamoDB Schema**:
```python
StudentProfile = {
    "student_id": "string (partition key)",
    "phone_number": "string (GSI)",
    "preferred_language": "string",
    "grade_level": "number",
    "subjects": ["list of strings"],
    "topics_covered": ["list of strings"],
    "knowledge_gaps": ["list of strings"],
    "total_sessions": "number",
    "last_active": "timestamp",
    "created_at": "timestamp"
}

ConversationTurn = {
    "turn_id": "string (partition key)",
    "student_id": "string (sort key, GSI)",
    "timestamp": "timestamp",
    "message_type": "string (voice|text|image)",
    "query": "string",
    "response": "string",
    "language": "string",
    "topics": ["list of strings"],
    "comprehension_score": "number",
    "ttl": "number (30 days)"
}
```

## Data Models

### Core Data Structures

```python
from dataclasses import dataclass
from typing import List, Optional
from enum import Enum

class MessageType(Enum):
    VOICE = "voice"
    TEXT = "text"
    IMAGE = "image"

class Language(Enum):
    HINDI = "hi-IN"
    BENGALI = "bn-IN"
    TELUGU = "te-IN"
    TAMIL = "ta-IN"
    MARATHI = "mr-IN"
    GUJARATI = "gu-IN"
    KANNADA = "kn-IN"
    MALAYALAM = "ml-IN"
    PUNJABI = "pa-IN"
    ODIA = "or-IN"
    ASSAMESE = "as-IN"
    URDU = "ur-IN"
    # ... other 10 languages

@dataclass
class Message:
    message_id: str
    student_id: str
    phone_number: str
    message_type: MessageType
    content: bytes  # Audio bytes, image bytes, or text
    timestamp: int
    metadata: dict

@dataclass
class TextbookPage:
    page_id: str
    student_id: str
    text_content: str
    diagrams: List[Diagram]
    equations: List[Equation]
    tables: List[Table]
    subject: str
    topic: str
    grade_level: int
    s3_uri: str

@dataclass
class Diagram:
    description: str
    bounding_box: dict
    diagram_type: str  # flowchart, graph, illustration, etc.

@dataclass
class Equation:
    latex: str
    description: str
    variables: List[str]

@dataclass
class CurriculumChunk:
    chunk_id: str
    content: str
    subject: str
    grade_level: int
    chapter: str
    page_number: int
    language: Language
    embedding: List[float]
    relevance_score: float

@dataclass
class TutorResponse:
    response_text: str
    language: Language
    leading_questions: List[str]
    analogies: List[Analogy]
    curriculum_citations: List[str]
    concept_map: Optional[ConceptMap]

@dataclass
class Analogy:
    concept: str
    village_context: str
    explanation: str

@dataclass
class ConversationContext:
    student_id: str
    recent_turns: List[ConversationTurn]
    current_topic: str
    comprehension_level: float
    language: Language

@dataclass
class StudentProfile:
    student_id: str
    phone_number: str
    preferred_language: Language
    grade_level: int
    subjects: List[str]
    topics_covered: List[str]
    knowledge_gaps: List[str]
    total_sessions: int
    last_active: int
    created_at: int
```

### S3 Storage Structure

```
ira-tutor-data-{region}/
├── textbook-images/
│   ├── {student_id}/
│   │   ├── {timestamp}_{page_id}.jpg
│   │   └── metadata.json
├── voice-recordings/
│   ├── incoming/
│   │   └── {student_id}/{timestamp}.ogg
│   └── responses/
│       └── {student_id}/{timestamp}.ogg
├── analyzed-content/
│   └── {student_id}/
│       └── {page_id}.json
└── curriculum-pdfs/
    ├── ncert/
    │   ├── class-6/
    │   ├── class-7/
    │   └── ...
    └── state-boards/
        ├── maharashtra/
        ├── karnataka/
        └── ...
```

## Correctness Properties


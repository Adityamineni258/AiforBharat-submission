# Requirements Document: IRA - Pan-India Multimodal Vernacular Oral-Tutor

## Introduction

IRA is a voice-first, multimodal AI tutoring system designed to provide personalized education to rural Indian students studying in regional languages. The system analyzes physical textbook pages and delivers Socratic-style tutoring through WhatsApp voice notes in all 22 official Indian languages. Built on AWS serverless architecture, IRA addresses the educational needs of 250 million students who face barriers due to English-centric AI solutions, limited internet connectivity, and lack of personalized tutoring.

## Glossary

- **IRA_System**: The complete AI tutoring platform including multimodal ingestion, vernacular processing, and voice interaction
- **Textbook_Analyzer**: Component that processes scanned textbook pages using Amazon Bedrock Claude 3.5 Sonnet
- **Vernacular_Engine**: Component that handles language detection, translation, and dialect-aware response generation across 22 Indian languages
- **Socratic_Tutor**: Component that generates leading questions and hyper-local analogies instead of direct answers
- **Voice_Interface**: Component managing WhatsApp voice note interactions using Amazon Transcribe and Polly
- **Knowledge_Base**: Amazon Bedrock Knowledge Bases with Vector OpenSearch containing NCERT/State Board curriculum
- **Student_Profile**: DynamoDB record tracking individual student progress and learning journey
- **Learning_Session**: A single interaction cycle from student query to tutor response
- **Textbook_Page**: Physical textbook page image containing text, diagrams, and mathematical notation
- **Hyper_Local_Analogy**: Village-context explanations (e.g., Dahi churner for centrifugal force)
- **Curriculum_Grounding**: Process ensuring responses are faithful to official curriculum without hallucination

## Requirements

### Requirement 1: Multimodal Textbook Ingestion with Advanced Vision Processing

**User Story:** As a rural student, I want to scan my physical textbook pages with diagrams and equations even in poor lighting or with hand-drawn notes, so that the AI tutor understands what I'm studying.

#### Acceptance Criteria

1. WHEN a student uploads a textbook page image via WhatsApp, THE Textbook_Analyzer SHALL extract all text content with 95% accuracy
2. WHEN a textbook page contains diagrams, THE Textbook_Analyzer SHALL identify and describe visual elements with contextual understanding
3. WHEN a textbook page contains mathematical notation, THE Textbook_Analyzer SHALL parse equations and formulas correctly including complex fractions, nested radicals, and multi-line expressions
4. WHEN a textbook page contains tables or structured data, THE Textbook_Analyzer SHALL preserve the structural relationships
5. THE Textbook_Analyzer SHALL process images in common formats (JPEG, PNG, WebP) with resolution between 300-4000 pixels
6. WHEN processing completes, THE IRA_System SHALL store the analyzed content in S3 with metadata linking to the student
7. WHEN a textbook image is poorly lit, blurry, or taken at an angle, THE Textbook_Analyzer SHALL leverage Claude 3.5 Sonnet's vision capabilities to interpret content with degraded quality
8. WHEN a textbook page contains hand-drawn diagrams or student annotations, THE Textbook_Analyzer SHALL distinguish between printed content and handwritten additions
9. WHEN a textbook page contains chemical structures, circuit diagrams, or geometric constructions, THE Textbook_Analyzer SHALL accurately interpret domain-specific notation and spatial relationships
10. WHEN mathematical notation includes specialized symbols (integrals, summations, matrices), THE Textbook_Analyzer SHALL convert them to proper LaTeX representation

### Requirement 2: Pan-India Vernacular Language Support with Code-Switching

**User Story:** As a student studying in my regional language, I want to interact with the tutor in my native tongue including mixed-language speech, so that I can learn without language barriers in the way I naturally speak.

#### Acceptance Criteria

1. THE Vernacular_Engine SHALL support all 22 scheduled languages of India (Hindi, Bengali, Telugu, Marathi, Tamil, Urdu, Gujarati, Kannada, Malayalam, Odia, Punjabi, Assamese, Maithili, Santali, Kashmiri, Nepali, Sindhi, Dogri, Konkani, Manipuri, Bodo, Sanskrit)
2. WHEN a student sends a voice message, THE Vernacular_Engine SHALL automatically detect the spoken language with 90% accuracy
3. WHEN generating responses, THE Vernacular_Engine SHALL adapt to regional dialects (Bhojpuri, Hinglish, etc.) based on detected speech patterns
4. WHEN a student switches languages mid-conversation, THE Vernacular_Engine SHALL detect and adapt to the new language within the same session
5. THE Vernacular_Engine SHALL maintain consistent terminology for technical concepts across language switches within a session
6. WHEN a student uses code-switched speech (Hinglish, Tanglish, Benglish, etc.), THE Vernacular_Engine SHALL correctly parse mixed-language inputs where vocabulary from one language is embedded in another language's syntax
7. WHEN responding to code-switched queries, THE Vernacular_Engine SHALL mirror the student's code-switching pattern to maintain natural conversation flow
8. THE Vernacular_Engine SHALL handle common code-switching patterns including English technical terms in regional language sentences (e.g., "Yeh equation kaise solve karu?" or "Antha photosynthesis process explain cheyyi")

### Requirement 3: Socratic Tutoring with Friendly Family Persona

**User Story:** As a student seeking help, I want the tutor to guide me like a caring older sibling with questions rather than give direct answers, so that I develop deeper conceptual understanding in a warm, supportive way.

#### Acceptance Criteria

1. WHEN a student asks a direct question, THE Socratic_Tutor SHALL respond with a leading question that guides toward the answer in a friendly, encouraging tone
2. WHEN explaining abstract concepts, THE Socratic_Tutor SHALL generate hyper-local village analogies relevant to rural Indian context using familiar family and community references
3. WHEN a student provides an incorrect response, THE Socratic_Tutor SHALL ask clarifying questions to identify the misconception without making the student feel discouraged
4. WHEN a student demonstrates understanding, THE Socratic_Tutor SHALL progressively increase question complexity while maintaining an encouraging "big brother/sister" tone
5. THE Socratic_Tutor SHALL never provide direct answers to homework or exam questions but SHALL guide with patience and warmth
6. WHEN building explanations, THE Socratic_Tutor SHALL create concept maps linking related topics from the curriculum
7. THE Socratic_Tutor SHALL use culturally appropriate terms of endearment and encouragement (e.g., "bahut accha", "shabash", "chalo ek baar aur sochte hain") based on the detected language

### Requirement 4: WhatsApp Voice-First Interface

**User Story:** As a student with limited literacy or app-fatigue, I want to interact primarily through WhatsApp voice notes, so that I can access tutoring without complex apps.

#### Acceptance Criteria

1. THE Voice_Interface SHALL accept voice messages in .ogg, .mp3, and .m4a formats from WhatsApp
2. WHEN a voice message is received, THE Voice_Interface SHALL transcribe it using Amazon Transcribe with language-specific models
3. WHEN generating responses, THE Voice_Interface SHALL synthesize speech using Amazon Polly with appropriate Indian voice models (Aditi, Kajal, etc.)
4. THE Voice_Interface SHALL support streaming transcription for messages longer than 30 seconds
5. WHEN network conditions are poor, THE Voice_Interface SHALL compress audio using OPUS codec to reduce bandwidth requirements
6. THE IRA_System SHALL maintain conversation context across multiple voice exchanges within a Learning_Session

### Requirement 5: Curriculum-Grounded Knowledge Retrieval with Hallucination Prevention

**User Story:** As an educator, I want the AI tutor to provide information strictly from official curriculum and explicitly refuse to speculate, so that students receive accurate and board-aligned education without misinformation.

#### Acceptance Criteria

1. THE Knowledge_Base SHALL contain complete NCERT textbooks for classes 6-12 across all subjects
2. THE Knowledge_Base SHALL contain state board curriculum documents for major Indian states
3. WHEN generating responses, THE IRA_System SHALL retrieve relevant curriculum content using vector similarity search
4. WHEN curriculum content is unavailable for a query, THE IRA_System SHALL explicitly state "I don't have that information in my curriculum database" rather than generate speculative or hallucinated content
5. THE IRA_System SHALL cite specific textbook chapters and page numbers when referencing curriculum content
6. WHEN parsing curriculum content, THE Knowledge_Base SHALL preserve mathematical formulas and scientific notation accurately
7. WHEN the RAG retrieval confidence score is below 0.7, THE IRA_System SHALL refuse to answer and suggest the student consult their textbook or teacher
8. THE IRA_System SHALL implement a factual verification layer that cross-checks generated responses against retrieved curriculum chunks before delivery
9. WHEN a student asks a question outside the curriculum scope (current events, personal advice), THE IRA_System SHALL politely redirect to curriculum-related topics
10. THE IRA_System SHALL log all instances where curriculum content was unavailable for quality monitoring and knowledge base improvement

### Requirement 6: Student Progress Tracking

**User Story:** As a student, I want the system to remember my learning journey, so that tutoring becomes increasingly personalized over time.

#### Acceptance Criteria

1. THE IRA_System SHALL create a Student_Profile upon first interaction via WhatsApp phone number
2. WHEN a Learning_Session completes, THE IRA_System SHALL update the Student_Profile with topics covered and comprehension indicators
3. THE IRA_System SHALL store conversation history for the most recent 30 days in DynamoDB
4. WHEN a returning student initiates contact, THE IRA_System SHALL retrieve previous context to maintain continuity
5. THE Student_Profile SHALL track language preferences and automatically use the preferred language in subsequent sessions
6. THE IRA_System SHALL identify knowledge gaps based on repeated queries on similar topics

### Requirement 7: Low-Latency Response Generation

**User Story:** As a student on a slow network, I want quick responses to my questions, so that I can maintain engagement and learning flow.

#### Acceptance Criteria

1. WHEN a voice message is received, THE IRA_System SHALL return a voice response within 3 seconds for 90% of queries
2. WHEN processing textbook images, THE Textbook_Analyzer SHALL complete analysis within 5 seconds for standard page sizes
3. THE IRA_System SHALL use provisioned throughput for Amazon Bedrock to minimize cold start latency
4. WHEN network latency exceeds 2 seconds, THE Voice_Interface SHALL send a "thinking" acknowledgment to the student
5. THE IRA_System SHALL implement response caching for frequently asked curriculum questions

### Requirement 8: Data Privacy and Compliance

**User Story:** As a parent, I want my child's learning data to be protected and compliant with Indian data laws, so that their privacy is maintained.

#### Acceptance Criteria

1. THE IRA_System SHALL comply with India's Digital Personal Data Protection (DPDP) Act requirements
2. THE IRA_System SHALL store all student data within AWS India regions (Mumbai, Hyderabad)
3. WHEN storing voice recordings, THE IRA_System SHALL encrypt data at rest using AWS KMS
4. THE IRA_System SHALL automatically delete voice recordings after 30 days unless explicitly saved by the student
5. THE IRA_System SHALL not collect or store biometric data beyond what is necessary for voice transcription
6. WHEN a student or guardian requests data deletion, THE IRA_System SHALL remove all associated Student_Profile data within 48 hours

### Requirement 9: Serverless Cost Optimization

**User Story:** As a project stakeholder, I want the system to minimize costs during idle periods, so that the solution remains financially sustainable at scale.

#### Acceptance Criteria

1. THE IRA_System SHALL incur zero compute costs when no students are actively using the system
2. THE IRA_System SHALL use AWS Lambda for all compute operations with automatic scaling
3. WHEN Bedrock usage exceeds provisioned capacity, THE IRA_System SHALL queue requests rather than fail
4. THE IRA_System SHALL use S3 Intelligent-Tiering for textbook images to optimize storage costs
5. THE IRA_System SHALL implement DynamoDB on-demand pricing for Student_Profile storage
6. THE IRA_System SHALL monitor and alert when daily AWS costs exceed predefined thresholds

### Requirement 10: Scalability for National Deployment

**User Story:** As a program administrator, I want the system to handle millions of concurrent students across India, so that it can serve the entire target population.

#### Acceptance Criteria

1. THE IRA_System SHALL support at least 1 million concurrent Learning_Sessions without degradation
2. WHEN traffic spikes occur (e.g., exam periods), THE IRA_System SHALL auto-scale Lambda functions to handle increased load
3. THE IRA_System SHALL distribute load across multiple AWS availability zones within India regions
4. WHEN a component fails, THE IRA_System SHALL implement automatic failover with less than 30 seconds downtime
5. THE IRA_System SHALL implement rate limiting per student to prevent abuse (max 100 queries per day)
6. THE Knowledge_Base SHALL support at least 10,000 queries per second with sub-100ms retrieval latency

### Requirement 11: Offline Resilience and Network Adaptation

**User Story:** As a student in a rural area with intermittent connectivity, I want the system to work reliably on slow networks, so that I can learn despite connectivity challenges.

#### Acceptance Criteria

1. WHEN network bandwidth is below 100 kbps, THE Voice_Interface SHALL automatically reduce audio quality while maintaining intelligibility
2. THE IRA_System SHALL implement exponential backoff retry logic for failed WhatsApp message deliveries
3. WHEN a student's message fails to send, THE IRA_System SHALL queue it for processing once connectivity resumes
4. THE Voice_Interface SHALL use adaptive bitrate encoding based on detected network conditions
5. THE IRA_System SHALL provide text fallback responses when voice synthesis fails due to network issues

### Requirement 12: WhatsApp Integration and Message Handling

**User Story:** As a student, I want seamless interaction through WhatsApp without leaving the app, so that tutoring feels natural and accessible.

#### Acceptance Criteria

1. THE IRA_System SHALL integrate with WhatsApp Business API via Meta Cloud platform
2. WHEN a student sends their first message, THE IRA_System SHALL respond with an onboarding message explaining how to use the tutor
3. THE IRA_System SHALL support both text and voice message inputs from WhatsApp
4. WHEN a student sends a textbook image, THE IRA_System SHALL acknowledge receipt and provide estimated processing time
5. THE IRA_System SHALL handle WhatsApp message templates for proactive engagement (daily tips, exam reminders)
6. WHEN WhatsApp API rate limits are reached, THE IRA_System SHALL queue messages and notify students of delays

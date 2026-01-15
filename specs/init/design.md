# System Design Document

**Document Version:** 1.0
**Last Updated:** 2026-01-14

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Glossary of Terms](#glossary-of-terms)
3. [Tech Stack](#tech-stack)
4. [System Components](#system-components)
5. [Data Models](#data-models)
6. [API Design](#api-design)
7. [External Integrations](#external-integrations)
8. [Security Architecture](#security-architecture)
9. [File Structure](#file-structure)

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph Client["Frontend (React + Vite)"]
        UI[UI Components]
        Router[React Router]
        State[State Management]
        VoiceClient[Voice Client]
    end

    subgraph Server["Backend (Node.js + Express)"]
        API[REST API]
        AuthMiddleware[Auth Middleware]
        Controllers[Controllers]
        Services[Business Logic]
        VoiceService[Voice Service]
    end

    subgraph Database["PostgreSQL"]
        Users[(Users)]
        Languages[(Languages)]
        Syllabi[(Syllabi)]
        Progress[(User Progress)]
        Roles[(Roles)]
        Messages[(Messages)]
        Achievements[(Achievements)]
    end

    subgraph External["External Services"]
        OpenAIVoice[OpenAI Voice Agents]
        OpenAIImage[OpenAI Image Generation]
        OpenAIChat[OpenAI Chat Completions]
    end

    subgraph ContentGen["Content Generation (Offline)"]
        SyllabusAgent[Syllabus Generator Agent]
        RoleAgent[Role Generator Agent]
    end

    UI --> Router
    Router --> State
    State --> API
    VoiceClient --> VoiceService

    API --> AuthMiddleware
    AuthMiddleware --> Controllers
    Controllers --> Services
    Services --> Database
    VoiceService --> OpenAIVoice

    Services --> OpenAIChat
    Services --> OpenAIImage

    SyllabusAgent --> OpenAIChat
    SyllabusAgent --> Database
    RoleAgent --> OpenAIChat
    RoleAgent --> OpenAIImage
    RoleAgent --> Database
```

### Component Interaction Flow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant API as Backend API
    participant DB as PostgreSQL
    participant OAI as OpenAI

    Note over U,OAI: Authentication Flow
    U->>FE: Enter credentials
    FE->>API: POST /api/auth/login
    API->>DB: Validate credentials
    DB-->>API: User data
    API-->>FE: JWT Cookie + User info
    FE-->>U: Redirect to Dashboard

    Note over U,OAI: Lesson Flow
    U->>FE: Start lesson
    FE->>API: GET /api/lessons/:id
    API->>DB: Fetch lesson + role
    DB-->>API: Lesson data
    API-->>FE: Lesson content
    FE->>OAI: Initialize voice session
    OAI-->>FE: Voice stream
    FE-->>U: Display + audio

    U->>FE: Voice/text response
    FE->>OAI: User audio/text
    OAI-->>FE: AI response + assessment
    FE->>API: POST /api/progress/update
    API->>DB: Update mastery levels
    DB-->>API: Confirmed
    API-->>FE: Updated progress
```

---

## Glossary of Terms

| Term | Definition |
|------|------------|
| **Epic** | A major thematic section of a language curriculum (e.g., "Basics", "Travel", "Business") containing 5-15 units |
| **Unit** | A focused learning module within an epic (e.g., "Greetings", "Numbers 1-10") containing 5-10 lessons |
| **Lesson** | A single interactive learning session lasting 5-15 minutes |
| **Role** | An AI persona with defined personality, origin, appearance, and speaking style |
| **Mastery Level** | A 1-5 rating indicating proficiency: 1=Introduced, 2=Recognized, 3=Practiced, 4=Confident, 5=Mastered |
| **Syllabus** | The complete hierarchical lesson structure for a language |
| **Vocab Item** | A word or phrase with translation, pronunciation, and usage context |
| **Grammar Pattern** | A structural language rule (e.g., verb conjugation, sentence structure) |
| **Lesson Node** | Visual representation of a lesson in the road view |
| **Progress Road** | The winding path visualization showing lesson progression |
| **Voice Agent** | OpenAI's real-time voice conversation capability |

---

## Tech Stack

### Frontend

| Technology | Purpose | Version |
|------------|---------|---------|
| React | UI framework | 18.x |
| TypeScript | Type safety | 5.x |
| Vite | Build tool & dev server | 5.x |
| React Router | Client-side routing | 6.x |
| TanStack Query | Server state management | 5.x |
| Zustand | Client state management | 4.x |
| Tailwind CSS | Utility-first styling | 3.x |
| Framer Motion | Animations | 10.x |

### Backend

| Technology | Purpose | Version |
|------------|---------|---------|
| Node.js | Runtime | 20.x LTS |
| TypeScript | Type safety | 5.x |
| Express | HTTP framework | 4.x |
| Prisma | ORM | 5.x |
| jsonwebtoken | JWT handling | 9.x |
| bcrypt | Password hashing | 5.x |
| zod | Request validation | 3.x |
| OpenAI SDK | AI integration | 4.x |

### Database

| Technology | Purpose | Version |
|------------|---------|---------|
| PostgreSQL | Primary database | 15.x |
| Prisma | Schema management & migrations | 5.x |

### Development Tools

| Technology | Purpose |
|------------|---------|
| ESLint | Code linting |
| Prettier | Code formatting |
| Vitest | Unit testing |
| Playwright | E2E testing |
| Docker Compose | Local PostgreSQL |

---

## System Components

### Frontend Components

#### Core Layout
- **AppShell**: Main layout wrapper with navigation
- **Navigation**: Top nav with role selector, notifications, profile access
- **SideNav**: Contextual navigation for current section

#### Authentication
- **LoginPage**: Email/password login form
- **RegisterPage**: New user registration
- **AuthProvider**: JWT cookie management, auth state

#### Dashboard
- **MainDashboard**: Language overview, resume/explore
- **LanguageCard**: Individual language progress display
- **ProgressStats**: Summary statistics widget

#### Learning
- **LearningDashboard**: Winding road visualization
- **ProgressRoad**: SVG-based lesson path renderer
- **LessonNode**: Individual lesson circle component
- **MasteryStars**: 3D star rating display
- **LockOverlay**: Locked lesson indicator
- **EpicNavigator**: Epic selection sidebar

#### Lesson
- **LessonView**: Main lesson interaction container
- **LessonContent**: Text display area
- **VoiceInterface**: Audio playback and recording
- **TextInput**: Message composition
- **ConversationHistory**: Previous exchanges

#### Roles
- **RolePage**: Role browser and selector
- **RoleCard**: Individual role display
- **RoleCreator**: Custom role form
- **RoleMarketplace**: Public role browser
- **RolePreview**: Detailed role view

#### Social
- **Leaderboard**: Rankings display
- **LeaderboardEntry**: Individual rank row
- **MessagesPage**: Conversation list
- **ConversationView**: Message thread
- **MessageComposer**: New message input

#### Profile
- **ProfilePage**: User profile display
- **ProfileHeader**: Avatar, name, country flag
- **VocabSubPage**: Vocabulary mastery list
- **GrammarSubPage**: Grammar pattern mastery list
- **AchievementsPage**: Achievement gallery

#### Account
- **AccountPage**: Settings form
- **AvatarUpload**: Profile picture management
- **PreferencesForm**: App preferences

### Backend Services

#### AuthService
- User registration with password hashing
- Login with JWT generation
- Token verification middleware
- Session management

#### UserService
- Profile CRUD operations
- Preferences management
- Avatar upload handling
- Follow/unfollow logic

#### LanguageService
- Available languages listing
- User language enrollment
- Progress calculation

#### SyllabusService
- Syllabus retrieval by language
- Lesson tree navigation
- Prerequisite validation
- Lesson unlocking logic

#### LessonService
- Lesson content retrieval
- Progress tracking
- Completion marking
- Resume point management

#### VocabService
- Vocabulary item management
- Mastery level updates
- User vocabulary queries
- Spaced repetition logic

#### GrammarService
- Grammar pattern management
- Mastery tracking
- User grammar queries

#### RoleService
- Default role management
- Custom role CRUD
- Image generation triggers
- Marketplace queries
- Role copying

#### MessageService
- Direct message handling
- Group conversation management
- Notification generation
- Read status tracking

#### AchievementService
- Achievement definition management
- User achievement tracking
- Unlock condition evaluation
- Visibility management

#### LeaderboardService
- Ranking calculations
- Per-language rankings
- Streak tracking

#### VoiceAgentService
- OpenAI voice session management
- Audio stream handling
- Response processing
- Mastery assessment extraction

---

## Data Models

### Entity Relationship Diagram

```mermaid
erDiagram
    User ||--o{ UserLanguage : "learns"
    User ||--o{ UserVocab : "knows"
    User ||--o{ UserGrammar : "knows"
    User ||--o{ UserLesson : "completes"
    User ||--o{ CustomRole : "creates"
    User ||--o{ Achievement : "earns"
    User ||--o{ Message : "sends"
    User ||--o{ Follow : "follows"
    User ||--o{ Conversation : "participates"

    Language ||--o{ Epic : "contains"
    Language ||--o{ VocabItem : "has"
    Language ||--o{ GrammarPattern : "has"

    Epic ||--o{ Unit : "contains"
    Unit ||--o{ Lesson : "contains"

    Lesson ||--o{ LessonVocab : "teaches"
    Lesson ||--o{ LessonGrammar : "covers"
    Lesson ||--o{ LessonPrereq : "requires"

    Role ||--o{ Lesson : "default for"
    CustomRole ||--o{ CopiedRole : "copied as"

    VocabItem ||--o{ UserVocab : "learned by"
    VocabItem ||--o{ LessonVocab : "taught in"

    GrammarPattern ||--o{ UserGrammar : "learned by"
    GrammarPattern ||--o{ LessonGrammar : "covered in"

    User {
        uuid id PK
        string email UK
        string passwordHash
        string name
        string country
        string avatarUrl
        string[] nativeLanguages
        json preferences
        timestamp createdAt
        timestamp updatedAt
    }

    Language {
        uuid id PK
        string code UK
        string name
        string nativeName
        string flagEmoji
        boolean isActive
    }

    Epic {
        uuid id PK
        uuid languageId FK
        string title
        string description
        int orderIndex
    }

    Unit {
        uuid id PK
        uuid epicId FK
        string title
        string description
        int orderIndex
    }

    Lesson {
        uuid id PK
        uuid unitId FK
        uuid defaultRoleId FK
        string title
        string description
        enum type
        int orderIndex
        json content
    }

    VocabItem {
        uuid id PK
        uuid languageId FK
        string word
        string transliteration
        string translation
        string audioUrl
        string[] exampleSentences
    }

    GrammarPattern {
        uuid id PK
        uuid languageId FK
        string name
        string description
        string[] examples
    }

    Role {
        uuid id PK
        string name
        string origin
        string appearance
        string personality
        int friendliness
        string[] mannerisms
        string imageUrl
        boolean isDefault
    }

    CustomRole {
        uuid id PK
        uuid userId FK
        string name
        string origin
        string appearance
        string personality
        int friendliness
        string[] mannerisms
        string imageUrl
        boolean isPublic
        timestamp createdAt
    }

    UserLanguage {
        uuid id PK
        uuid userId FK
        uuid languageId FK
        int currentLessonId
        float progressPercent
        int streak
        timestamp lastActiveAt
    }

    UserVocab {
        uuid id PK
        uuid userId FK
        uuid vocabItemId FK
        int masteryLevel
        timestamp lastReviewedAt
        int reviewCount
    }

    UserGrammar {
        uuid id PK
        uuid userId FK
        uuid grammarPatternId FK
        int masteryLevel
        timestamp lastReviewedAt
    }

    UserLesson {
        uuid id PK
        uuid userId FK
        uuid lessonId FK
        enum status
        int masteryStars
        json resumePoint
        timestamp completedAt
    }

    Achievement {
        uuid id PK
        uuid userId FK
        string achievementDefId FK
        json context
        enum visibility
        timestamp unlockedAt
    }

    AchievementDef {
        uuid id PK
        string code UK
        string title
        string description
        string iconUrl
        string category
        json unlockCondition
    }

    Follow {
        uuid id PK
        uuid followerId FK
        uuid followingId FK
        timestamp createdAt
    }

    Conversation {
        uuid id PK
        boolean isGroup
        string title
        timestamp createdAt
    }

    ConversationMember {
        uuid id PK
        uuid conversationId FK
        uuid userId FK
        timestamp joinedAt
    }

    Message {
        uuid id PK
        uuid conversationId FK
        uuid senderId FK
        string content
        timestamp sentAt
        timestamp readAt
    }

    LessonPrereq {
        uuid id PK
        uuid lessonId FK
        uuid prereqLessonId FK
        enum type
    }
```

### Enum Definitions

```typescript
enum LessonType {
  NEW_VOCAB = 'new_vocab',
  REVIEW = 'review',
  UNIT_CHECK = 'unit_check',
  EPIC_CHECK = 'epic_check'
}

enum LessonStatus {
  LOCKED = 'locked',
  AVAILABLE = 'available',
  IN_PROGRESS = 'in_progress',
  COMPLETED = 'completed'
}

enum PrereqType {
  REQUIRED = 'required',  // Must complete this lesson
  OR_GROUP = 'or_group',  // Complete any one from group
  AND_GROUP = 'and_group' // Complete all from group
}

enum AchievementVisibility {
  PUBLIC = 'public',
  PRIVATE = 'private',
  FOLLOWERS = 'followers'
}

enum MasteryLevel {
  INTRODUCED = 1,
  RECOGNIZED = 2,
  PRACTICED = 3,
  CONFIDENT = 4,
  MASTERED = 5
}
```

---

## API Design

### Authentication Endpoints

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| POST | `/api/auth/register` | Create new user account | No |
| POST | `/api/auth/login` | Authenticate and get JWT cookie | No |
| POST | `/api/auth/logout` | Invalidate session | Yes |
| GET | `/api/auth/me` | Get current user info | Yes |
| POST | `/api/auth/refresh` | Refresh JWT token | Yes |

### User Endpoints

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/api/users/:id` | Get user profile | Yes |
| PATCH | `/api/users/me` | Update own profile | Yes |
| POST | `/api/users/me/avatar` | Upload avatar | Yes |
| GET | `/api/users/:id/vocab` | Get user's vocabulary | Yes |
| GET | `/api/users/:id/grammar` | Get user's grammar | Yes |
| POST | `/api/users/:id/follow` | Follow a user | Yes |
| DELETE | `/api/users/:id/follow` | Unfollow a user | Yes |
| GET | `/api/users/:id/followers` | Get user's followers | Yes |
| GET | `/api/users/:id/following` | Get who user follows | Yes |

### Language Endpoints

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/api/languages` | List available languages | Yes |
| GET | `/api/languages/:code` | Get language details | Yes |
| POST | `/api/languages/:code/enroll` | Start learning a language | Yes |
| GET | `/api/languages/:code/syllabus` | Get full syllabus tree | Yes |
| GET | `/api/languages/:code/progress` | Get user's progress | Yes |

### Lesson Endpoints

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/api/lessons/:id` | Get lesson content | Yes |
| POST | `/api/lessons/:id/start` | Start a lesson | Yes |
| POST | `/api/lessons/:id/complete` | Mark lesson complete | Yes |
| PATCH | `/api/lessons/:id/progress` | Update lesson progress | Yes |
| GET | `/api/lessons/:id/resume` | Get resume point | Yes |

### Vocabulary Endpoints

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/api/vocab` | Get user's vocabulary | Yes |
| GET | `/api/vocab/:languageCode` | Get vocab for language | Yes |
| PATCH | `/api/vocab/:id/mastery` | Update mastery level | Yes |

### Grammar Endpoints

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/api/grammar` | Get user's grammar patterns | Yes |
| GET | `/api/grammar/:languageCode` | Get grammar for language | Yes |
| PATCH | `/api/grammar/:id/mastery` | Update mastery level | Yes |

### Role Endpoints

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/api/roles` | Get available roles | Yes |
| GET | `/api/roles/defaults` | Get default roles | Yes |
| GET | `/api/roles/mine` | Get user's custom roles | Yes |
| POST | `/api/roles` | Create custom role | Yes |
| PATCH | `/api/roles/:id` | Update custom role | Yes |
| DELETE | `/api/roles/:id` | Delete custom role | Yes |
| GET | `/api/roles/marketplace` | Browse public roles | Yes |
| POST | `/api/roles/:id/copy` | Copy role to collection | Yes |

### Message Endpoints

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/api/conversations` | List conversations | Yes |
| POST | `/api/conversations` | Create conversation | Yes |
| GET | `/api/conversations/:id` | Get conversation | Yes |
| POST | `/api/conversations/:id/messages` | Send message | Yes |
| POST | `/api/conversations/:id/members` | Add member | Yes |
| DELETE | `/api/conversations/:id/members/:userId` | Remove member | Yes |

### Achievement Endpoints

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/api/achievements` | Get user's achievements | Yes |
| GET | `/api/achievements/definitions` | Get all achievement types | Yes |
| PATCH | `/api/achievements/:id/visibility` | Update visibility | Yes |

### Leaderboard Endpoints

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/api/leaderboard` | Global leaderboard | Yes |
| GET | `/api/leaderboard/:languageCode` | Language leaderboard | Yes |

### Voice Session Endpoints

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| POST | `/api/voice/session` | Initialize voice session | Yes |
| WebSocket | `/api/voice/stream` | Real-time voice stream | Yes |

---

## External Integrations

### OpenAI Integration

#### Voice Agents SDK
- **Purpose**: Real-time conversational AI for lessons
- **Features Used**:
  - Real-time audio streaming
  - Voice-to-text transcription
  - Text-to-speech synthesis
  - Conversation context management
- **Configuration**:
  - Custom system prompts per role
  - Language-specific voice selection
  - Mastery assessment instructions

#### Chat Completions API
- **Purpose**: Content generation and assessment
- **Use Cases**:
  - Syllabus generation (offline)
  - Role personality generation (offline)
  - Vocabulary assessment during lessons

#### Image Generation API (DALL-E)
- **Purpose**: Role profile image generation
- **Style**: Cartoon/illustrated character portraits
- **Trigger**: Custom role creation, default role seeding

### Integration Architecture

```mermaid
flowchart LR
    subgraph App["Application"]
        VS[Voice Service]
        RS[Role Service]
        SS[Syllabus Service]
    end

    subgraph OpenAI["OpenAI APIs"]
        VA[Voice Agents]
        CC[Chat Completions]
        IG[Image Generation]
    end

    VS <-->|WebSocket| VA
    VS -->|Prompts| CC
    RS -->|Personality| CC
    RS -->|Portrait| IG
    SS -->|Curriculum| CC
```

---

## Security Architecture

### Authentication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Server
    participant D as Database

    C->>A: POST /auth/login {email, password}
    A->>D: Find user by email
    D-->>A: User record
    A->>A: Verify password (bcrypt)
    A->>A: Generate JWT
    A-->>C: Set-Cookie: token=JWT; HttpOnly; Secure; SameSite=Strict
    C->>A: GET /api/protected (Cookie: token=JWT)
    A->>A: Verify JWT signature
    A->>A: Extract claims
    A-->>C: Protected resource
```

### JWT Claims Structure

```typescript
interface JWTPayload {
  sub: string;        // User ID
  email: string;      // User email
  iat: number;        // Issued at
  exp: number;        // Expiration
}
```

### Security Measures

| Measure | Implementation |
|---------|----------------|
| Password Storage | bcrypt with cost factor 12 |
| JWT Signing | HS256 with env secret |
| Cookie Flags | HttpOnly, Secure, SameSite=Strict |
| Rate Limiting | Express rate-limit on auth endpoints |
| Input Validation | Zod schemas on all endpoints |
| SQL Injection | Prisma parameterized queries |
| XSS Prevention | React auto-escaping, CSP headers |
| CORS | Strict origin policy |

---

## File Structure

```
/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── auth/
│   │   │   │   ├── LoginForm.tsx
│   │   │   │   ├── RegisterForm.tsx
│   │   │   │   └── AuthProvider.tsx
│   │   │   ├── dashboard/
│   │   │   │   ├── MainDashboard.tsx
│   │   │   │   ├── LanguageCard.tsx
│   │   │   │   └── ProgressStats.tsx
│   │   │   ├── learning/
│   │   │   │   ├── LearningDashboard.tsx
│   │   │   │   ├── ProgressRoad.tsx
│   │   │   │   ├── LessonNode.tsx
│   │   │   │   ├── MasteryStars.tsx
│   │   │   │   └── LockOverlay.tsx
│   │   │   ├── lesson/
│   │   │   │   ├── LessonView.tsx
│   │   │   │   ├── VoiceInterface.tsx
│   │   │   │   └── ConversationHistory.tsx
│   │   │   ├── roles/
│   │   │   │   ├── RolePage.tsx
│   │   │   │   ├── RoleCard.tsx
│   │   │   │   ├── RoleCreator.tsx
│   │   │   │   └── RoleMarketplace.tsx
│   │   │   ├── social/
│   │   │   │   ├── Leaderboard.tsx
│   │   │   │   ├── MessagesPage.tsx
│   │   │   │   └── ConversationView.tsx
│   │   │   ├── profile/
│   │   │   │   ├── ProfilePage.tsx
│   │   │   │   ├── VocabSubPage.tsx
│   │   │   │   ├── GrammarSubPage.tsx
│   │   │   │   └── AchievementsPage.tsx
│   │   │   ├── account/
│   │   │   │   ├── AccountPage.tsx
│   │   │   │   └── AvatarUpload.tsx
│   │   │   ├── layout/
│   │   │   │   ├── AppShell.tsx
│   │   │   │   ├── Navigation.tsx
│   │   │   │   └── SideNav.tsx
│   │   │   └── ui/
│   │   │       ├── Button.tsx
│   │   │       ├── Card.tsx
│   │   │       ├── Input.tsx
│   │   │       ├── Modal.tsx
│   │   │       └── ...
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   ├── useVoice.ts
│   │   │   ├── useLesson.ts
│   │   │   └── ...
│   │   ├── lib/
│   │   │   ├── api.ts
│   │   │   ├── voice.ts
│   │   │   └── utils.ts
│   │   ├── stores/
│   │   │   ├── authStore.ts
│   │   │   ├── lessonStore.ts
│   │   │   └── roleStore.ts
│   │   ├── types/
│   │   │   ├── api.ts
│   │   │   ├── lesson.ts
│   │   │   ├── role.ts
│   │   │   └── user.ts
│   │   ├── pages/
│   │   │   ├── Login.tsx
│   │   │   ├── Register.tsx
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Learning.tsx
│   │   │   ├── Lesson.tsx
│   │   │   ├── Roles.tsx
│   │   │   ├── Messages.tsx
│   │   │   ├── Profile.tsx
│   │   │   ├── Account.tsx
│   │   │   └── Achievements.tsx
│   │   ├── assets/
│   │   │   └── svg/
│   │   │       ├── road-segments.tsx
│   │   │       ├── stars.tsx
│   │   │       └── icons.tsx
│   │   ├── styles/
│   │   │   └── globals.css
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── vite-env.d.ts
│   ├── public/
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── tailwind.config.js
│
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── authController.ts
│   │   │   ├── userController.ts
│   │   │   ├── languageController.ts
│   │   │   ├── lessonController.ts
│   │   │   ├── vocabController.ts
│   │   │   ├── grammarController.ts
│   │   │   ├── roleController.ts
│   │   │   ├── messageController.ts
│   │   │   ├── achievementController.ts
│   │   │   └── leaderboardController.ts
│   │   ├── services/
│   │   │   ├── authService.ts
│   │   │   ├── userService.ts
│   │   │   ├── languageService.ts
│   │   │   ├── syllabusService.ts
│   │   │   ├── lessonService.ts
│   │   │   ├── vocabService.ts
│   │   │   ├── grammarService.ts
│   │   │   ├── roleService.ts
│   │   │   ├── messageService.ts
│   │   │   ├── achievementService.ts
│   │   │   ├── leaderboardService.ts
│   │   │   └── voiceAgentService.ts
│   │   ├── middleware/
│   │   │   ├── auth.ts
│   │   │   ├── errorHandler.ts
│   │   │   ├── rateLimiter.ts
│   │   │   └── validation.ts
│   │   ├── routes/
│   │   │   ├── auth.ts
│   │   │   ├── users.ts
│   │   │   ├── languages.ts
│   │   │   ├── lessons.ts
│   │   │   ├── vocab.ts
│   │   │   ├── grammar.ts
│   │   │   ├── roles.ts
│   │   │   ├── messages.ts
│   │   │   ├── achievements.ts
│   │   │   ├── leaderboard.ts
│   │   │   └── voice.ts
│   │   ├── lib/
│   │   │   ├── prisma.ts
│   │   │   ├── openai.ts
│   │   │   ├── jwt.ts
│   │   │   └── utils.ts
│   │   ├── types/
│   │   │   ├── express.d.ts
│   │   │   └── api.ts
│   │   ├── validators/
│   │   │   ├── auth.ts
│   │   │   ├── user.ts
│   │   │   ├── lesson.ts
│   │   │   └── role.ts
│   │   ├── app.ts
│   │   └── server.ts
│   ├── prisma/
│   │   ├── schema.prisma
│   │   ├── migrations/
│   │   └── seed.ts
│   ├── package.json
│   └── tsconfig.json
│
├── agents/
│   ├── syllabus-generator/
│   │   ├── index.ts
│   │   ├── prompts.ts
│   │   └── types.ts
│   └── role-generator/
│       ├── index.ts
│       ├── prompts.ts
│       └── types.ts
│
├── specs/
│   └── init/
│       ├── requirements.md
│       ├── design.md
│       └── tasks.md
│
├── docs/
│   └── styleguide.md
│
├── docker-compose.yml
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

---

## Appendix: Default Role Examples

| Name | Origin | Personality | Friendliness (1-10) |
|------|--------|-------------|---------------------|
| Amrita | Kolkata, India | Warm, motherly, occasionally lectures | 8 |
| Chad | California, USA | Competitive, uses slang, teasing | 4 |
| Mona | Tokyo, Japan | Shy, polite, encouraging | 7 |
| Rick | London, UK | Sarcastic, street-smart, impatient | 3 |
| Emily | New York, USA | Theatrical, expressive, supportive | 9 |
| Nicholas | Oxford, UK | Pedantic, knowledgeable, dry humor | 5 |
| Ben | Seoul, Korea | Energetic, uses gaming terms, casual | 6 |
| Meihua | Shanghai, China | Traditional, formal, patient | 7 |

# Task List

**Document Version:** 1.0
**Last Updated:** 2026-01-14

---

## Legend

- [ ] Not started
- [~] In progress
- [x] Complete

---

## Phase 1: Project Setup & Infrastructure

### [ ] Task 1: Initialize Project Structure
**Requirements:** CONST-001, CONST-002, CONST-004
**Description:** Set up the monorepo structure with frontend and backend workspaces.

- [ ] 1.1 Create root package.json with workspaces configuration
- [ ] 1.2 Initialize frontend with Vite + React + TypeScript
- [ ] 1.3 Initialize backend with Node.js + TypeScript + Express
- [ ] 1.4 Create agents directory structure for content generation
- [ ] 1.5 Configure ESLint and Prettier for both workspaces
- [ ] 1.6 Set up shared TypeScript types package
- [ ] 1.7 Create .env.example files with required environment variables

### [ ] Task 2: Database Setup
**Requirements:** SCALE-001, CONST-002
**Description:** Configure PostgreSQL with Docker and Prisma ORM.

- [ ] 2.1 Create docker-compose.yml for PostgreSQL
- [ ] 2.2 Initialize Prisma in backend
- [ ] 2.3 Create initial Prisma schema with all data models
- [ ] 2.4 Generate initial migration
- [ ] 2.5 Create seed script with sample data
- [ ] 2.6 Document database setup in README

### [ ] Task 3: Configure Frontend Tooling
**Requirements:** CONST-002, CONST-004
**Description:** Set up Tailwind, routing, state management, and API client.

- [ ] 3.1 Install and configure Tailwind CSS with custom theme from styleguide
- [ ] 3.2 Configure React Router with route definitions
- [ ] 3.3 Set up TanStack Query for server state
- [ ] 3.4 Set up Zustand stores (auth, lesson, role)
- [ ] 3.5 Create API client with axios and cookie handling
- [ ] 3.6 Configure Framer Motion
- [ ] 3.7 Set up global styles with glassmorphism utilities

### [ ] Task 4: Configure Backend Tooling
**Requirements:** CONST-002, SEC-004
**Description:** Set up Express with middleware, validation, and OpenAI integration.

- [ ] 4.1 Configure Express application with CORS and cookie parser
- [ ] 4.2 Set up route structure
- [ ] 4.3 Configure Zod validation middleware
- [ ] 4.4 Set up error handling middleware
- [ ] 4.5 Configure rate limiting
- [ ] 4.6 Set up OpenAI SDK client
- [ ] 4.7 Create logger utility

---

## Phase 2: Authentication

### [ ] Task 5: Backend Authentication
**Requirements:** AUTH-001, AUTH-002, AUTH-003, AUTH-004, AUTH-005, SEC-001, SEC-002, SEC-003, SEC-005
**Description:** Implement user registration, login, and JWT-based authentication.

- [ ] 5.1 Create User model in Prisma schema (if not in Task 2)
- [ ] 5.2 Implement password hashing with bcrypt
- [ ] 5.3 Create JWT utility functions (sign, verify)
- [ ] 5.4 Implement registration endpoint with validation
- [ ] 5.5 Implement login endpoint with JWT cookie response
- [ ] 5.6 Implement logout endpoint with cookie clearing
- [ ] 5.7 Create auth middleware for protected routes
- [ ] 5.8 Implement /auth/me endpoint for current user
- [ ] 5.9 Add rate limiting to auth endpoints
- [ ] 5.10 Write tests for auth flows

### [ ] Task 6: Frontend Authentication
**Requirements:** AUTH-001, AUTH-002, AUTH-005
**Description:** Implement login and registration UI with auth state management.

- [ ] 6.1 Create AuthProvider context component
- [ ] 6.2 Create useAuth hook
- [ ] 6.3 Build LoginPage with form validation
- [ ] 6.4 Build RegisterPage with form validation
- [ ] 6.5 Create ProtectedRoute wrapper component
- [ ] 6.6 Implement automatic redirect on auth state change
- [ ] 6.7 Add loading states and error handling
- [ ] 6.8 Style login/register forms with glassmorphism

---

## Phase 3: Core UI Components

### [ ] Task 7: Layout Components
**Requirements:** ACCOUNT-006
**Description:** Build the main application shell and navigation.

- [ ] 7.1 Create AppShell layout component
- [ ] 7.2 Build top Navigation bar with glassmorphism
- [ ] 7.3 Create mobile-responsive navigation
- [ ] 7.4 Build NotificationBell component (UI only initially)
- [ ] 7.5 Create ProfileDropdown component
- [ ] 7.6 Build SideNav component for contextual navigation
- [ ] 7.7 Implement responsive breakpoint handling

### [ ] Task 8: Glass UI Component Library
**Requirements:** (Style guide compliance)
**Description:** Build reusable UI components following the style guide.

- [ ] 8.1 Create Button component with all variants
- [ ] 8.2 Create GlassCard component with elevation and tint options
- [ ] 8.3 Create Input component with label and error states
- [ ] 8.4 Create Select/Dropdown component
- [ ] 8.5 Create Modal component with backdrop
- [ ] 8.6 Create ProgressBar component
- [ ] 8.7 Create Avatar component with country flag overlay
- [ ] 8.8 Create Tabs component
- [ ] 8.9 Create Toast/notification component
- [ ] 8.10 Document all components with examples

---

## Phase 4: Main Dashboard

### [ ] Task 9: Backend - Languages & Progress
**Requirements:** DASH-001, DASH-002, DASH-004, DASH-005
**Description:** Implement language listing and user progress tracking.

- [ ] 9.1 Create Language, UserLanguage models (if not in Task 2)
- [ ] 9.2 Implement GET /api/languages endpoint
- [ ] 9.3 Implement POST /api/languages/:code/enroll endpoint
- [ ] 9.4 Implement GET /api/languages/:code/progress endpoint
- [ ] 9.5 Create progress calculation service
- [ ] 9.6 Implement streak tracking logic
- [ ] 9.7 Write tests for language endpoints

### [ ] Task 10: Frontend - Main Dashboard
**Requirements:** DASH-001, DASH-002, DASH-003, DASH-004, DASH-005
**Description:** Build the main dashboard UI.

- [ ] 10.1 Create MainDashboard page component
- [ ] 10.2 Build LanguageCard component with progress display
- [ ] 10.3 Create ProgressStats summary widget
- [ ] 10.4 Implement "Resume Learning" flow
- [ ] 10.5 Implement "Explore Languages" section
- [ ] 10.6 Add language enrollment flow with confirmation
- [ ] 10.7 Add loading skeletons
- [ ] 10.8 Style with glassmorphism theme

---

## Phase 5: Learning Dashboard & Road View

### [ ] Task 11: Backend - Syllabus Structure
**Requirements:** SYLLABUS-001, SYLLABUS-002, SYLLABUS-003, SYLLABUS-005, SYLLABUS-006
**Description:** Implement syllabus data structures and retrieval.

- [ ] 11.1 Create Epic, Unit, Lesson models (if not in Task 2)
- [ ] 11.2 Create LessonPrereq model for dependencies
- [ ] 11.3 Implement GET /api/languages/:code/syllabus endpoint
- [ ] 11.4 Implement lesson unlocking logic based on prerequisites
- [ ] 11.5 Create lesson status calculation service
- [ ] 11.6 Implement unit and epic completion tracking
- [ ] 11.7 Write tests for syllabus endpoints

### [ ] Task 12: Frontend - Road View SVGs
**Requirements:** LDASH-001, LDASH-002, LDASH-003, LDASH-004, LDASH-005
**Description:** Create the isometric SVG components for the progress road.

- [ ] 12.1 Create SVG gradient definitions component
- [ ] 12.2 Build RoadSegmentSVG component (straight, curves, fork, merge)
- [ ] 12.3 Build LessonNodeSVG component with status variants
- [ ] 12.4 Build MasteryStarsSVG component with 3D effect
- [ ] 12.5 Build LockOverlay SVG component
- [ ] 12.6 Create road path generation algorithm from syllabus data
- [ ] 12.7 Implement responsive SVG scaling
- [ ] 12.8 Add hover states and animations to nodes

### [ ] Task 13: Frontend - Learning Dashboard
**Requirements:** LDASH-001, LDASH-006, LDASH-007, LDASH-008, LDASH-009
**Description:** Assemble the learning dashboard with road view.

- [ ] 13.1 Create LearningDashboard page component
- [ ] 13.2 Build ProgressRoad container component
- [ ] 13.3 Implement epic navigation sidebar
- [ ] 13.4 Add current position indicator with animation
- [ ] 13.5 Implement smooth scrolling to current position
- [ ] 13.6 Create lesson tooltip on hover
- [ ] 13.7 Implement click-to-navigate to lesson
- [ ] 13.8 Add unit grouping visual separators

---

## Phase 6: Lesson View & Voice Integration

### [ ] Task 14: Backend - Lesson Content & Progress
**Requirements:** LESSON-001, LESSON-006, LESSON-007, LESSON-008, LESSON-009
**Description:** Implement lesson retrieval and progress tracking.

- [ ] 14.1 Create VocabItem, UserVocab models (if not in Task 2)
- [ ] 14.2 Create GrammarPattern, UserGrammar models
- [ ] 14.3 Implement GET /api/lessons/:id endpoint
- [ ] 14.4 Implement POST /api/lessons/:id/start endpoint
- [ ] 14.5 Implement POST /api/lessons/:id/complete endpoint
- [ ] 14.6 Implement PATCH /api/lessons/:id/progress for resume points
- [ ] 14.7 Implement vocab mastery update endpoint
- [ ] 14.8 Implement grammar mastery update endpoint
- [ ] 14.9 Write tests for lesson endpoints

### [ ] Task 15: Backend - Voice Agent Integration
**Requirements:** LESSON-002, LESSON-004, LESSON-005, LESSON-007, LESSON-010
**Description:** Integrate OpenAI voice agents for real-time conversation.

- [ ] 15.1 Set up WebSocket server for voice streaming
- [ ] 15.2 Create voice session initialization endpoint
- [ ] 15.3 Implement role-to-system-prompt conversion
- [ ] 15.4 Create conversation context manager
- [ ] 15.5 Implement mastery assessment extraction from AI responses
- [ ] 15.6 Handle audio streaming to/from OpenAI
- [ ] 15.7 Implement session cleanup and timeout handling
- [ ] 15.8 Add error recovery for connection issues

### [ ] Task 16: Frontend - Lesson View
**Requirements:** LESSON-001, LESSON-002, LESSON-003, LESSON-004, LESSON-009
**Description:** Build the lesson interaction UI.

- [ ] 16.1 Create LessonView page component
- [ ] 16.2 Build LessonContent display component
- [ ] 16.3 Create VoiceInterface component with recording UI
- [ ] 16.4 Implement WebSocket connection for voice streaming
- [ ] 16.5 Build text input alternative with send button
- [ ] 16.6 Create ConversationHistory component
- [ ] 16.7 Add audio playback controls
- [ ] 16.8 Implement loading/connecting states
- [ ] 16.9 Add lesson completion animation
- [ ] 16.10 Handle lesson resumption from saved point

---

## Phase 7: Roles System

### [ ] Task 17: Backend - Roles
**Requirements:** ROLE-001, ROLE-002, ROLE-003, ROLE-005, ROLE-006, ROLE-007, ROLE-008, ROLE-009, ROLE-010
**Description:** Implement role management and marketplace.

- [ ] 17.1 Create Role, CustomRole models (if not in Task 2)
- [ ] 17.2 Implement GET /api/roles/defaults endpoint
- [ ] 17.3 Implement GET /api/roles/mine endpoint
- [ ] 17.4 Implement POST /api/roles (create custom role)
- [ ] 17.5 Implement PATCH /api/roles/:id (update role)
- [ ] 17.6 Implement DELETE /api/roles/:id
- [ ] 17.7 Implement GET /api/roles/marketplace
- [ ] 17.8 Implement POST /api/roles/:id/copy
- [ ] 17.9 Write tests for role endpoints

### [ ] Task 18: Backend - Role Image Generation
**Requirements:** ROLE-004
**Description:** Integrate OpenAI image generation for role avatars.

- [ ] 18.1 Create image generation service with DALL-E
- [ ] 18.2 Define cartoon portrait prompt template
- [ ] 18.3 Implement image storage (local for now)
- [ ] 18.4 Add image generation to role creation flow
- [ ] 18.5 Handle generation failures gracefully
- [ ] 18.6 Add image regeneration endpoint

### [ ] Task 19: Frontend - Roles
**Requirements:** ROLE-002, ROLE-005, ROLE-006, ROLE-007, ROLE-008
**Description:** Build role browsing and creation UI.

- [ ] 19.1 Create RolePage component
- [ ] 19.2 Build RoleCard component with avatar and traits
- [ ] 19.3 Create RoleCreator form component
- [ ] 19.4 Build RoleMarketplace browser
- [ ] 19.5 Implement role selection in navigation
- [ ] 19.6 Add role copy functionality
- [ ] 19.7 Create RolePreview modal for detailed view
- [ ] 19.8 Add role editing for custom roles

---

## Phase 8: Social Features

### [ ] Task 20: Backend - Leaderboard
**Requirements:** SOCIAL-001, SOCIAL-002
**Description:** Implement leaderboard rankings.

- [ ] 20.1 Create leaderboard calculation service
- [ ] 20.2 Implement GET /api/leaderboard (global)
- [ ] 20.3 Implement GET /api/leaderboard/:languageCode
- [ ] 20.4 Add pagination support
- [ ] 20.5 Cache leaderboard calculations
- [ ] 20.6 Write tests for leaderboard

### [ ] Task 21: Backend - Following
**Requirements:** SOCIAL-003
**Description:** Implement user following system.

- [ ] 21.1 Create Follow model (if not in Task 2)
- [ ] 21.2 Implement POST /api/users/:id/follow
- [ ] 21.3 Implement DELETE /api/users/:id/follow
- [ ] 21.4 Implement GET /api/users/:id/followers
- [ ] 21.5 Implement GET /api/users/:id/following
- [ ] 21.6 Add follower count to user responses
- [ ] 21.7 Write tests for following endpoints

### [ ] Task 22: Backend - Messaging
**Requirements:** SOCIAL-004, SOCIAL-005, SOCIAL-006, SOCIAL-007
**Description:** Implement direct and group messaging.

- [ ] 22.1 Create Conversation, ConversationMember, Message models
- [ ] 22.2 Implement GET /api/conversations
- [ ] 22.3 Implement POST /api/conversations (create DM or group)
- [ ] 22.4 Implement GET /api/conversations/:id
- [ ] 22.5 Implement POST /api/conversations/:id/messages
- [ ] 22.6 Implement POST /api/conversations/:id/members
- [ ] 22.7 Implement read status tracking
- [ ] 22.8 Add unread count to user endpoint
- [ ] 22.9 Write tests for messaging

### [ ] Task 23: Frontend - Social Features
**Requirements:** SOCIAL-001, SOCIAL-002, SOCIAL-003, SOCIAL-004, SOCIAL-005
**Description:** Build social feature UIs.

- [ ] 23.1 Create Leaderboard page component
- [ ] 23.2 Build LeaderboardEntry row component
- [ ] 23.3 Add language filter to leaderboard
- [ ] 23.4 Create MessagesPage with conversation list
- [ ] 23.5 Build ConversationView component
- [ ] 23.6 Create MessageComposer input
- [ ] 23.7 Implement new conversation creation modal
- [ ] 23.8 Add notification badge to nav
- [ ] 23.9 Implement follow/unfollow buttons

---

## Phase 9: User Profile & Account

### [ ] Task 24: Backend - Profile
**Requirements:** PROFILE-001, PROFILE-002, PROFILE-003, PROFILE-004, PROFILE-005, PROFILE-006, PROFILE-007
**Description:** Implement user profile endpoints.

- [ ] 24.1 Implement GET /api/users/:id profile endpoint
- [ ] 24.2 Add comprehensive stats to profile response
- [ ] 24.3 Implement GET /api/users/:id/vocab
- [ ] 24.4 Implement GET /api/users/:id/grammar
- [ ] 24.5 Handle public vs private profile data
- [ ] 24.6 Add language-based filtering for vocab/grammar
- [ ] 24.7 Write tests for profile endpoints

### [ ] Task 25: Backend - Account
**Requirements:** ACCOUNT-001, ACCOUNT-002, ACCOUNT-003, ACCOUNT-004, ACCOUNT-005
**Description:** Implement account management.

- [ ] 25.1 Implement PATCH /api/users/me for profile updates
- [ ] 25.2 Implement POST /api/users/me/avatar for upload
- [ ] 25.3 Handle avatar file storage
- [ ] 25.4 Validate and sanitize profile inputs
- [ ] 25.5 Write tests for account endpoints

### [ ] Task 26: Frontend - Profile & Account
**Requirements:** PROFILE-001 through PROFILE-007, ACCOUNT-001 through ACCOUNT-006
**Description:** Build profile and account UIs.

- [ ] 26.1 Create ProfilePage component
- [ ] 26.2 Build ProfileHeader with avatar and country flag
- [ ] 26.3 Create progress stats section
- [ ] 26.4 Build VocabSubPage with mastery display
- [ ] 26.5 Build GrammarSubPage with mastery display
- [ ] 26.6 Create AccountPage with settings form
- [ ] 26.7 Build AvatarUpload component
- [ ] 26.8 Add language/native language selectors
- [ ] 26.9 Implement preferences form

---

## Phase 10: Achievements

### [ ] Task 27: Backend - Achievements
**Requirements:** ACHIEVE-001, ACHIEVE-002, ACHIEVE-003, ACHIEVE-004, ACHIEVE-005
**Description:** Implement achievement system.

- [ ] 27.1 Create AchievementDef, Achievement models
- [ ] 27.2 Define initial achievement types and conditions
- [ ] 27.3 Create achievement unlock evaluation service
- [ ] 27.4 Implement GET /api/achievements endpoint
- [ ] 27.5 Implement GET /api/achievements/definitions
- [ ] 27.6 Implement PATCH /api/achievements/:id/visibility
- [ ] 27.7 Trigger achievement checks on relevant events
- [ ] 27.8 Write tests for achievements

### [ ] Task 28: Frontend - Achievements
**Requirements:** ACHIEVE-002, ACHIEVE-004, ACHIEVE-005
**Description:** Build achievements UI.

- [ ] 28.1 Create AchievementsPage component
- [ ] 28.2 Build achievement card/badge component
- [ ] 28.3 Implement category filtering
- [ ] 28.4 Add visibility toggle per achievement
- [ ] 28.5 Create achievement unlock notification
- [ ] 28.6 Link achievements from profile

---

## Phase 11: Content Generation Agents

### [ ] Task 29: Syllabus Generator Agent
**Requirements:** SYLLABUS-004
**Description:** Create Claude agent for generating language syllabi.

- [ ] 29.1 Design syllabus generation prompt templates
- [ ] 29.2 Create agent configuration with tool access
- [ ] 29.3 Implement epic/unit/lesson structure generation
- [ ] 29.4 Generate vocabulary lists per lesson
- [ ] 29.5 Generate grammar pattern associations
- [ ] 29.6 Create prerequisite dependency logic
- [ ] 29.7 Implement database seeding from generated content
- [ ] 29.8 Create validation for generated syllabi
- [ ] 29.9 Document agent usage

### [ ] Task 30: Role Generator Agent
**Requirements:** (Default role generation)
**Description:** Create agent for generating default roles.

- [ ] 30.1 Design role generation prompt templates
- [ ] 30.2 Create personality trait generation logic
- [ ] 30.3 Implement appearance description generation
- [ ] 30.4 Generate mannerisms and speaking patterns
- [ ] 30.5 Integrate with image generation service
- [ ] 30.6 Create database seeding for default roles
- [ ] 30.7 Document agent usage

---

## Phase 12: Testing & Polish

### [ ] Task 31: End-to-End Testing
**Requirements:** (All functional requirements)
**Description:** Implement E2E tests for critical flows.

- [ ] 31.1 Set up Playwright test infrastructure
- [ ] 31.2 Write auth flow tests
- [ ] 31.3 Write dashboard navigation tests
- [ ] 31.4 Write lesson flow tests
- [ ] 31.5 Write role selection tests
- [ ] 31.6 Write messaging flow tests
- [ ] 31.7 Set up CI pipeline for tests

### [ ] Task 32: Accessibility Audit
**Requirements:** A11Y-001, A11Y-002, A11Y-003
**Description:** Ensure accessibility compliance.

- [ ] 32.1 Run automated accessibility audit
- [ ] 32.2 Fix color contrast issues
- [ ] 32.3 Add missing ARIA labels
- [ ] 32.4 Test keyboard navigation
- [ ] 32.5 Test with screen reader
- [ ] 32.6 Add reduced motion support

### [ ] Task 33: Performance Optimization
**Requirements:** PERF-001, PERF-002, PERF-003
**Description:** Optimize application performance.

- [ ] 33.1 Implement code splitting
- [ ] 33.2 Optimize bundle size
- [ ] 33.3 Add image lazy loading
- [ ] 33.4 Optimize database queries
- [ ] 33.5 Add caching where appropriate
- [ ] 33.6 Profile and fix render performance

---

## Phase 13: Documentation

### [ ] Task 34: Developer Documentation
**Requirements:** (Development support)
**Description:** Create comprehensive developer docs.

- [ ] 34.1 Write README with setup instructions
- [ ] 34.2 Document environment variables
- [ ] 34.3 Create API documentation
- [ ] 34.4 Document database schema
- [ ] 34.5 Create architecture decision records
- [ ] 34.6 Write contribution guidelines

---

## Task Dependency Graph

```
Task 1 (Project Setup)
├── Task 2 (Database Setup)
│   └── Task 5 (Backend Auth)
│       └── Task 6 (Frontend Auth)
├── Task 3 (Frontend Tooling)
│   └── Task 7 (Layout Components)
│       └── Task 8 (UI Component Library)
└── Task 4 (Backend Tooling)
    └── Task 5 (Backend Auth)

Task 8 + Task 6 → Task 10 (Main Dashboard)

Task 9 (Languages Backend)
├── Task 10 (Main Dashboard)
└── Task 11 (Syllabus Backend)
    └── Task 12 (Road View SVGs)
        └── Task 13 (Learning Dashboard)

Task 11 → Task 14 (Lesson Backend)
Task 14 → Task 15 (Voice Integration)
Task 15 + Task 12 → Task 16 (Lesson View)

Task 17 (Roles Backend)
├── Task 18 (Role Images)
└── Task 19 (Roles Frontend)

Task 19 → Task 16 (for role selection in lessons)

Task 20-22 (Social Backend) → Task 23 (Social Frontend)
Task 24-25 (Profile Backend) → Task 26 (Profile Frontend)
Task 27 (Achievements Backend) → Task 28 (Achievements Frontend)

Task 29-30 (Content Agents) - Can run in parallel with UI tasks

Task 31-33 (Testing & Polish) - After all features complete
Task 34 (Documentation) - Ongoing, finalize at end
```

---

## Milestone Summary

| Milestone | Tasks | Description |
|-----------|-------|-------------|
| M1: Foundation | 1-4 | Project setup, database, tooling |
| M2: Auth | 5-6 | User authentication working |
| M3: UI Kit | 7-8 | Core UI components ready |
| M4: Dashboard | 9-10 | Main dashboard functional |
| M5: Learning Path | 11-13 | Road view visualization complete |
| M6: Lessons | 14-16 | Voice-enabled lessons working |
| M7: Roles | 17-19 | Role system complete |
| M8: Social | 20-23 | Leaderboard, following, messaging |
| M9: Profile | 24-26 | User profiles and accounts |
| M10: Achievements | 27-28 | Achievement system |
| M11: Content | 29-30 | AI content generation |
| M12: Quality | 31-33 | Testing and optimization |
| M13: Docs | 34 | Documentation complete |

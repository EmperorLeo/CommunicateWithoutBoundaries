# Requirements Specification

**Document Version:** 1.0
**Last Updated:** 2026-01-14
**Format:** EARS (Easy Approach to Requirements Syntax)

---

## Table of Contents

1. [Overview](#overview)
2. [Glossary](#glossary)
3. [Functional Requirements](#functional-requirements)
   - [Authentication](#authentication)
   - [Main Dashboard](#main-dashboard)
   - [Learning Dashboard](#learning-dashboard)
   - [Lesson View](#lesson-view)
   - [Roles](#roles)
   - [Social Features](#social-features)
   - [User Profile & Account](#user-profile--account)
   - [Achievements](#achievements)
   - [Syllabus & Content Generation](#syllabus--content-generation)
4. [Non-Functional Requirements](#non-functional-requirements)
5. [Constraints](#constraints)

---

## Overview

This document specifies requirements for a language learning web application that enables users to learn languages through AI-powered conversational lessons with customizable personas. The application tracks vocabulary mastery, grammar patterns, and learning progress across multiple languages.

---

## Glossary

| Term | Definition |
|------|------------|
| **Epic** | A major section of a language syllabus containing multiple units |
| **Unit** | A subdivision of an epic containing multiple lessons |
| **Lesson** | An individual learning session covering specific vocabulary or grammar |
| **Mastery Level** | A rating from 1-5 indicating user proficiency with a vocabulary item or grammar pattern |
| **Role** | An AI persona with defined characteristics used during lessons |
| **Syllabus** | The complete lesson tree structure for a language |
| **Review Session** | A lesson focused on reinforcing previously learned material |
| **Unit Check** | An intermediate assessment within a unit |
| **Epic Check** | A comprehensive assessment at the end of an epic |

---

## Functional Requirements

### Authentication

#### AUTH-001: User Registration
The system shall allow new users to register with an email address and password.

#### AUTH-002: User Login
When a user provides valid credentials, the system shall issue a JWT authentication token stored as an HTTP-only cookie.

#### AUTH-003: Token Verification
While a user is authenticated, the system shall verify the JWT cookie on each API request and extract the subject (sub) and claims.

#### AUTH-004: Session Expiration
When a JWT token expires, the system shall require the user to re-authenticate.

#### AUTH-005: Logout
When a user requests to log out, the system shall invalidate the session cookie and redirect to the login page.

---

### Main Dashboard

#### DASH-001: Language Progress Display
The system shall display all languages the user has started learning with their current progress percentage.

#### DASH-002: Resume Learning
When a user clicks on an in-progress language, the system shall navigate to the Learning Dashboard for that language.

#### DASH-003: Language Exploration
The system shall display available languages that the user has not yet started.

#### DASH-004: Start New Language
When a user selects a new language, the system shall initialize their progress and navigate to the Learning Dashboard.

#### DASH-005: Progress Summary
The system shall display summary statistics including total vocabulary learned, total lessons completed, and current streak.

---

### Learning Dashboard

#### LDASH-001: Progress Road Display
The system shall render a winding road visualization showing all lessons in the current language's syllabus using isometric-style SVG components.

#### LDASH-002: Lesson Node Rendering
The system shall render each lesson as a hollow circle SVG in the isometric road view.

#### LDASH-003: Mastery Star Display
When a user has completed a lesson, the system shall display a 3D-style star SVG indicating their mastery level (1-5 stars).

#### LDASH-004: Locked Lesson Indication
While a lesson's prerequisites are not met, the system shall display a lock SVG overlay on that lesson node.

#### LDASH-005: Diverging Paths
Where the syllabus defines optional or alternative lessons, the system shall render diverging road paths that reconverge at the next required lesson.

#### LDASH-006: Current Position Indicator
The system shall highlight the user's current position in the lesson tree.

#### LDASH-007: Epic Navigation
The system shall allow users to navigate between epics within the syllabus.

#### LDASH-008: Unit Grouping
The system shall visually group lessons by unit within each epic.

#### LDASH-009: Lesson Type Indication
The system shall visually distinguish between new vocabulary lessons, review sessions, unit checks, and epic checks.

---

### Lesson View

#### LESSON-001: Lesson Content Display
When a user enters a lesson, the system shall display the lesson text content on screen.

#### LESSON-002: AI Voice Output
When lesson content is displayed, the system shall play AI-generated speech of the content using the OpenAI voice agents SDK.

#### LESSON-003: Text Input
The system shall allow users to respond to the AI via text input.

#### LESSON-004: Voice Input
The system shall allow users to respond to the AI via voice recording, transcribed through the OpenAI voice agents SDK.

#### LESSON-005: Role Application
While in a lesson, the system shall apply the currently selected role's characteristics to the AI's responses and voice.

#### LESSON-006: Vocabulary Tracking
When the AI introduces new vocabulary during a lesson, the system shall record the vocabulary item and associate it with the user's learning record.

#### LESSON-007: Mastery Assessment
While conversing with the user, the AI shall assess the user's proficiency with vocabulary and grammar, updating mastery levels (1-5) accordingly.

#### LESSON-008: Lesson Completion
When the AI determines sufficient progress has been made, the system shall mark the lesson as complete and update the user's progress.

#### LESSON-009: Lesson Resumption
If a user exits a lesson before completion, the system shall save their progress and allow resumption from the last interaction point.

#### LESSON-010: Native Language Support
The system shall instruct the AI to provide explanations in the user's configured native language when requested.

---

### Roles

#### ROLE-001: Default Roles
The system shall provide pre-generated default roles with AI-generated profile images.

#### ROLE-002: Role Selection
While on the Learning Dashboard or in a lesson, the user shall be able to select a different role from the navigation.

#### ROLE-003: Role Attributes
Each role shall have defined attributes including: name, origin, appearance description, personality traits, friendliness level, speaking mannerisms, and profile image.

#### ROLE-004: Role Image Generation
When a new role is created, the system shall generate a cartoon-style profile image using the OpenAI image generation API.

#### ROLE-005: Custom Role Creation
The system shall allow users to create custom roles with all required role attributes.

#### ROLE-006: Role Visibility
When creating a custom role, the user shall be able to set it as private or public.

#### ROLE-007: Role Marketplace Listing
When a role is marked as public, the system shall display it in the role marketplace.

#### ROLE-008: Role Copying
When viewing a public role in the marketplace, users shall be able to copy it to their personal role collection.

#### ROLE-009: Copied Role Privacy
The system shall not display copied roles in the marketplace regardless of the original's visibility.

#### ROLE-010: Cross-Cultural Roles
The system shall allow roles of any cultural background to teach any language (e.g., a Bengali auntie teaching Japanese).

---

### Social Features

#### SOCIAL-001: Leaderboard Display
The system shall display a leaderboard showing user progress rankings per language.

#### SOCIAL-002: Leaderboard Profile Navigation
When a user clicks on a leaderboard entry, the system shall navigate to that user's profile page.

#### SOCIAL-003: Follow User
The system shall allow users to follow other users from the leaderboard or profile pages.

#### SOCIAL-004: Direct Messaging
The system shall allow users to send direct messages to other users.

#### SOCIAL-005: Group Messaging
The system shall allow users to create and participate in group message conversations.

#### SOCIAL-006: Add to Group
When viewing a user's profile, the system shall allow adding that user to an existing message group.

#### SOCIAL-007: Message Notifications
When a user receives a new message, the system shall display a notification indicator.

---

### User Profile & Account

#### PROFILE-001: Profile Display
The system shall display user profiles showing: profile picture, name, country (with flag overlay), native languages, and learning progress per language.

#### PROFILE-002: Progress Statistics
The system shall display comprehensive learning statistics on the profile page.

#### PROFILE-003: Achievements Link
The system shall link from the profile to the user's achievements page.

#### PROFILE-004: Vocabulary Sub-Page
The system shall provide a sub-page showing all vocabulary learned by a user, organized by language, with mastery levels.

#### PROFILE-005: Grammar Sub-Page
The system shall provide a sub-page showing all grammar concepts learned by a user, organized by language, with mastery levels.

#### PROFILE-006: Own Profile Access
When viewing their own profile, users shall have access to all profile features.

#### PROFILE-007: Other Profile Access
When viewing another user's profile, the system shall display only publicly visible information.

#### ACCOUNT-001: Name Update
The system shall allow users to update their display name.

#### ACCOUNT-002: Country Update
The system shall allow users to update their country of origin.

#### ACCOUNT-003: Native Language Update
The system shall allow users to update their native language(s) for AI instruction purposes.

#### ACCOUNT-004: Preferences Update
The system shall allow users to configure application preferences.

#### ACCOUNT-005: Profile Picture Update
The system shall allow users to upload a custom profile picture.

#### ACCOUNT-006: Account Navigation
The system shall provide access to the account page from the main navigation.

---

### Achievements

#### ACHIEVE-001: Achievement Tracking
The system shall track and award achievements based on user actions and milestones.

#### ACHIEVE-002: Achievement Display
The system shall display earned achievements on a dedicated achievements page.

#### ACHIEVE-003: Contextual Achievements
The system shall support achievements that reference specific lesson and role combinations (e.g., "Completed Bengali Beginner Slang with Mamata Banerjee").

#### ACHIEVE-004: Achievement Visibility
The system shall allow users to set achievement visibility to: public, private, or followers-only.

#### ACHIEVE-005: Achievement Categories
The system shall organize achievements into categories (e.g., progress, social, mastery, special).

---

### Syllabus & Content Generation

#### SYLLABUS-001: Lesson Tree Structure
The system shall store syllabi as hierarchical structures: Language → Epic → Unit → Lesson.

#### SYLLABUS-002: Lesson Metadata
Each lesson shall include: title, description, new vocabulary list, lesson type (new content, review, unit check, epic check), and prerequisites.

#### SYLLABUS-003: Prerequisite Definition
The system shall support defining lesson prerequisites as: required previous lessons, OR conditions (any one of several lessons), and AND conditions (all specified lessons).

#### SYLLABUS-004: AI Syllabus Generation
The system shall support generating new language syllabi via AI subagent tasks.

#### SYLLABUS-005: Vocabulary Association
Each lesson shall define vocabulary items to be introduced or reviewed.

#### SYLLABUS-006: Grammar Association
Lessons may define grammar concepts to be introduced or reviewed.

---

## Non-Functional Requirements

### Performance

#### PERF-001: Page Load Time
The system shall load any page within 2 seconds under normal network conditions.

#### PERF-002: Voice Latency
The system shall begin playing AI voice responses within 500ms of generation completion.

#### PERF-003: Database Query Performance
The system shall respond to API requests within 200ms for standard database queries.

### Security

#### SEC-001: Password Hashing
The system shall store passwords using bcrypt with a minimum cost factor of 12.

#### SEC-002: JWT Security
The system shall use RS256 or HS256 algorithm for JWT signing with secure key management.

#### SEC-003: Cookie Security
The system shall set authentication cookies with HttpOnly, Secure, and SameSite=Strict flags.

#### SEC-004: Input Validation
The system shall validate and sanitize all user input to prevent injection attacks.

#### SEC-005: Rate Limiting
The system shall implement rate limiting on authentication endpoints.

### Scalability

#### SCALE-001: Database Design
The system shall use a relational database design that supports efficient querying of user progress across multiple languages.

#### SCALE-002: Image Storage
The system shall store role images in a manner that supports future migration to cloud storage.

### Accessibility

#### A11Y-001: Keyboard Navigation
The system shall support full keyboard navigation.

#### A11Y-002: Screen Reader Support
The system shall provide appropriate ARIA labels for all interactive elements.

#### A11Y-003: Color Contrast
The system shall maintain WCAG AA color contrast ratios.

---

## Constraints

### CONST-001: Local Development
The initial implementation shall support local development without cloud service dependencies.

### CONST-002: Technology Stack
The system shall be implemented using:
- Frontend: React, TypeScript, Vite
- Backend: Node.js, TypeScript, Express (or similar)
- Database: PostgreSQL
- AI Integration: OpenAI SDK (voice agents, image generation)

### CONST-003: Authentication Mechanism
The system shall use JWT tokens stored in cookies for authentication, not local storage or session storage.

### CONST-004: Single Page Application
The frontend shall be implemented as a single-page application with client-side routing.
